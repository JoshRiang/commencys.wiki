# Laya Dispatch

File: `backend/app/laya_dispatch.py` · endpoint: `POST /api/incidents/{id}/dispatch-auto`

## How it works

1. Ticket text (`title + description`) → **ID→EN pre-translator** (offline gloss, ~50 emergency terms)
2. Translated report → Laya `POST /v1/systemone` with 4 questions:
   - `category` (choice): medical / fire / accident / security / facility / other
   - `severity` (score 1–5)
   - `needed_roles` (choice over team bundles)
   - `headcount` (score 1–5)
3. Bundle → concrete roles (e.g. `fire_team` → `fire` + `rescue`)
4. Volunteers matched by **role overlap + haversine distance** (nearest-first)
5. Ticket stores `required_roles` + `invited[]`, audit + WS broadcast follow

## Why pre-translation?

Laya's English model misclassifies raw Indonesian text with low confidence
(observed: fire report → `"accident"` @ 0.30). The gloss maps e.g.
`kebakaran` → `fire`, `terjebak` → `trapped`, `begal` → `armed street robbery`.
Matching is word-boundary aware (`api` never fires inside `tetapi`), longest-phrase-first.
English text passes through untouched. Reasons are tagged `Laya+pretranslated:`.

## Confidence gate

When Laya's own `confidence` < **0.5**, its labels are discarded and the
heuristic fallback wins, with `laya_conf=X` stamped in the reason string.

## Fallback

Any Laya failure (timeout 15 s, connection error, malformed answer) →
keyword-heuristic fallback on the **original Indonesian text**, `source: "fallback"`.
Dispatch-auto **never** 5xxes because of Laya.

## Laya service

- Systemd user unit `laya-api` → `laya-serve` on `127.0.0.1:8010`
- `GET /health`, `POST /v1/systemone` (+ `/v1/batch`)
- Override: `LAYA_BASE_URL`, `LAYA_TIMEOUT_S` env vars
