# Alerts UX

`lib/screens/alerts_screen.dart` + `lib/widgets/invite_cards.dart`, Apple liquid-glass style.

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
