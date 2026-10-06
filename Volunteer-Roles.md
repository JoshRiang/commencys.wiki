# Volunteer Roles

Canonical role ids (server-enforced, lowercase):

`medical | fire | rescue | security | driver | coordinator`

## Bundles (Laya → roles)

| Bundle | Roles |
|---|---|
| `medical_team` | medical, driver |
| `fire_team` | fire, rescue |
| `rescue_team` | rescue, medical |
| `security_team` | security, coordinator |
| `general_team` | coordinator, driver |

## Matching

Case-insensitive intersection of ticket `required_roles` vs volunteer `roles`.
Dispatch-auto additionally sorts by haversine distance (nearest-first) and caps by `headcount`.
