# Backend API

Base URL: `http://100.89.180.23:8791` (Tailnet) · health: `GET /health`

## Volunteers

### `POST /api/volunteers` → 201
Register (or update) a volunteer.

```json
{
  "name": "Andi",
  "phone": null,
  "roles": ["medical", "driver"],
  "skills": ["CPR certified"],
  "latitude": -6.2,
  "longitude": 106.8
}
```

- `roles` must be from: `medical | fire | rescue | security | driver | coordinator` (422 on invalid)
- `latitude` / `longitude` are **required** (`VolunteerIn`)
- Returns the stored volunteer incl. generated `id`

### `GET /api/volunteers?role=&category=` → 200
List volunteers, optional `?role=` filter (`category` is an alias).

## Incidents

### `POST /api/incidents` → 201
Create a ticket. Body: `title, description, category, latitude, longitude, accuracy_m?, severity, reporter_name`.
Server acknowledges (< 5 s), AI enrichment runs as background task.

### `GET /api/incidents` → 200
List tickets (canonical shape — see Ticket object below).

### `POST /api/sos` → 201
One-tap SOS. Persists + acknowledges with P1 fail-safe urgency until triage.

### `POST /api/incidents/{id}/dispatch?volunteer=<name>` → 200
Manual dispatch override (coordinator). Untouched by dispatch-auto.

### `POST /api/incidents/{id}/dispatch-auto` → 200
Laya AI dispatch — see [[Laya Dispatch]]. Returns:

```json
{
  "ticket": { "...": "...", "required_roles": ["fire", "rescue"], "invited": ["<vol-id>"] },
  "invites": [{ "volunteer_id": "...", "matched_roles": ["fire"], "distance_m": 123.4 }],
  "dispatch": { "required_roles": ["fire", "rescue"], "headcount": 3, "reason": "...", "source": "laya|fallback" },
  "reason": "..."
}
```

Also writes audit `dispatch_auto` + broadcasts WS `incident.dispatch_auto`.

## Triage / review

- `GET /api/review-queue` → 200 — tickets flagged `needs_review`
- `POST /api/incidents/{id}/correct` → 200 — coordinator correction (`ai_category`, `urgency`); raw report stays immutable
- `POST /api/incidents/{id}/split` → 200 — clear cluster link (reversible clustering)
- `GET /api/audit?incident_id=<id>` → 200 — immutable audit trail

## Ticket object (canonical)

`id, title, description, category, latitude, longitude, accuracy_m, reporter_name, urgency (P1–P4), urgency_source, status (reported|acknowledged|broadcast|dispatched|resolved), ai_category, ai_confidence, needs_review, cluster_id, ai_suggested_urgency, ai_urgency_conf, created_at, required_roles, invited, dispatch_source`
