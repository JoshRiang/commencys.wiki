# Backend API

Base URL (public): `https://vector-server.tail53166f.ts.net/commencys`
(Tailnet direct: `http://100.89.180.23:8791`) · health: `GET /health` (public: `/commencys/health`)

> Write gate: all `POST/PUT/PATCH/DELETE` through the public demo proxy
> require `X-Demo-Key` header (or `?key=`). Reads are open.
> The demo APK has the key baked in (`--dart-define=DEMO_KEY`); local dev needs none.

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
Create a ticket. Real fields (`IncidentIn`, models.py:56-63): `title, description, category, latitude, longitude, accuracy_m?, reporter_name`. There is **no** `severity` field.
Server acknowledges (< 5 s), AI enrichment runs as background task.

### `GET /api/incidents` → 200
List tickets (canonical shape — see Ticket object below).

### `POST /api/sos` → 201
One-tap SOS. Persists + acknowledges with P1 fail-safe urgency until triage.
Note: `SosIn.photo_url` is accepted but currently **not persisted** (send_sos builds the ticket without it — main.py:163-174).

### `POST /api/sos-voice` → 201
Voice SOS (multipart form). Same P1 fail-safe ack (< 5 s gateway; wider 15 s
transcription budget) as `/api/sos`. Fields: `audio*` (AAC/m4a, max 60 s,
`SOS_VOICE_MAX_BYTES` = 10 MB → 413 when exceeded), `latitude*`,
`longitude*`, `accuracy_m`, `description`, `reporter_name`
(default `Anonymous`), `duration_s`.

The server transcribes Indonesian speech on-request (STT + offline ID→EN
gloss) and stores the ticket as `title: "SOS (voice)"`,
`urgency_source: "sos_voice_pending_triage"`. Empty audio / bad coords →
422. When transcription fails, the ticket still persists with the P1
fail-safe description "Voice SOS (unintelligible audio)" — a voice SOS is
never dropped and never 5xxes for model reasons.

Flutter client: `lib/widgets/voice_sos_widget.dart` (mic hold-to-record via
`record` + `path_provider`) → `ApiClient.sendSosVoice` multipart;
typed SOS stays in `lib/widgets/type_sos_widget.dart`.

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

## ETA + realtime

### `GET /api/eta?from_lat&from_lng&to_lat&to_lng` → 200 (main.py:362-380)
ETA stub — haversine @ 30 km/h labelled `source: stub` (production proxies OSRM `/route/v1`).

```json
{"source": "stub|osrm", "distance_m": 1234.5, "eta_s": 148}
```

### `WS /ws/alerts` (main.py:383-394)
Public path preserves the funnel prefix: `wss://vector-server.tail53166f.ts.net/commencys/ws/alerts`.
(The app builds this automatically — `AppConfig.wsUrlFor` appends `/ws/alerts` after any base path.)
Server frames (JSON): `hello`, `incident.sos`, `incident.created`, `incident.ai_updated`, `incident.dispatched`, `incident.dispatch_auto`. Frame shape:

```json
{"type": "incident.dispatched", "id": "abc123", "title": "SOS",
 "category": "sos", "urgency": "P1", "status": "dispatched",
 "latitude": -6.36, "longitude": 106.82, "created_at": "…"}
```

Client sends heartbeat text; must implement auto-reconnect with exponential backoff + REST re-sync (`GET /api/incidents`) on flaky networks.

## Ticket object (canonical)

`id, title, description, category, latitude, longitude, accuracy_m, reporter_name, urgency (P1–P4), urgency_source, status (reported|acknowledged|broadcast|dispatched|resolved), ai_category, ai_confidence, needs_review, cluster_id, ai_suggested_urgency, ai_urgency_conf, created_at, required_roles, invited, dispatch_source`
