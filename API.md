## Backend REST API

The frontend approved the contract on 6 December 2026. Coordinate changes to existing endpoints with the frontend team. New endpoints can be added.

In `backend/`, run `npm run dev`. Open [Swagger UI](http://localhost:3000/docs) to try requests or use the [OpenAPI document](http://localhost:3000/docs/openapi.json) to generate a typed client. Both are generated from the code and disabled in production.

Requests and responses use JSON, camelCase fields and ISO 8601 timestamps. The app has no authentication. Keep the HTTP port on localhost and use Tailscale for remote access as described in [issue #3](https://github.com/YuvalAnteby/AURA/issues/3).

Errors follow the NestJS format. For example, a missing room returns `{"statusCode":404,"message":"Room 7 not found","error":"Not Found"}`. Validation errors use HTTP 400 with a list of messages.

## Health

`GET /health` returns HTTP 200 while the app is up, even when MQTT is disconnected. Check `mqtt` separately for broker readiness. The version comes from the backend package.

```json
{"status":"ok","mqtt":"connected","version":"0.1.0"}
```

## Rooms

Rooms give nodes a human-readable location, such as “Living room”.

```json
{ "id": 1, "name": "Living room", "description": "TV, soundbar and AC", "createdAt": "…", "updatedAt": "…" }
```

| Request | Body | Success | Errors |
|---|---|---|---|
| `GET /rooms` | — | 200, rooms sorted by name | — |
| `POST /rooms` | Required `name` and optional `description` | 201, created room | 400 invalid, 409 name taken |
| `PATCH /rooms/:id` | Optional `name` and `description` | 200, updated room | 400, 404, 409 |
| `DELETE /rooms/:id` | — | 204, nodes become unassigned | 400 non-numeric ID, 404, 409 room contains devices |

- Names are trimmed, unique and 1–50 characters long.
- Descriptions are trimmed and limited to 500 characters. Send `null` to clear a description.
- Unknown fields return 400.
- A room that contains devices cannot be deleted. The request returns 409 and changes nothing.

## Nodes

The backend creates an ESP IR node automatically on its first MQTT connection. The API cannot create or delete nodes.

```json
{
  "id": "esp-a1b2c3",
  "roomId": 1,
  "room": { "id": 1, "name": "Living room", "description": "…", "createdAt": "…", "updatedAt": "…" },
  "online": true,
  "lastSeenAt": "2026-12-06T10:00:00.000Z",
  "createdAt": "…",
  "updatedAt": "…"
}
```

| Request | Body | Success | Errors |
|---|---|---|---|
| `GET /nodes` | — | 200, nodes sorted by ID with their room or `null` | — |
| `PATCH /nodes/:id` | Required `roomId`, a number to assign or `null` to unassign | 200, updated node | 404 unknown node, 400 unknown room or missing or invalid roomId |

Moving or unassigning a node also clears it from any devices left in its previous room. The devices, their buttons and learned signals are kept.

MQTT status updates determine `online` and `lastSeenAt`. The latter records the last status change.