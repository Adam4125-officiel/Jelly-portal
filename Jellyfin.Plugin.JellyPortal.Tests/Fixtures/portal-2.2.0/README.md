# Real answers of the Status Portal 2.2.0 display-device API

Raw bytes served by the portal's own code (Status-Portal 2.2.0, `GET /api/device/summary`, key in the
`X-Api-Key` header), saved as the route returned them, never reformatted or edited. They were produced by the
portal's own test fixtures and Flask test client, with throw-away data, against the plugin's exact request,
`?sections=services,incidents,maintenance,announcements&services=all&detail=full` (no `impact=1`: full mode already
carries what the plugin shows). `PortalContractTests.cs` parses them, and `dev/tests/test_fake_portal.py` checks that
the fake portal's 2.2.0 scenarios have the same keys.

| File | What it is |
|---|---|
| `full_scenario.json` | a small seeded scenario (captured 2026-12-19, `now` = `2026-12-19T19:58:35Z`) |
| `full_worstcase.json` | the portal's adversarial worst case for that request, 197,783 bytes: every list past its cap, every string made of quotes, backslashes, emoji and control characters, every window on a machine, extended, with more notes than are listed, and every service impacted |

What the scenario holds:

- `Radarr` is under maintenance (its window is in progress); `Sonarr` depends on it and publishes its dependencies, so it
  carries `"impacted_by":["Radarr"]`; `Bazarr` (degraded) depends on `Sonarr` but does not publish its dependencies, so it carries
  `"impacted_by":[]`; `Jellyfin` and the others carry no key at all.
- The window in progress is on `VM: Media` (`"target"`), has been extended by 30 minutes (`"extended":true` and
  `"original_ends"`), and has three `updates` (four were posted; newest first, cut to three).
- The upcoming window has none of `target`, `extended` or `original_ends`, and `"updates":[]`.

An older portal (1.12.0 to 2.1.x) sends none of those keys; `../portal-1.12.0/` is what such a portal sends. If the
portal's contract changes, re-capture these from its real route; do not edit them by hand.
