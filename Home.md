AURA is a home infrared remote system. ESP32-S3 nodes receive and transmit IR signals. The backend manages rooms and nodes, with MQTT for device communication and SQLite for storage on the Orange Pi.

## Developer guides

- [Backend REST API](API) covers requests, validation, errors and the OpenAPI document.
- [CI and releases](CI) explains PR checks, branch rules, backend image publishing and firmware builds.
- [Architecture](Architecture) explains how the Pi, the broker and the ESP32-S3 nodes fit together over MQTT, and why.
- [ESP node protocol](ESP-protocol) covers MQTT topics, commands, replies, limits, provisioning and the serial console.

The guides cover work under review in [PR #15](https://github.com/YuvalAnteby/AURA/pull/15) and its dependencies. Check the branch you are using before running the examples.