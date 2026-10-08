# Alerts UX

`lib/screens/alerts_screen.dart` + `lib/widgets/invite_cards.dart` + P1
full-screen path (`lib/services/invite_alerts.dart` →
`lib/screens/p1_invite_screen.dart` via `/p1-invite`), Apple liquid-glass style.

## P1 full-screen invites (v1.3.0)

When an invite targets the volunteer with **P1** urgency, `InviteAlertService`
escalates beyond the card UI:

- Full-screen intent notification (`flutter_local_notifications`,
  `fullScreenIntent: true`, `AndroidNotificationCategory.alarm`) — turns the
  screen on even when locked (needs `USE_FULL_SCREEN_INTENT` manifest
  permission)
- Insistent alarm sound (`additionalFlags` FLAG_INSISTENT — repeats until
  acted on; cleared in `dismissEmergency` when the alert opens)
- Emergency vibration pattern (`vibration` 3.x: `[0, 600, 250, 600, 250, 900]`)
  + in-app haptic, alongside sound — never alone
- Immediate in-app navigation via the global `AppNav.key`
  (`navigatorKey` on `MaterialApp`) → `/p1-invite` route (`P1InviteScreen`:
  accept/decline, works from any screen incl. WS callbacks with no
  `BuildContext`)

Non-P1 invites stay as heads-up notifications (default sound, no vibration
pattern) + the SPECIAL INVITE card treatment below.
Urgency renders in plain language via `lib/widgets/urgency_labels.dart`
(P1 = "Segera/NOW").

## Special invites

An incident is a **special invite** when its `required_roles` intersect the stored volunteer roles (case-insensitive, via `Incident.matchedRoles` / `isSpecialInviteFor`):

- Red **SPECIAL INVITE banner** on top with live count (tap = filter to invites only)
- Red **INVITED · <roles> badge** pinned on the card + red glow border
- **WHY block**: "Needs: fire · rescue — matches your fire role" + server `reason` text
- Invites sort first (then newest); live WS frames carrying role targeting show an invite-style snackbar

## Normal incidents

Dimmed (`Opacity` 0.62, reduced tint) so the eye goes to the call.

## Fields

`Incident.requiredRoles` parses `required_roles` (list; lenient to CSV/null for older backends),
`inviteReason` reads `reason` (dispatch-auto) or `invite_reason`.
