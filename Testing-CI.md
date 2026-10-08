# Testing & CI

## Backend

`cd backend && pytest -q` — 28 tests: contract (health, SOS < 5 s + P1, create/list, dispatch, WS), **voice SOS (multipart ingest, P1 fail-safe, STT-failure fallback, oversize/empty guards)**, AI guards (no-downgrade, advisory-only, review queue, cluster+split, correct-metadata-only, audit), volunteer register/list/filter, dispatch-auto matching (mocked Laya), 404, Laya-down → fallback, heuristic keyword mapping, pre-translator (gloss, word boundaries, EN passthrough), low-confidence → fallback, pretranslated payload capture.

## Flutter

`flutter analyze` (must be clean — zero issues, infos included: CI treats them as fatal) + `flutter test` (`test/incident_test.dart` 5, `test/invite_test.dart` 7, `test/urgency_labels_test.dart` 3 — invite parsing, case-insensitive matching, round-trip, payload shape, plain-language urgency labels).

## CI (`.github/workflows/`)

- `ci.yml`: backend job (pip + pytest) + flutter job (pub get → analyze → test → release APK with public `API_BASE` + baked `DEMO_KEY`)
- `flutter_build.yml`: same flutter pipeline + APK artifact upload
- `pages.yml`: Jekyll docs site

## Android build notes (v1.3.0, CI-driven)

- `android/app/build.gradle`: core-library desugaring enabled
  (`coreLibraryDesugaring "com.android.tools:desugar_jdk_libs:2.1.4"`) —
  required by `flutter_local_notifications`
- App `compileSdk = 34` (transitive androidx deps of `vibration` 3.x require ≥ 34)
- `vibration` upgraded 2.0.1 → 3.2.1 (same Dart API: `hasVibrator` / `vibrate(pattern:)` / `cancel`)
- Manifest permissions: `RECORD_AUDIO` (voice SOS), `VIBRATE` + `USE_FULL_SCREEN_INTENT` (P1 alerts), `POST_NOTIFICATIONS`
