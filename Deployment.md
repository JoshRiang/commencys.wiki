# Deployment

## Ports

| Service | Address |
|---|---|
| Commencys backend | `127.0.0.1:8791` → Tailnet `http://100.89.180.23:8791` |
| Laya API | `127.0.0.1:8010` |
| APK asset server | `100.89.180.23:8765` |

## Systemd (user units)

- `commencys-backend.service` — FastAPI backend
- `laya-api.service` — `laya-serve` (`LAYA_PRELOAD=0`, lazy-load; full preload OOM-stalls the box)

## APK

CI builds release APK per push on main with Tailnet `API_BASE` baked in
(`flutter_build.yml` → `app-release.apk` artifact).
