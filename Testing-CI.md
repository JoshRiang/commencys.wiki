# Testing & CI

## Backend

`cd backend && pytest -q` — 24 tests: contract (health, SOS < 5 s + P1, create/list, dispatch, WS), AI guards (no-downgrade, advisory-only, review queue, cluster+split, correct-metadata-only, audit), volunteer register/list/filter, dispatch-auto matching (mocked Laya), 404, Laya-down → fallback, heuristic keyword mapping, pre-translator (gloss, word boundaries, EN passthrough), low-confidence → fallback, pretranslated payload capture.

## Flutter

`flutter analyze` (must be clean) + `flutter test` (`test/incident_test.dart`, `test/invite_test.dart` — invite parsing, case-insensitive matching, round-trip, payload shape).

## CI (`.github/workflows/`)

- `ci.yml`: backend job (pip + pytest) + flutter job (pub get → analyze → test → release APK with `API_BASE=http://100.89.180.23:8791`)
- `flutter_build.yml`: same flutter pipeline + APK artifact upload
- `pages.yml`: Jekyll docs site
