# Escadrille Ops — REST API Reference

**Version:** 2.1.4 (note: changelog still says 2.1.2, TODO fix that before the Reykjavik demo)
**Base URL:** `https://api.escadrille.io/v2`
**Auth:** Bearer token in `Authorization` header

Last updated: sometime in March. Probably March 11. Ask Benedikt if anything is wrong here, he owns the scheduler endpoints now.

---

## Authentication

### POST /auth/token

Get a bearer token. Standard stuff.

**Request:**
```json
{
  "username": "string",
  "password": "string",
  "org_id": "string"
}
```

**Response:**
```json
{
  "token": "eyJhbGciOi...",
  "expires_in": 3600,
  "org_id": "string",
  "permissions": ["flights:read", "flights:write", "tanks:admin"]
}
```

**Notes:**
- Tokens expire in 1 hour. We were going to do refresh tokens but that's JIRA-8827 and it has been "in sprint" since October.
- If you get a 403 and you KNOW your credentials are right, it's probably the org_id. Yes this has burned multiple people. Yes we know.

---

## Flights

### GET /flights

List all flights for the org. Paginated. Don't ask for all 40,000 records at once, Pieter tried this and it caused an incident.

**Query params:**

| param | type | default | notes |
|-------|------|---------|-------|
| `page` | int | 1 | |
| `per_page` | int | 50 | max 200 |
| `status` | string | all | `scheduled`, `active`, `completed`, `aborted` |
| `pilot_id` | uuid | — | filter by pilot |
| `from_date` | ISO8601 | — | |
| `to_date` | ISO8601 | — | |
| `field_id` | uuid | — | |

**Response:**
```json
{
  "total": 1847,
  "page": 1,
  "per_page": 50,
  "flights": [
    {
      "id": "f-9a3bc1",
      "status": "completed",
      "pilot_id": "p-00fa2d",
      "поле_id": "field-uuid-here",
      "scheduled_at": "2026-03-04T06:30:00Z",
      "departed_at": "2026-03-04T06:44:00Z",
      "landed_at": "2026-03-04T08:12:00Z",
      "coverage_ha": 84.3,
      "chemical_id": "chem-047",
      "объём_литров": 1200,
      "route_id": "rt-bb29"
    }
  ]
}
```

Note: `поле_id` is the field reference, да. I know the field name looks wrong to English readers. It's staying. Don't make a ticket about it, there's already one: CR-2291.

---

### POST /flights

Create a new scheduled flight.

**Request:**
```json
{
  "pilot_id": "p-00fa2d",
  "поле_id": "field-uuid",
  "scheduled_at": "2026-05-20T05:00:00Z",
  "chemical_id": "chem-047",
  "объём_литров": 1400,
  "route_id": "rt-bb29",
  "notes": "Watch for the power line on the east approach, Gerrit flagged this"
}
```

**Response:** `201 Created` + the full flight object.

**Errors:**
- `409 Conflict` — pilot already has a flight scheduled within 4 hours (fatigue buffer, not negotiable, aviation regs)
- `422` — field doesn't exist or chemical not approved for that field
- `400` — you probably forgot `scheduled_at` again

---

### GET /flights/{flight_id}

Get a single flight. Nothing fancy.

```json
{
  "id": "f-9a3bc1",
  "status": "completed",
  "pilot_id": "p-00fa2d",
  "поле_id": "field-uuid-here",
  "scheduled_at": "2026-03-04T06:30:00Z",
  "departed_at": "2026-03-04T06:44:00Z",
  "landed_at": "2026-03-04T08:12:00Z",
  "coverage_ha": 84.3,
  "chemical_id": "chem-047",
  "объём_литров": 1200,
  "route_id": "rt-bb29",
  "telemetry_url": "https://telemetry.escadrille.io/flights/f-9a3bc1",
  "расход_на_га": 14.24,
  "notes": "Watch for the power line on the east approach"
}
```

`расход_на_га` = liters per hectare. Yes it's in Russian. See CR-2291 above.

---

### PATCH /flights/{flight_id}

Update a flight. Only works on `scheduled` flights. If it's already `active` or `completed` you'll get a 409 and you deserve it.

**Editable fields:** `scheduled_at`, `chemical_id`, `объём_литров`, `notes`, `route_id`

Not editable: `pilot_id`, `поле_id`. Make a new flight if you need to change those. Yes I know this is annoying. No I won't change it, there are audit trail reasons.

---

### DELETE /flights/{flight_id}

Soft delete. Sets status to `cancelled`. We don't actually delete records because Hanne in compliance will have a fit.

---

## Pilots

### GET /pilots

```json
{
  "pilots": [
    {
      "id": "p-00fa2d",
      "name": "Rolf Andersen",
      "license_no": "NO-AG-20481",
      "license_expires": "2027-09-01",
      "статус": "active",
      "hours_ytd": 312.5,
      "rest_until": null
    }
  ]
}
```

`статус` is pilot status. Values: `active`, `resting`, `suspended`, `on_leave`. I'm not renaming it.

---

### GET /pilots/{pilot_id}/schedule

Returns upcoming flights + rest windows for a pilot. Useful for dispatch planning.

**Response:**
```json
{
  "pilot_id": "p-00fa2d",
  "name": "Rolf Andersen",
  "upcoming_flights": [...],
  "rest_windows": [
    {
      "from": "2026-05-14T20:00:00Z",
      "until": "2026-05-15T06:00:00Z",
      "причина": "8hr mandatory rest"
    }
  ]
}
```

`причина` = reason. If `причина` is null something is probably wrong with the scheduler. Ping Benedikt.

---

## Fields (Agricultural)

### GET /fields

Returns all registered fields for the org.

```json
{
  "fields": [
    {
      "id": "field-uuid",
      "name": "Noord-Brab 14A",
      "area_ha": 127.4,
      "культура": "winter_wheat",
      "owner_contact": "vandermeer@boerderij.nl",
      "геометрия": "<GeoJSON polygon here>",
      "restricted_chemicals": ["chem-019", "chem-033"],
      "last_treated": "2026-02-28",
      "notes": "Northeast corner has drainage issues, DO NOT spray within 20m of the ditch"
    }
  ]
}
```

`культура` = crop type. `геометрия` = geometry (GeoJSON). The GeoJSON is big sometimes, use `?exclude=геометрия` if you just need the metadata. I added that param last week, not in the old swagger yet. TODO update swagger, #441.

---

### POST /fields

Register a new field. The `геометрия` field must be a valid GeoJSON Polygon or MultiPolygon. We validate it server-side. If it's invalid you'll get a very unhelpful 422 with no useful message — that's CR-2287, blocked since March 14, Kees owns it.

---

## Chemical Inventory

### GET /chemicals

```json
{
  "chemicals": [
    {
      "id": "chem-047",
      "name": "Mavrik Vita",
      "active_ingredient": "tau-fluvalinate",
      "состояние_запаса": 8420,
      "unit": "liters",
      "min_stock_alert": 1000,
      "supplier": "Certis Belchim",
      "last_restocked": "2026-04-02",
      "regulatory_class": "EU-PRO-II"
    }
  ]
}
```

`состояние_запаса` = stock quantity. Alert fires when this drops below `min_stock_alert`. The alert goes to... actually I don't know where it goes. Fatima set up the webhook. Ask her.

---

### POST /chemicals/{chem_id}/usage

Log chemical usage manually (normally auto-logged from telemetry, but if telemetry was down you'll need this).

**Request:**
```json
{
  "flight_id": "f-9a3bc1",
  "количество": 1187.5,
  "logged_by": "p-00fa2d",
  "timestamp": "2026-03-04T08:15:00Z",
  "notes": "telemetry offline, manual entry"
}
```

`количество` = quantity in liters.

---

## Telemetry (read-only)

### GET /telemetry/{flight_id}

Returns raw telemetry stream data for a completed flight. This endpoint is slow. Like, really slow for long flights. We're working on it (we are not working on it).

```json
{
  "flight_id": "f-9a3bc1",
  "sample_rate_hz": 4,
  "points": [
    {
      "t": 0,
      "lat": 51.8234,
      "lon": 5.1023,
      "alt_m": 4.2,
      "скорость": 42.1,
      "давление_бака": 3.4,
      "flow_lpm": 8.8
    }
  ]
}
```

`скорость` = airspeed km/h. `давление_бака` = tank pressure bar.

**Warning:** `points` array can be 80,000+ entries for a 2-hour flight. Stream it, don't load it all into memory. You were warned. See what happened to Pieter.

---

## Webhooks

### POST /webhooks

Register a webhook for org events.

**Events:**
- `flight.completed`
- `flight.aborted`
- `chemical.low_stock`
- `pilot.rest_violation` ← this one is important, don't ignore it

**Request:**
```json
{
  "url": "https://yoursystem.example.com/hook",
  "events": ["flight.completed", "chemical.low_stock"],
  "secret": "your_hmac_secret_here"
}
```

We sign payloads with HMAC-SHA256. Verify it. The signature is in `X-Escadrille-Signature`. If you don't verify it that's on you, not us.

---

## Error Codes

| code | meaning |
|------|---------|
| 400 | Bad request. Check your payload. |
| 401 | Token missing or expired. |
| 403 | You don't have permission. Ask your org admin, not us. |
| 404 | Doesn't exist. |
| 409 | Conflict. Probably a scheduling collision or status issue. |
| 422 | Validation failed. The error body tries to explain. Tries. |
| 429 | Rate limited. 300 req/min per org. Don't be Pieter. |
| 500 | Our problem. Check status.escadrille.io. Sorry. |
| 503 | Maintenance or the telemetry pipeline fell over again. |

---

## Rate Limits

300 requests/minute per org. Headers tell you where you are:

```
X-RateLimit-Limit: 300
X-RateLimit-Remaining: 247
X-RateLimit-Reset: 1715688000
```

If you're hitting limits and you have a legitimate reason, email ops@escadrille.io. Don't open a support ticket, Marek doesn't check those anymore.

---

## Known Issues / Not-Yet-Documented

- `/reports` endpoints are real but not documented here yet. They exist. They work. Mostly.
- WebSocket telemetry streaming endpoint (`wss://api.escadrille.io/v2/telemetry/live`) is in beta, not supported, use at your own risk, but also it's really cool
- The v1 API still works but will be sunset Q3 2026 probably. Migrate now. Seriously.

---

*если что-то не работает — пишите на devs@escadrille.io*