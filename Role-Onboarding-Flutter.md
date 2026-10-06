# Role Onboarding (Flutter)

## First launch

`_LaunchGate` (`lib/main.dart`) checks `VolunteerStore.isOnboarded()`.
No stored profile → `RolePickerScreen` ("What is your role?") instead of the map shell.
On save → gate flips to `AppShell`, nothing to pop (picker *is* the home route).

## RolePickerScreen (`lib/screens/role_picker_screen.dart`)

- 6 roles, multi-select tiles (`editing: false` onboarding / `editing: true` editor via `/roles` route + Home → "My roles" card)
- Display name + free-text skills (comma-separated)
- Save order: **local first** (`shared_preferences` via `VolunteerStore` — works offline) → `onSaved`/pop → background `POST /api/volunteers` with device GPS (Jakarta fallback `-6.2, 106.8` when no fix; backend requires coordinates)
- Server id cached via `markSynced` for later updates

## ApiClient

`registerVolunteer({name, roles, skills, latitude?, longitude?})` → `Volunteer`.
Always sends coordinates (falls back to `defaultLatitude/defaultLongitude`).
