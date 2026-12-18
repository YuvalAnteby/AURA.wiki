How the backend, or you at a terminal, talks to an ESP32-S3 IR node: MQTT topics, commands, replies, limits, and the serial console. The contract was decided in [issue #3](https://github.com/YuvalAnteby/AURA/issues/3), and [Architecture](Architecture) explains the design around it. This page describes what the firmware in `firmware/esp32-ir-node/` implements.

> **Not in `dev` yet:** removing the built-in mute demo lands with [PR #60](https://github.com/YuvalAnteby/AURA/pull/60). Everything else on this page is in `dev`.

## Node identity and provisioning

- **Node ID:** `esp-` plus the last three bytes of the board's factory MAC in lowercase hex, e.g. `esp-2f12f4`. It is never configured by hand, and the board prints it on serial at boot (`Node ID: esp-2f12f4`).
- **MQTT account:** the node ID is both the MQTT username and the client ID. Each board has its own password, and the broker only lets it reach `aura/<its id>/#`.
- **Provision a board:**
  1. Flash it once and read the node ID from serial (`pio device monitor`).
  2. On the broker host, run `./deploy/scripts/add-node.sh esp-xxxxxx` and choose a password. See [deploy/README.md](https://github.com/YuvalAnteby/AURA/blob/dev/deploy/README.md#add-an-esp).
  3. Copy `include/config/secrets.example.h` to `include/config/secrets.h`, which git ignores. Fill in the Wi-Fi name and password (2.4 GHz only, WPA2-Personal), the broker's IP, and the board's password.
  4. Run `pio run -t upload`. Never share the built firmware: it contains these credentials.

## Topics

| Topic | Direction | QoS | Retained | Payload |
|---|---|---|---|---|
| `aura/<node>/status` | node → backend | 0 | yes | `online`, published on every (re)connection; the broker publishes the Last Will `offline` when the node disappears |
| `aura/<node>/cmd` | backend → node | 0 | no | a command (below) |
| `aura/<node>/evt` | node → backend | 0 | no | exactly one reply per command |

- **Offline detection:** the keep-alive is 12 s, so `offline` appears at most about 18 s (1.5 × keep-alive) after a node loses power or Wi-Fi; about 10 s in testing.
- **No stale commands:** the node connects with a clean session at QoS 0, so the broker drops commands sent while the node is offline; they never run late. The same goes for results: a result whose job ended while the connection was down is dropped, never published on a later connection.
- **No reply means failed.** The backend times out and must **not** resend: many IR commands toggle (mute, power), and a resend undoes them.

## Signals

A signal has one of three kinds. Values are hex **strings**, because IR codes can be 64-bit and JSON numbers lose precision above 2^53. Protocol names are IRremoteESP8266's (`NEC`, `SONY`, `SAMSUNG`, `GREE`, …).

```json
{"kind":"code",  "protocol":"NEC",  "value":"0x8E700FF", "bits":32}
{"kind":"state", "protocol":"GREE", "state":"0x0950204000204050"}
{"kind":"raw",   "freq_khz":38,     "timings":[9000,4500,560,560]}
```

- `code` covers most TV and audio remotes: a value of 1 to 64 bits.
- `state` covers AC remotes, which send their whole setting as bytes. Leading zero bytes are kept.
- `raw` holds mark and space durations in µs, starting with a mark, for protocols the library can't decode. A learned raw signal assumes a 38 kHz carrier, since the receiver can't measure it.

**What `learn` returns is exactly what `send` accepts.** Store it as is and send it back unchanged.

## Commands

```jsonc
// send: steps run in order; a single button is a sequence of one
{"id":"a1","type":"send","steps":[{"ir":{…signal…}},{"delay_ms":3000},{"ir":{…signal…}}]}

// learn: capture the next button pressed on a physical remote
{"id":"b7","type":"learn","timeout_ms":15000}
```

- `id` is any string of 1–64 characters, echoed in the reply so you can match it.
- A `delay_ms` counts from the end of the previous step, and the node stays responsive meanwhile.
- `learn` takes the first complete frame after the command arrives. Held-button repeats are ignored, and so is a frame that was already in progress when the command arrived.

## Replies

```json
{"id":"a1","result":"done"}
{"id":"a1","result":"invalid","reason":"bad_delay"}
{"id":"b7","result":"learned","signal":{"kind":"code","protocol":"NEC","value":"0x8E700FF","bits":32}}
```

| `result` | Meaning |
|---|---|
| `done` | every step of a `send` was emitted |
| `learned` | `learn` captured a signal, in `signal` |
| `timeout` | `learn` heard nothing within `timeout_ms` |
| `busy` | another job is running or waiting; this command did nothing |
| `invalid` | the command was rejected before anything ran; `reason` says why |
| `failed` | the job started but could not finish; `reason` is `send_failed` or `capture_too_large` |

A reply leaves out `id` when the command had no valid one, for example for malformed JSON.

**`invalid` reasons:** `too_large`, `malformed_json`, `bad_id`, `unknown_type`, `no_steps`, `too_many_steps`, `bad_step`, `bad_delay`, `bad_timeout`, `bad_signal`, `unknown_protocol`, `bad_hex`, `bad_bits`, `bad_freq`, `bad_timings`. The whole command is checked first, so an invalid step anywhere means no IR is sent at all.

## Limits

| Item | Limit |
|---|---|
| Message (MQTT payload or serial line) | 8192 bytes |
| `id` | 1–64 characters |
| Steps per `send` | 1–32 |
| `delay_ms` | 0–10000 |
| `timeout_ms` (learn) | 1–30000 |
| `bits` (code) | 1–64 |
| `state` | up to 64 bytes |
| `timings` (raw) | 1–1024 values, each 1–65535 µs |
| `freq_khz` (raw) | 30–60 |

One job runs at a time on a node. The backend should queue commands per node instead of relying on `busy`.

## Serial console

Over USB, the node accepts the same commands as `aura/<node>/cmd`: one JSON object per line, ending in LF or CRLF. It prints each reply as one JSON line. Log lines are plain text, so replies are the lines that start with `{`. Serial and MQTT share the job slot, so a serial command during an MQTT job gets `busy`, and the other way round. A line over 8192 bytes is answered with `{"result":"invalid","reason":"too_large"}`, and reading resumes at the next line.

```text
$ pio device monitor --echo
{"id":"s1","type":"send","steps":[{"ir":{"kind":"code","protocol":"NEC","value":"0x8E700FF","bits":32}}]}
{"id":"s1","result":"done"}
```

## Try it with Mosquitto

These examples run the clients inside the broker container, so nothing needs installing. Run them from `deploy/`, and replace `esp-2f12f4` with your node.

> **Watch with `monitor`, send with care.** The broker uses the username as the client ID, so a second login as `backend` disconnects the running backend. `monitor` is read-only. To send commands by hand, stop the backend first (`docker compose stop backend`), or use a separate account with write access to `aura/<node>/cmd` added to `mosquitto/acl`.

```bash
# Watch everything: presence, commands and replies
docker compose exec mosquitto mosquitto_sub -u monitor -P '<monitor password>' -v -t 'aura/#'

# Presence: shows "aura/esp-2f12f4/status online" (retained) as soon as you subscribe

# Send the Edifier mute
docker compose exec mosquitto mosquitto_pub -u backend -P '<backend password>' \
  -t aura/esp-2f12f4/cmd -m '{"id":"a1","type":"send","steps":[{"ir":{"kind":"code","protocol":"NEC","value":"0x8E700FF","bits":32}}]}'

# Learn: run this, then press a button on the remote within 15 s
docker compose exec mosquitto mosquitto_pub -u backend -P '<backend password>' \
  -t aura/esp-2f12f4/cmd -m '{"id":"b7","type":"learn","timeout_ms":15000}'

# Replay: paste the "signal" object from the learned reply into a send
docker compose exec mosquitto mosquitto_pub -u backend -P '<backend password>' \
  -t aura/esp-2f12f4/cmd -m '{"id":"c1","type":"send","steps":[{"ir":<signal from the learned reply>}]}'
```

## Tested

These were checked on board `esp-2f12f4` with an Edifier speaker in [#55](https://github.com/YuvalAnteby/AURA/pull/55), [#57](https://github.com/YuvalAnteby/AURA/pull/57), [#58](https://github.com/YuvalAnteby/AURA/pull/58), [#59](https://github.com/YuvalAnteby/AURA/pull/59) and [#60](https://github.com/YuvalAnteby/AURA/pull/60), where each PR records its results:
- send, sequences, `busy`, invalid commands, offline and broker-restart behavior;
- learn, timeout and held buttons, plus learn followed by replay;
- the serial console, including fragmented input and oversized lines;
- 50 of 50 sends registering on the speaker with the hardware carrier.

**Not tested on real appliances yet:** an AC `state` signal and a `raw` signal from a remote the library can't decode.
