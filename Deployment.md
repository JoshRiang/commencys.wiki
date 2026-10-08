# Deployment

## Versions

- **v1.3.0** (PR #1, merge `8425985`, 2026-10-08): voice SOS + P1 full-screen
  invites + map clearance fix + app icon. Backend 28/28, flutter 5/5 + 7/7 + 3/3,
  analyze clean. CI runs `37716520097` / `37716519974`.
- v1.2.0 and earlier: see `docs/05-deployment.md` release history.

## Ports

| Service | Address |
|---|---|
| Commencys backend | `127.0.0.1:8791` → Tailnet `http://100.89.180.23:8791` |
| Commencys demo proxy (auth-gated) | `127.0.0.1:8793` → public `https://vector-server.tail53166f.ts.net/commencys` via Tailscale funnel `/commencys` on :443 |
| Laya API | `127.0.0.1:8010` |
| APK asset server | `100.89.180.23:8765` (docroot `~/vector_suite/data/public`, preview at `/commencys/preview/`) |

## Systemd (user units)

- `commencys-backend.service` — FastAPI backend (`:8791`)
- `commencys-demo-proxy.service` — auth-gated demo proxy (`:8793` → `:8791`; writes need `X-Demo-Key`, token file at `~/.config/commencys-demo/token`)
- `laya-api.service` — `laya-serve` (`LAYA_PRELOAD=0`, lazy-load; full preload OOM-stalls the box)

## APK

CI builds release APK per push on main with public base + baked demo key
(`flutter_build.yml` → `--dart-define=API_BASE=https://vector-server.tail53166f.ts.net/commencys --dart-define=DEMO_KEY=${{ secrets.DEMO_KEY }}` → `app-release.apk` artifact).
Demo flow: download APK from `~/vector_suite/data/public/commencys-demo-<sha>.apk` (also mirrored to `commencys-preview/`), open on device — writes just work, no manual key entry.
