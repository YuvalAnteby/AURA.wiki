How AURA's parts fit together, with a focus on how the Orange Pi and the ESP32-S3 nodes talk over MQTT. The decisions behind it are recorded in [issue #3](https://github.com/YuvalAnteby/AURA/issues/3). The exact messages are on [ESP node protocol](ESP-protocol).

## Overview

```mermaid
flowchart LR
  U["Phone / PC<br/>UI + language layer"] -- "Tailscale" --> B
  subgraph PI["Orange Pi Zero 3 (Docker Compose)"]
    B["Backend (NestJS)<br/>rooms, nodes, devices,<br/>learned signals, validation"] <--> M[("Mosquitto<br/>MQTT broker")]
    B --- DB[("SQLite")]
  end
  M <-- "home Wi-Fi, MQTT :1883" --> E["ESP32-S3 node<br/>IR send / learn"]
  E -- "IR" --> D["TV / AC / speakers"]
  R["Physical remote"] -- "IR (learning)" --> E
```

The Pi is the only gateway. Users reach the backend through Tailscale and never talk to a node directly. Each node keeps one outgoing connection to the broker on the Pi, so the backend never needs a node's address.

## Who owns what

| Part | Owns | Does not |
|---|---|---|
| ESP32-S3 node | sending a given IR signal, capturing one on request, timing the delays inside a sequence, reporting results and online/offline | know about rooms, devices, buttons or appliance state; store codes |
| Backend (Pi) | rooms, nodes, devices and buttons, learned signals, estimated appliance state; validating every action; one job per node at a time | generate IR timings |
| Mosquitto (Pi) | routing messages, Last Will (offline detection), authentication and per-node access | keep commands for an offline node |
| Language layer | turning a sentence into a list of known actions, which the backend validates like any other input | talk to a node or the broker |

**Key rule: what `learn` returns is exactly what `send` accepts.** The backend stores a learned signal as is and sends it back later, so adding a TV or an AC never needs a firmware change.

## Why MQTT and not HTTP

A node has things to say at moments the backend can't predict: a learned code arrives whenever the user presses the remote, a sequence finishes seconds later, and a node can reboot or drop off Wi-Fi. Over HTTP the node could only answer, so the backend would have to poll. Over MQTT the node publishes events as they happen.

- Online/offline comes for free from the Last Will and a retained status.
- The backend never needs a node's IP; nodes connect out to the Pi.
- Topics plus a JSON contract decouple the backend and firmware codebases, and `mosquitto_sub -v -t 'aura/#'` shows all traffic.

Accepted costs: one more service (Mosquitto), and request/reply matching by hand through the `id` field.

## Topics and message flow

| Topic | Direction | QoS / retained |
|---|---|---|
| `aura/<node>/status` | node → backend | 0, retained: `online`; the Last Will is `offline` |
| `aura/<node>/cmd` | backend → node | 0 |
| `aura/<node>/evt` | node → backend | 0, one reply per command |

```mermaid
sequenceDiagram
  participant B as Backend
  participant M as Mosquitto
  participant E as ESP node
  E->>M: connect (Last Will "offline"), subscribe cmd
  E->>M: status "online" (retained)
  M->>B: status "online", node auto-registered
  B->>M: cmd {"id":"a1","type":"send",...}
  M->>E: cmd
  E->>E: validate all steps, then send IR
  E->>M: evt {"id":"a1","result":"done"}
  M->>B: evt
  Note over E,M: node loses power
  M->>B: status "offline" (Last Will, within ~18 s)
```

`<node>` is `esp-` plus the last three bytes of the node's factory MAC, e.g. `esp-2f12f4`. It is never configured by hand. The backend subscribes to `aura/+/status`, creates unknown nodes automatically, and marks every node offline whenever it reconnects to the broker, before the retained statuses arrive and re-mark the live ones. The UI assigns each node to a room; names and descriptions live only in the backend, so renaming never needs a reflash.

## Reliability rules

- **One job at a time per node.** A command arriving mid-job gets `busy`. The backend queues per node so this rarely happens.
- **QoS 0 and clean sessions.** A command is delivered at most once, never twice, and the broker drops commands while the node is offline: no stale "mute" fires ten minutes later. A result whose job ended while the connection was down is dropped too, never delivered late.
- **No reply means failed.** The backend times out and does **not** resend automatically: many IR commands toggle (mute, power), and a resend undoes them. Prefer explicit on/off codes where a remote has them.
- **The node validates too.** It checks the whole command (steps, delays, sizes, protocol) before emitting anything, because it is a network-facing boundary.
- **The broker keeps nothing across restarts** (`persistence false`). Each node republishes `online` when it reconnects.

## Security

- **Broker:** no anonymous access, and one username/password per client:
  - `backend` reads and writes `aura/#`;
  - `monitor` is read-only, for watching traffic by hand;
  - each node has its own account named by its node ID, added by `deploy/scripts/add-node.sh`, with access only to `aura/<its id>/#`.
- **Client IDs:** the broker forces each client ID to its username (`use_username_as_clientid`), so nobody can take over a node's session by choosing its client ID. As a result, a second login with the same username disconnects the first.
- **Network:** the broker listens on the LAN only and is never exposed to the internet, and there's no TLS between node and broker on the home LAN. The backend's HTTP port is bound to localhost and reached through Tailscale.
- **Node credentials:** Wi-Fi, broker host and the node's password are compiled in from `include/config/secrets.h`, which git ignores. Built firmware therefore contains them and must not be shared or uploaded as a CI artifact.

## On the node

The firmware keeps the network and the IR work apart:
- **Network task (core 0):** keeps Wi-Fi and MQTT connected with backoff, validates incoming commands and answers `invalid` or `busy` at once.
- **Main loop (core 1):** runs the accepted job one step at a time, so delays never block.
- **Carrier:** the 38 kHz carrier comes from the ESP32's LEDC PWM hardware, so interrupts can't distort it ([#56](https://github.com/YuvalAnteby/AURA/issues/56)).
- **Serial console:** the USB serial port accepts the same JSON commands, for testing without a broker.

## Status

| Part | State |
|---|---|
| Broker, presence and node registration in the backend | in `dev` |
| Node: send, sequences, learn | in `dev` |
| Node: hardware carrier, serial console | in review ([#58](https://github.com/YuvalAnteby/AURA/pull/58), [#59](https://github.com/YuvalAnteby/AURA/pull/59), [#60](https://github.com/YuvalAnteby/AURA/pull/60)) |
| Backend: command queue, timeouts, send and learn through the API | planned ([#24](https://github.com/YuvalAnteby/AURA/issues/24), [#26](https://github.com/YuvalAnteby/AURA/issues/26), [#27](https://github.com/YuvalAnteby/AURA/issues/27)) |
| Device/button data model, language layer | planned ([#22](https://github.com/YuvalAnteby/AURA/issues/22), [#39](https://github.com/YuvalAnteby/AURA/issues/39)) |

Out of scope for now: OTA firmware updates, TLS on the LAN, and confirming that the appliance actually reacted (IR has no feedback). Topics and auto-registration already allow more than one node.
