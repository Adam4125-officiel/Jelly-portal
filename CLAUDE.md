# Notes for Claude Code sessions on Jelly Portal

Context that has to survive between sessions. The original brief (a long French prompt) is **not**
available to later sessions; everything binding in it is here. Repository content is written in
**English**; the owner chats in **French**; the plugin's user interface is in **English by default, with French available** (the `language` setting, see *Language* below).

## Read this part even if you read nothing else

1. **The owner's production Jellyfin is never touched.** It runs natively on Windows on another
   machine. Work only on this dev VM (a Dockerised Jellyfin, see *Dev loop*). Never ask for, store
   or write its address or credentials anywhere, and never put LAN addresses, tokens or API keys
   in this public repository.
2. **The plugin GUID never changes:** `a72a6bca-0bfe-480c-946f-e0a3fcb2c746`. Jellyfin identifies a
   plugin by it; change it and every version becomes a different plugin. It lives in
   `PluginIdentity.Id`, `build.yaml` and this file, and a test keeps all three equal.
3. **You may create and push `-rc.N` tags. You never create a stable `vX.Y.Z` tag on your own initiative.** The owner
   promotes; the one time Claude cut a stable tag (`v0.1.0`, 2026-10-14) it was because the owner said so explicitly, after
   testing the RC on his production, and that was not a standing permission. A published tag is never deleted or moved: if
   an RC is broken, the fix is the next RC.
   GitHub now enforces this (see *Git workflow and branch protection*), so a burnt RC number stays burnt.
4. **Everything goes through a branch (`feat/...`, `fix/...`) and a pull request.** `main` is
   protected, with no bypass for anyone, admins included. You may merge your own PRs once CI is green.
5. **No version number is written anywhere in the code.** It comes from the git tag and is injected
   at build time (see *Releases*).
6. **Say what you actually verified.** Passing unit tests proved little in the sibling projects;
   running the real thing (Dockerised Jellyfin, real browser) is what finds bugs. State what was and
   was not exercised.
7. **Commits:** Conventional Commits in English (`feat:`, `fix:`, `perf:`, `chore:`, `ci:`, `docs:`,
   `refactor:`, `test:`), small, one logical change each. End each with
   `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`. **Use the identity already in git
   config (a GitHub `noreply` address); never pass `-c user.email=...` or the owner's real address**
   - this is a public repo and that mistake was made (and caught before pushing) on day one.

## What this is

A Jellyfin plugin that puts a permanent icon in the header of the Jellyfin web client, next to the
existing header icons. It reflects the overall state of the owner's services as reported by their
**Status Portal** (a separate Flask/SQLite project, `Adam4125-officiel/Status-Portal`, normally cloned
as a sibling directory). Clicking the icon opens a popover with the details.

Only clients built on jellyfin-web see it (browser, Jellyfin Desktop, the Android app). Android TV,
Swiftfin, Findroid and so on do not, and that is accepted. No push notifications, no websocket:
polling is enough.

## Technical target (not negotiable)

- **Jellyfin 12.2**, .NET 10 (`net10.0`). The owner first said 12.0, then on 2026-10-13 said
  "you can do it on 12.2": 12.2 is the target. `Jellyfin.Controller` and `Jellyfin.Model` are
  `12.2.0` (they exist on NuGet: 12.0.0, 12.1.0, 12.2.0), `targetAbi` is `12.2.0.0`, the dev server
  is `jellyfin/jellyfin:12.2`. A test ties `targetAbi` to the package versions.
- Jellyfin plugins are strictly one-version compatible: a 10.11 plugin does not load on 12.x, and a
  plugin with `targetAbi` 12.2.0.0 is not offered to a 12.0 or 12.1 server (the installer hides it
  when the server version is lower than `targetAbi`).
- **Client code is injected with File Transformation (IAmParadox27), 3.0.x.** It publishes a
  `Release-12.2.0.zip` (3.0.2.0, 2026-10-12) in its own manifest
  `https://www.iamparadox.dev/jellyfin/plugins/manifest.json`. It cannot be referenced as a library (plugins
  load into different load contexts), so `Injection/FileTransformationBridge` registers by **reflection**, and
  this was run against the real 3.0.2.0 on Jellyfin 12.2, not only against a stand-in. What was learned reading
  its source and confirmed live:
  - The bridge finds the assembly that has `Jellyfin.Plugin.FileTransformation.PluginInterface` (by the type,
    in every load context), then builds the payload **with that method's own parameter type**
    (`JObject.Parse(json)` through reflection): no compile-time Newtonsoft reference and no assumption about
    which copy of it File Transformation loaded. The callback is `IndexHtmlTransformation.Apply(
    TransformationPayload)`; File Transformation builds the parameter with `JObject{"contents":...}.ToObject(type)`
    (so the property must be called `Contents`) and takes the returned string as the new file.
  - **The registration key must be the literal `index.html`, the same as the other plugins that patch that
    file (Home Sections, ...).** File Transformation keeps one list of transformations per exact key and, for a
    file whose name equals a key, runs *only that list*; with any other pattern string (an "anchored regex"
    looks tidier) it picks the first matching key, so either this plugin or the others would silently not run.
    `FilePattern` is pinned by a test. Registering the same id twice is ignored by File Transformation.
  - The injected addresses are **relative** (`../JellyPortal/client.js?v=<version>`), so a Jellyfin served under
    a base URL still works. The assets (`client.js`, `client.css`) are `[AllowAnonymous]` (the page loads
    before sign-in; they carry no data), looked up by exact name from embedded resources (nothing is joined to a
    path), with an `ETag` and `no-cache` so a browser revalidates with a 304.
  - **If File Transformation is absent the plugin starts, logs one clear `[JellyPortal]` warning and does
    nothing else; the same for an incompatible or failing File Transformation. Verified live: Jellyfin
    `Healthy`, plugin `Active`, no error, API still answering.**
- **Never modify jellyfin-web's files directly.**
- Before using any Jellyfin API, confirm it exists in `refs/jellyfin` at tag `v12.2`. Jellyfin's
  stated policy is that an endpoint absent from its OpenAPI spec must not be used by clients.
- Facts read in Jellyfin's source (`Emby.Server.Implementations/Updates/InstallationManager.cs`,
  `Plugins/PluginManager.cs`): the installer accepts **only `.zip`** from `sourceUrl`, verifies an
  **MD5** of the downloaded bytes (hex, case-insensitive), extracts to the plugin directory, and
  reads an optional `meta.json` from the zip (package info from the manifest wins on `version`).
  A plugin is enabled only if `server version >= targetAbi`.

### References (`./refs/`, gitignored, read-only)

`jellyfin/jellyfin` and `jellyfin/jellyfin-web` at **v12.2**, `jellyfin-plugin-template` (still
10.11.5 / net9.0, so use it only for layout ideas), `jellyfin-plugin-file-transformation` (3.0.2.0),
`jellyfin-plugin-home-sections`. Re-create with `git clone --depth 1 --branch v12.2 ...` if missing.
For the header, read the **real DOM in `refs/jellyfin-web`**, for the **Modern** layout (default in
12.x) **and** the **Legacy** one. Do not guess selectors.

## Client behaviour (specified by the owner)

JavaScript only: vanilla, no framework, no CDN, every log prefixed `[JellyPortal]`, **zero console
errors in normal cases**. UI text is English or French (the `language` setting, see *Language* below).

**Icon**: inserted in the header next to the existing icons. jellyfin-web is an SPA that re-renders
the header, so use a `MutationObserver`; never create a duplicate; it must survive navigation, in
Modern and Legacy layouts.

**States, one shown at a time, by decreasing priority (spec revised by the owner 2026-10-13):**

| # | State | Meaning | Look |
|---|---|---|---|
| 1 | Down | at least one service is down | red |
| 2 | Maintenance in progress | a maintenance is under way | **violet**, gentle pulse (it must catch the eye) |
| 3 | Degraded | a service is degraded | orange |
| 4 | Maintenance soon | a maintenance is planned inside the configured window | normal icon + **clock badge** |
| 5 | OK | all is well | discreet, same colour as the other header icons |
| 6 | Unknown | the portal is unreachable | grey, **never red** |

**Orange is reserved for Degraded.** A planned maintenance is not an outage, and it has to look
different from one. The clock badge is shown only if the maintenance touches a priority service or
falls inside the window. The internal state names are `down`, `maintenance_ongoing`, `degraded`,
`maintenance_soon`, `ok`, `unknown`.

**The panel is a bubble (popover), not a page.** Binding, repeated by the owner:

- Anchored under the icon, right-aligned, with a small arrow pointing at the icon. Same principle
  as the "active streams" panel other plugins already put in the header.
- Opens **over the current page**: no navigation, **the URL does not change**. It is not a page,
  not a side drawer, not a new route.
- Width about 360 px, max height about 70 % of the screen, internal scrolling when needed.
- Closes on: click on the icon, click outside, Escape. **Only one bubble open at a time.**
- Mobile: still a bubble, width = screen minus 16 px of margin, **never full screen**.
- No clash with the header's other popovers: opening one closes the other if that can be done
  cleanly; otherwise at the very least no broken overlap.
- **The only real page of this plugin is its configuration in the admin dashboard.**
- Content, in this order: services with a state dot (worst first, as the portal sends them); **open
  incidents ("Incidents en cours") right after the services that are down** (title, status
  investigating / identified / monitoring, since when, services concerned); maintenance in progress
  (time remaining); upcoming maintenance (readable countdown such as "in 3 h"), priority ones first
  and highlighted; active announcements; an "Open the status portal" link (only when a public address is set).
- **Times are shown in the browser's local time zone, in the bubble's language**: "today at 22:00",
  "tomorrow at 03:00", "in 3 h", "ends in 45 min" (or "aujourd’hui à 22:00", "demain à 03:00", "dans 3 h", "se termine dans 45 min"). The JSON stays UTC with a `Z`; the
  conversion is client-side, after correcting the browser's clock skew with `SummaryDto.now`. A test
  covers it across both daylight-saving changes (the formatter takes the time zone as a parameter so it
  can be tested in any zone).
- Style consistent with Jellyfin's dark theme, using the 12.x theme CSS variables where they exist.

**Polling** uses the configured interval, **pauses while the tab is hidden** (`visibilitychange`)
and refreshes immediately when the tab returns.

### How the client is built (and why)

One script and one stylesheet, embedded in the plugin: `Web/jellyportal.js` (IIFE, no framework, no external
load: a test forbids `@import`, `url(` and any other host) and `Web/jellyportal.css`. Its pure helpers
(durations, local times, clock skew, bubble placement, the wording in both languages) are exported when it is loaded as a
CommonJS module, and tested with Node's own runner: `node --test client-tests/*.test.js` (CI runs it in the
`Client JS syntax` job). The DOM part is covered by the end-to-end scripts in `dev/e2e/` (`bubble.py`, `behaviour.py`, `config_page.py`,
and `player.py`, which plays a real clip: it makes a short VP9 file and a throw-away "Test" library in the dev Jellyfin itself).

- **Where the icon goes, read from the real DOM** of `refs/jellyfin-web` v12.2 and confirmed live. *Modern*
  (the default, `layout` unset or `modern` in `localStorage`): `header.MuiAppBar-root > .MuiToolbar-root` holds
  `[left stack][Box of buttons][Box with the user menu]`; the icon is the **first** button of the middle Box,
  found from the user menu's `.MuiAvatar-root` (aria labels are translated, the structure is not). *Legacy*
  (`desktop-legacy`, `mobile-legacy`): `.skinHeader .headerRight`, first. The legacy `.skinHeader` also exists,
  hidden, in Modern, which is why Modern is looked for first. `localStorage.layout` is how a test selects one.
- **A `MutationObserver` on the body re-runs one idempotent `ensureIcon()`** (throttled with
  `requestAnimationFrame`): one icon, in the right place, rebuilt if the header was re-rendered or the layout
  changed, removed when there is no header (the login page) or the user is not signed in.
- **The playback page has a header of its own, and the icon is in it** (owner's request, 2026-10-14, after he saw it
  missing there). Read from `refs/jellyfin-web` v12.2 and confirmed live with a real clip: in *Modern* the playback
  route renders its own `Box.skinHeader.osdHeader` holding an `AppToolbar` (class `videoOsd-appBar`) with the back
  button, the title and a buttons box (SyncPlay, cast) and **no user menu**, so the avatar-based anchor does not exist
  there; the icon is put first in that buttons box. In *Legacy* it is the ordinary `.skinHeader .headerRight` with the
  class `osdHeader` added, and jellyfin-web's `.osdHeader .headerButton:not(back/cast/sync) { display: none }` hid the
  icon, which is why `.osdHeader .jellyportal-btn` is `display: inline-flex !important` (the specificity cannot be
  matched without copying five classes). The header fades out by itself after 3 s without a pointer move; the icon
  fades with it and returns with it, and **an open bubble deliberately stays open** (it is not tied to the controls).
  Two interactions with the player, both handled and both tested live. jellyfin-web pauses (mouse) or toggles the
  controls (touch) on the **`pointerdown`** on the picture, not on `click`, so a press outside the bubble on the
  playback page is stopped at the window unless it lands on a control (stopping the `click` was tried first and
  paused the video anyway: `dev/e2e/player.py` caught it). And **Escape**: its own handler on the playback page hides
  the player's controls, so the bubble's Escape handler is on the window in the capture phase with
  `stopImmediatePropagation()`, and closing the bubble is all that press does. **Do not read more into that**: an
  earlier version of this note said Escape *leaves the video*, which is false on a desktop layout (jellyfin-web sends
  the `back` command for Escape only in the TV layout); it was caught because the mutation that removed the handler
  left the test green, which is what made the test be rewritten around the controls actually staying shown. The icon's 41 px size is keyed on the legacy icon
  (`[data-jellyportal-icon="legacy"]`), not on `.skinHeader`, which the Modern playback header carries too.
- **Authentication and errors**: `window.ApiClient.ajax` (the page's own token). 401 removes the icon; **403
  (administrators only) stops everything for that page and logs nothing**; any other failure shows the grey
  state with "Impossible de contacter le serveur Jellyfin" and keeps polling.
- **Polling**: the interval is the summary's `pollSeconds` (at least 10 s), one request at a time, none while
  the tab is hidden, an immediate refresh when it comes back.
- **The bubble**: `position: fixed`, `z-index: var(--jf-zIndex-drawer)` (1200: above the app bar at 1100, below
  menus and dialogs at 1300), 360 px wide on a desktop and the screen minus 16 px below 600 px, at most 70 % of
  the screen high with its own scroll, an arrow on the icon's centre, right-aligned to the icon. It closes on a
  `pointerdown` outside it and the icon (capture phase: this is also how it gives way to Jellyfin's own header
  menus, whose opening is a click outside it), on Escape (focus returns to the icon), on a click on the icon, and
  on `hashchange`/`popstate`. It never navigates and the URL never changes. Healthy services beyond six are
  folded behind one line so that incidents and maintenance are not buried under a long list of green dots.
- **Colours** come from Jellyfin's `--jf-palette-*` variables with a fallback each; violet (not in the palette)
  is `--jellyportal-violet` (`#b388ff`). Orange is only ever "degraded". The pulse of "maintenance in progress"
  stops under `prefers-reduced-motion`.
- **Logging**: every `console` call starts with the literal `'[JellyPortal]'` (checked by a test, which is why
  there is no `LOG` constant). No `innerHTML` and nothing built from server text but `textContent` (tested).
  The client and the server are tied by tests: the states and failure reasons the client words are exactly the
  ones the server can send.
- **Dev builds are not cached by the browser between rebuilds** (`no-cache` + ETag), but the `?v=` is the plugin
  version, so every dev build is `0.0.0.1`: hard-reload if a stale script is suspected.

## Language (English by default, French available) - owner's request, 2026-10-14

The owner first specified a French interface, then said (2026-10-14) that he had wanted English "if feasible", and asked for a
real internationalisation with a **Language** setting: English, Français or Auto, **English by default**. The repository itself
was already English; only the interface texts and the tests that assert them were French.

- **`language` is `en`, `fr` or `auto`** (`Summary/Languages.cs` is the one list; anything else is refused by the settings
  endpoint as `invalid_language` and reads as `en` if it is ever found stored). It reaches the browser as `SummaryDto.language`
  (the *setting*, not a resolved language). **`auto` is resolved in the browser, for each viewer**, from `<html lang>`, which
  jellyfin-web writes from the viewer's own display language; the server cannot know it. Anything that is not French is English.
- **All the texts of the bubble live in the browser**, in two flat tables, `TEXT_EN` and `TEXT_FR`, with `\w+` keys
  (`state_down`, `reason_timeout`, `h_incidents`...) and `{0}` placeholders, read through `text(lang, key, args)`. The tables must
  have the same keys, the same placeholders, and a sentence for **every state and every failure reason the server can send**: the
  convention tests (`TheClientKnowsEveryState...`, `...HasASentenceForEveryReason...`, `EveryLanguageOfTheClientHasTheSame...`)
  and the Node tests enforce it, so a new reason nobody worded fails the build instead of showing as a blank. **The server never
  sends a sentence meant for a person**: it sends codes and numbers (`reason`, `siteName`, `services`, an error code).
- **Dates and times use a fixed locale per language** (`localeOf`: `fr-FR`, `en-GB`), both with a 24-hour clock, rather than the
  browser's own, so a screenshot, a test and the owner's screen agree. The helpers take the language as their last argument.
- **The settings page** (`configPage.html`) has the same shape: one table `T = { en: {...}, fr: {...} }` between `/*T-begin*/`
  and `/*T-end*/`, `data-t="key"` on the markup, and every message kept as a key so that choosing another language rewrites the
  page *and* a message already on screen at once (a preview: only Save keeps it). A failure reason and a refused setting share
  one namespace, `reason_<code>`; a C# test checks that every `SummaryFailure` and every `invalid_*` code has its sentence twice.
- **To add a language**: a `TEXT_XX` table in the client, an entry in the page's `T`, `Languages.All`, an `<option>` in the page's
  selector, and `localeOf`; `TheLanguagesTheServerAcceptsAreTheOnesTheClientAndThePageHave` lists exactly what is missing.
- **The e2e scripts take `JP_LANG=en|fr`** (English by default), set it through the plugin's own settings endpoint, check the
  wording of that language and write screenshots under `./screenshots/<language>/`. `behaviour.py` also checks `auto` with
  browsers in `fr-FR`, `en-US` and `de-DE`, and an explicit language against a browser in the other one.
- **Not verified**: the wording in English was written by the model, not reviewed by a native reader; the French is the original.

## Server behaviour (specified by the owner, refined 2026-10-13)

1. **Admin config page** (dashboard): status portal URL; **the portal's display-device API key
   (required)**, stored server-side and never sent to a browser; client polling interval (default
   60 s); server cache TTL (default 30 s); "maintenance coming up" window (default 24 h, 1 h to 30
   days); priority services (by name, one per line, case-insensitive); visibility (all users / admins
   only). Without a URL or key the state is `unknown` with `reason: not_configured`, and the config
   page says what is wrong in words.
   **There are two portal addresses and they must never be confused** (owner's request, 2026-10-14): `portalUrl` is
   what the server asks the portal with (often private, e.g. a LAN address), `publicUrl` is optional and is the only
   address a browser ever receives, as `portal.url` of the summary, where it is the link "Ouvrir le status portal". A
   blank `publicUrl` is `portal.url: null` and the bubble has no link: **never fall back to `portalUrl`**. Before this
   the summary carried the API address to every signed-in user (rc.1 did), which is why `SummaryCalculator` only takes
   the public one and why `SummaryServiceTests` asserts that the private address is in no JSON in any state. Both go
   through the same validation (`PortalClient.TryBuildUri`: http(s), a host, no credentials, no parameters).
   **The settings page (`Configuration/configPage.html`, in both languages, reachable from the dashboard sidebar and
   from Plugins) talks only to this plugin's own endpoints**, all admin-only (`RequiresElevation`):
   `GET/POST /JellyPortal/Config` and `POST /JellyPortal/Config/Test`. It must never use Jellyfin's generic
   `getPluginConfiguration`/`updatePluginConfiguration`: that API would hand the portal key to the browser, and
   posting the whole object back would erase it (a test pins this). The view carries `hasApiKey`, never the
   key; **a blank key field means "keep the saved one"** (the page never has it), `clearApiKey` erases it.
   Numbers are clamped by the server and echoed back (polling 10 s-1 h, cache 5 s-10 min, window 1 h-30 days;
   the page takes its `min`/`max` from the server, so the browser's own validation refuses an out-of-range
   value before it is sent); an address that is not plain `http(s)://host[:port][/prefix]` is refused with a
   sentence. "Tester la connexion" asks the portal now with the address and key *as typed*, saved or not (an
   explicit admin action, so the one sanctioned wait on the network) and answers in words per failure reason.
   The page writes text with `textContent` only, never HTML. A refused value (400) is a normal answer, not a
   console error.
2. `GET /JellyPortal/Summary`, `[Authorize]` (any signed-in Jellyfin user; `403` for a non-admin when
   visibility is "admins only", and the client then does nothing). Queries the portal **server-side**,
   caches the *raw reading* for the TTL (N browsers = one request to the portal; a failure is cached
   for the same time so a dead portal costs one timeout per TTL, not one per browser) and **recomputes
   the state on every request** against the portal's clock, so a window that starts between two
   readings turns "soon" into "in progress" on time. The summary carries `pollSeconds` (the configured polling
   interval), so a running page follows a changed setting at its next poll. Returns `SummaryDto` (`Summary/SummaryDto.cs`:
   every property has an explicit JSON name, because the host's JSON options are PascalCase and could
   change). It never returns a 5xx for a portal problem.
3. An endpoint that serves the client JS/CSS (`[AllowAnonymous]`: the script has to load before
   sign-in, and it carries no data), registered with File Transformation for injection into
   `index.html`.
4. Portal unreachable, slow, refusing or answering nonsense -> state `unknown` with a `reason` code,
   never an exception and never red. Codes: `not_configured`, `device_api_disabled` (portal answered
   404), `bad_api_key` (401), `unreachable`, `timeout`, `bad_response`, `portal_outdated` (answered
   without `"detail":"full"`: a portal before 1.12.0). Only the code leaves the server; the exception
   text, which can name internal addresses, stays in the log.

### Data source: the portal's display-device API, with `detail=full`

The plugin reads `GET <portal>/api/device/summary` with the key in the **`X-Api-Key` header only**,
asking for **exactly** `?sections=services,incidents,maintenance,announcements&services=all&detail=full`.
**Never** `resources`, `vms` or `jellyfin=1`: that API is not subject to the portal's public-visibility
switches, and this plugin shows its data to every Jellyfin user, so those would expose the inside of
the server. `detail=full` (portal 1.12.0, `device_api.py`) lifts the screen-sized limits and adds the
`service_names` arrays and the maintenance `description`; the contract is the portal's, and
`DevicePayloadParser` reads exactly it. The parser is strict about shape and tolerant of extras.

Decisions made with the owner, which the code and tests encode (change them only on his word):

- **The plugin computes its own state**, with the priority of the table above. It does not use the
  portal's `overall`: the portal ranks degraded above maintenance, this plugin does not.
- **An open incident counts as at least `degraded`**, even with no service marked down (a hand-made
  incident must show). A `down` service still wins, and so does a maintenance in progress, by the table.
- **In progress** = the portal's `state == "active"` **or** the clock is between `starts` and `ends`
  (the portal's flag only flips on its next check cycle). A window past its end but still flagged
  active is still in progress. A service set to `maintenance` by hand with no window counts too, with no
  time left to show.
- **Clock:** the portal's `now` is the reference. The estimate is `now + time elapsed here since the
  reading`; this machine's absolute clock is never compared with a portal time. `SummaryDto.now` carries
  it so the browser can correct its own skew.
- **Services the admin excluded from the portal's overall status** are absent from its services list
  but not from its windows and incidents. A window or incident naming only services missing from a
  *complete* list is shown in the panel but does not change the icon; if the list was cut (`total` above
  the items sent) nothing is inferred.
- **Priority services** (by name) only put a maintenance or incident forward in the panel (first,
  highlighted). The badge follows the configured window for every service: priority never widens it.
- `slow` and unrecognised statuses are OK for the icon (neutral dot in the panel). Announcements never
  change the icon. A manual maintenance, a window and an incident are all shown in the panel.
- Announcement and maintenance text is plain text for the browser (`textContent`), never HTML.

The global state and the panel content come from **pure code with no Jellyfin dependency**
(`Jellyfin.Plugin.JellyPortal/Summary/`), unit-tested in `Jellyfin.Plugin.JellyPortal.Tests`, which
include the 64 combinations of conditions against the table; a convention test keeps that folder free
of Jellyfin/ASP.NET references.

## The status portal side (a different repository)

The portal is `Adam4125-officiel/Status-Portal` (Flask + SQLite; a sibling clone exists on the dev VM).
Work on it happens in **its** repository, on a branch, with a draft PR that **the owner reviews and
merges himself**; nothing is merged there without his word. It has its own strict `CLAUDE.md`
(branch + PR, version bump, convention tests, run the real server): follow it there.

- The owner decided the data source is its machine-to-machine **display-device API**
  (`/api/device/summary`, keyed, versioned, `now`, UTC with `Z`, open incidents only, excluded services
  already left out), not the public `/api/status`.
- Its limits were cut for an ESP8266 display, so the portal got an **opt-in `detail=full`** parameter
  (portal 1.12.0): without it the answer is byte-for-byte what 1.11.1 sent (pinned by a golden test
  there), with it the limits are generous but bounded, services of incidents and windows come as name
  arrays and windows carry their description. The answer says `"detail":"full"` so a plugin can tell a
  portal that honoured it from an older one.
- **Portal 2.2.0 adds three optional things to the `detail=full` answer** (the request URL is unchanged; `impact=1` is
  NOT needed in full mode and the plugin never sends it). Every key is optional and the parser tolerates each one missing,
  null or of the wrong type (an older portal, 1.12.0 to 2.1.x, sends none of them and must read exactly as before):
  a service item may carry `"impacted_by":[names]` (present only when the service is impacted by a maintenance; `[]` when
  the portal hides the names because the service does not publish its dependencies); a maintenance item may carry
  `"target"` (public label such as `VM: Media`), `"extended":true` + `"original_ends"` (ISO UTC), and always has
  `"updates":[{"at","message"}]` (newest first, at most 3, plain text). The parser keeps `ImpactedBy` as null (not impacted)
  versus a list (impacted, possibly with no names); the summary carries `impacted` + `impactedBy` per service and
  `target`, `extended`, `originalEnds`, `updates` per window, always present. **Impact is display only**: it never changes a
  service's status, the icon's state or any count (a test pins it), and an impacted healthy service is never folded away.
  Its colour is pink (`--jellyportal-impact`, `#f48fb1`), distinct from violet (maintenance), orange (degraded), red,
  blue and green. Messages are rendered with `textContent` only. Fixtures for it: `Fixtures/portal-2.2.0/`, captured from
  the portal's own route; the fake portal's scenarios `impact`, `maintenance_details` and `details_busy` serve the new
  keys, and every other scenario is what an older portal sends.
- The fixtures in `Jellyfin.Plugin.JellyPortal.Tests/Fixtures/` are real answers produced by the
  portal's own code; the fake portal in `dev/` must keep honouring exactly that contract.

## Releases

Tags: `vX.Y.Z-rc.N` (pre-release, **N from 1 to 99**) or `vX.Y.Z` (stable). Anything else fails the
workflow. Regex `^v\d+\.\d+\.\d+(-rc\.\d+)?$`, plus: `rc.0` and `rc.100` or more are refused.

| Tag | Jellyfin version |
|---|---|
| `vX.Y.Z-rc.N` | `X.Y.Z.N` |
| `vX.Y.Z` | `X.Y.Z.100` |

**The stable release is the highest number of its series, on purpose** (owner's decision,
2026-10-13; the first mapping, stable = `.0`, had it *below* its own RCs, so a Jellyfin that had
installed `rc.2` was never offered the stable). `.100` is above every possible RC (`.1`..`.99`) and
below the next series' first candidate. Tests pin all of this; `STABLE_BUILD` in
`tools/release_info.py` is the one definition.

Jellyfin versions are four numbers with no suffix. Semver meaning: `Z` fix, `Y` feature, `X`
breaking (a new major Jellyfin, an incompatible config change).

- A **stable** tag is only valid on a commit that already carries a `vX.Y.Z-rc.N` tag of the same
  version (`tools/release_info.py --check-rc-on`).
- `.github/workflows/release.yml` (any `v*` tag, one at a time via `concurrency`): validate the tag
  -> build with `-p:Version=...` -> tests (nothing is published if any fails) -> changelog from
  conventional commits -> zip + MD5 -> GitHub Release (pre-release for an RC) -> `manifest` branch.
  The manifest job downloads the zip from its **public URL** and checksums that, so the manifest
  always matches the bytes Jellyfin will fetch. It is a separate job: "Re-run failed jobs" repairs
  a failed manifest update without rebuilding.
- **Manifest branch** (orphan `manifest`, written only by the workflow): `manifest.json` (stable
  releases) and `manifest-unstable.json` (RCs **and** stables). RC -> unstable only; stable -> both.
  10 highest versions kept per manifest. Each entry: `version`, `changelog`, `targetAbi`,
  `sourceUrl`, `checksum` (MD5), `timestamp`. URLs (in the README):
  `https://raw.githubusercontent.com/Adam4125-officiel/Jelly-portal/manifest/manifest.json` and
  `.../manifest/manifest-unstable.json`.
- `build.yaml` holds the Jellyfin packaging metadata; its `version` is the placeholder `0.0.0.0`.
  `Directory.Build.props` defaults `Version` to `0.0.0.0` for local builds only.
  `tools/package_plugin.py` **refuses a DLL that does not contain the version it is told it has**
  (and a version whose last part is outside 1..100).
- `tools/package_plugin.py` also checks the version string against the **wide, NUL-terminated**
  resource inside the DLL with both ends anchored: a plain substring test would accept `0.1.0.1` in a
  `0.1.0.100` build. Tested against real DLLs, not only fakes.
- GitHub Actions run steps under `bash -e` **without** `pipefail` unless `shell: bash` is set; the
  workflows set it as a default. Keep it, or `cmd | tee` will mask failures. Pass values to scripts
  through `env:`, never inline `${{ }}` inside `run:` (a tag name is attacker-shaped input).

The owner's steps (also in the README): merge PRs on `main`; `git tag vX.Y.Z-rc.1 && git push origin
vX.Y.Z-rc.1`; test on production through the unstable repository; on a bug, fix and tag `rc.2`;
when an RC is validated, the owner tags `vX.Y.Z` on that RC's commit.

## Git workflow and branch protection

Enabled on 2026-10-13 at the owner's request, as two GitHub **rulesets with no bypass actors**
(admins are not exempt; editing a ruleset is the only way around them, and that is the owner's call):

- **`Protect main`**: a pull request is required (**no reviews required**: the owner works alone);
  the checks **`Build and test`**, `Client JS syntax` and `Release tooling` must pass; no force-push
  (non-fast-forward) and no deletion. The branch does not have to be up to date with `main`.
- **`Protect release tags`** (`refs/tags/v*`): no deletion, no update (so no moving), no force. Creating
  a tag is allowed, and that is how a release starts. The `manifest` branch is not covered: the
  release workflow pushes to it.

Working rules that follow:

- One branch at a time per topic (`feat/...`, `fix/...`), small Conventional Commits, a PR into `main`.
  Open the PR as soon as the first push is done so CI runs. **You may merge your own PRs once the
  three checks are green**, with a regular merge commit (`gh pr merge N --merge`), not squash or
  rebase: the changelog is built from individual commits (`git log --no-merges`), so each small
  commit must survive on `main`.
- A docs-only change also takes a PR. The Status Portal repo's "docs straight to main" shortcut does
  not exist here.
- Tags are cut on `main` after the merge. An RC whose release workflow failed is **not** repaired by
  deleting its tag (that is blocked); fix the cause and tag the next RC.
- The release workflow is read from the tagged commit, so a fix to `release.yml` only takes effect
  from the next tag.

## Handoff: where the work stands and where to pick it up (written 2026-10-14, evening)

Read the rest of this file first; this section is only the state of play. The owner talks French; this repo is English.

**Released:** `v0.0.1-rc.1` (empty plugin, the release test), `v0.1.0-rc.1` (the client itself) and **`v0.1.0-rc.2` (Jellyfin
`0.1.0.2`)**, which adds the icon in the playback header, the separate public address for the bubble's link, and English/French
with a Language setting (English by default), and then **`v0.1.0` (Jellyfin `0.1.0.100`), the first stable release**: the owner
tested rc.2 on his own production, reported it stable and told Claude to release it (2026-10-14). It was tagged on the rc.2
commit `837d77d`, **not on `main`'s head** (two docs/test commits came after; the release tooling refuses a stable tag on a
commit that carries no RC tag). The stable build is code-identical to rc.2 and went through the same checks again (installed from
a catalog with only the stable repository: it offers `0.1.0.100` alone; 338 bubble checks and the playback check in Modern and
Legacy passed). All PRs (#1-#11) are merged. The owner can stay on the unstable repository, which offers stables too.

**`v0.2.0` (Jellyfin `0.2.0.100`) is the current stable release (2026-12-19)**: the portal 2.2.0 details (impacted
services, maintenance target, "Extended" badge and progress notes, see *The status portal side*). PR #13 merged;
`v0.2.0-rc.1` was tagged by Claude on the branch head `b7e79f1` before the merge (that commit is on `main` through the merge
commit; next time, cut the RC on `main` after the merge as this file says), and `v0.2.0` on that same commit after the owner
tested rc.1 on his production with Status Portal 2.2.0 and declared it stable. They need Status Portal >= 2.2.0 and degrade
cleanly before it (older portal: no key, no line). Known limit: the portal's progress notes are Markdown and are shown here as
plain text (asterisks visible).

**The portal side is done:** Status Portal **`v1.12.0` is stable** (the owner asked for it on 2026-10-14; PR #29 merged, tag and
release cut from that repository). The plugin needs >= 1.12.0 (`detail=full`).

**Next, in order:**
1. **Nothing is pending.** The owner uses the Modern layout (his screenshot: library tabs in the app bar, round avatar). When he
   reports a bug, ask for the `[JellyPortal]` lines of the Jellyfin log and the exact text of "Test the connection". A fix is a
   new RC of the next version (`v0.1.1-rc.1`, ...), never a moved tag, and promoting it to stable needs his explicit word again.
2. Coming from rc.1, the interface is English until the Language setting is changed, and the bubble has **no link** until
   a public address is entered (rc.1 linked to the address the plugin asks the portal with, and sent it to every signed-in user,
   which is why that address no longer reaches a browser at all). Say so if he is surprised.
3. Anything new is proposed to the owner first.

**Verified on the rc.2 artifact itself (installed from the unstable catalog on the Dockerised Jellyfin 12.2, not a local build; the stable `v0.1.0` is the same code):**
`bubble.py` 1644 checks, 0 failures **in English and again in French** (16 scenarios x Modern/Legacy x desktop/phone), `behaviour.py`
72/0, `player.py` 128/0, and against **his real portal 1.12.0** the settings page's "Test the connection", the summary and the
bubble in both languages and the four layouts (his portal was healthy at the time, so only the OK state and one `slow` service were
seen with real data). No answer of the plugin to a non-administrator contains the private address or the key (403 on the
configuration endpoints, checked). Earlier: 358 C# tests, 36 Node tests, `config_page.py` 43/0 per language.

**Known limits / not verified (say so in any report):** Jellyfin Desktop, the Android app, a real touch device and the TV layout were
never tried (only a desktop Chromium at 1280 and 390 px; a hidden tab is simulated by overriding `document.hidden`; Legacy is
driven as `desktop-legacy`/`mobile-legacy` through `localStorage.layout`); fullscreen over the player was not run; **the English
wording was written by the model and not reviewed by a native reader**; incidents and maintenance were never seen with real data
(nothing is created in the owner's portal for a test); when the player fades its controls an open bubble stays open and its arrow
points at the (invisible) icon, a deliberate choice that the owner may want to change.

**To resume a session on the dev VM** (state lives in `dev/data/`, gitignored; Docker container `jellyportal-dev`, stopped when idle):
```
export PATH=$HOME/.dotnet:$HOME/.local/node/bin:$PATH
dev/dev.sh --no-logs                                   # build, package like a release, install, restart Jellyfin 12.2
python3 dev/jf.py configure --cache 5 --poll 10        # then restart: the e2e scripts expect a 5 s cache and a 10 s poll
(nohup python3 dev/fake_portal.py --host 172.17.0.1 --port 8099 > dev/data/fake-portal.log 2>&1 &)
JP_LANG=en dev/data/venv/bin/python -u dev/e2e/bubble.py     # ~4 min; JP_LANG=fr for the French run; never two e2e at once
dev/data/venv/bin/python -u dev/e2e/behaviour.py             # ~5 min
dev/data/venv/bin/python -u dev/e2e/player.py                # ~3 min, plays a real clip it makes itself
dotnet test Jellyfin.Plugin.JellyPortal.sln; node --test client-tests/*.test.js; python3 -m unittest discover -s tools/tests; python3 -m unittest discover -s dev/tests
```
**Read the logs of a run, not the exit code of a wrapper script**: `echo "... $(date) ... $?"` reports the status of `date`, and a
crashed Python script looked like a pass once. Do not run `dev/dev.sh` while an e2e script runs (it restarts the container). To test a
real release, **remove the local build first** (`rm -rf "dev/data/config/plugins/Jelly Portal_0.0.0.1"` with the container stopped)
and add the unstable repository on purpose (`jf.py repos <File Transformation manifest> <unstable manifest>`), otherwise Jellyfin
replaces or shadows it silently; to go back to local builds, remove the Jelly Portal repository again and the catalog build.
The dev admin and a `viewer` user are in `dev/data/dev-*.json` (random passwords, gitignored); the dev Jellyfin listens on 127.0.0.1
only. `player.py` creates a throw-away "Test" library and a VP9 clip under `dev/data/media/Test`.

## Project phases and gates

1. **Phase 1 - repository and release machinery.** Done and approved by the owner (2026-10-13).
2. **Release test** with an empty plugin: done 2026-10-13 (`v0.0.1-rc.1` = Jellyfin `0.0.1.1`; the
   Release, the unstable manifest entry and its MD5 were checked, and a Dockerised Jellyfin 12.2.0 with
   File Transformation 3.0.2.0 installed and loaded it from the unstable URL with no ABI warning).
3. **Phase 2 - the plugin.** Plan validated by the owner on 2026-10-13. Order of work:
   1. the portal's `detail=full` PR (draft, owner reviews and merges; he then installs a portal RC on
      his production through the portal's updater);
   2. meanwhile, plugin PRs that do not depend on it, built against a **fake portal that honours exactly
      the contract of that PR**: pure logic, client + endpoint, config page, injection, bubble;
   3. once the portal is merged and its RC is running at the owner's, point the real client at the
      real portal;
   4. `v0.1.0-rc.1` (never a stable) and a final report: Playwright screenshots of every state with
      the bubble open, Modern and Legacy layouts, desktop and mobile; what was and was not tested;
      known limits.
   **A real blocker, notably the File Transformation registration by reflection, means stopping and
   asking the owner, not working around it.**

## Dev loop and tests (mandatory in phase 2)

- **Jellyfin 12.2 in Docker** on this VM (`jellyfin/jellyfin:12.2`, container `jellyportal-dev`), listening on
  `127.0.0.1:8096` only, File Transformation 3.x installed in it. Everything lives under `dev/data/`
  (gitignored). `dev/jellyfin.sh up|down|restart|logs|reset`; `dev/jf.py` is a stdlib Jellyfin admin client
  (`bootstrap`, `repos`, `packages`, `install`, `plugins`, `configure`, `create-user`, `summary`, `get`).
- **`dev/dev.sh`**: build -> package with `tools/package_plugin.py` (the release's own path) -> install as
  `Jelly Portal_0.0.0.1` -> restart -> show the plugin's log lines. **The dev Jellyfin must not have the Jelly
  Portal repository configured** (only File Transformation's): plugins auto-update by default, and at startup
  Jellyfin silently replaced the 0.0.0.1 dev build with the newest release from that repository. To test a
  real release, add the unstable repository on purpose and install from the catalog.
- **The plugin's configuration** is written with `dev/jf.py configure` (an XML file, read at start, so restart
  after). It cannot be posted through Jellyfin's configuration API: the key is `[JsonIgnore]`d on purpose.
- **Fake status portal** `dev/fake_portal.py`, bound to the Docker bridge gateway (`172.17.0.1:8099`, reachable
  from the container, not from the LAN). It answers exactly the plugin's request and **refuses anything else
  with a loud 400** (a query naming `resources`, `vms` or `jellyfin` above all). Scenarios, switchable while
  it runs (`curl -X POST http://172.17.0.1:8099/__scenario/NAME`): `ok`, `slow`, `down`, `degraded`,
  `incident_only`, `maintenance_ongoing`, `manual_maintenance`, `maintenance_soon` (in 2 h), `maintenance_far`
  (in 3 days), `muted_window`, `announcements`, `busy` (everything at once), and the failures `timeout`,
  `disabled` (404), `bad_key` (401), `outdated` (no `detail` marker), `bad_json`, `bad_gateway`, `slow_answer`.
- **The fake must keep the real portal's shape.** `Jellyfin.Plugin.JellyPortal.Tests/Fixtures/portal-1.12.0/`
  holds real answers captured from the portal's own route; `dev/tests/test_fake_portal.py` compares the fake's
  keys, key order and timestamp format with them, and `PortalContractTests` parses them with the real parser.
  If the portal's contract changes, re-capture the fixtures from its real route, never by hand.
- **End-to-end checks in a real Chromium** live in `dev/e2e/` (run by hand against the Docker Jellyfin, not in CI;
  `dev/data/venv` holds Playwright): `common.py` (launch, real login, a `Recorder` of console/page errors/failed
  requests/response bodies) and `config_page.py` (the settings page against every fake-portal failure, key
  never received, save/clear/refuse). Jellyfin's own client logs a console error before sign-in (a refused
  WebSocket); "no console error" therefore means none *of ours*: a `[JellyPortal]` error/warning, a page error
  naming the plugin, or a failed request under `/JellyPortal/`.
- C# unit tests for the state computation (every priority, every combination), the client, the cache and
  the configuration, run by `ci.yml`; so do the Python tests of `tools/` and `dev/`.
- **Playwright headless** screenshots of the header and the open bubble for every scenario, in **Modern and
  Legacy** layouts, **desktop and mobile width**, saved in `./screenshots/`. Look at them yourself (Read the
  PNG; that is also how the owner sees them) before saying it is done. Check specifically that it is **a
  bubble anchored to the icon** and that **the URL does not change when it opens**.
- Check the Jellyfin log: the plugin loads with no ABI warning, and a Jellyfin **without** File
  Transformation still starts.
- Node and the .NET SDK are installed per-user: `export PATH=$HOME/.dotnet:$HOME/.local/node/bin:$PATH`.
  Playwright needs its own browser download (`pip install playwright`, then a scratch virtualenv).
- **Verified live (2026-10-14), not just unit-tested:** the Summary endpoint through a real Jellyfin 12.2 for all
  12 state scenarios and all 7 failure scenarios (always HTTP 200, one clear `[JellyPortal]` warning line per
  failure, no stack trace, 5.1 s on a portal that never answers); 60 browser polls inside one cache lifetime
  produce 1 request to the portal; 401 without a token, 403 for a non-admin when set to administrators only;
  the key appears in no JSON answer, including Jellyfin's own `GET /Plugins/{id}/Configuration`, and stays in
  the XML on disk.

## Repository map

```
Jellyfin.Plugin.JellyPortal/         the plugin: Summary/ (pure logic), Portal/ (client, cache, service), Api/ (controller),
                                     Configuration/, Web/ (client JS)
Jellyfin.Plugin.JellyPortal.Tests/   xunit; also guards that build.yaml, the csproj and this file agree
tools/                               release scripts (Python) + tests in tools/tests; check_js.sh
.github/workflows/                   ci.yml, release.yml
build.yaml  Directory.Build.props    packaging metadata; version placeholder
dev/                                 fake portal, dev.sh, jellyfin.sh, jf.py and their tests (dev/data is gitignored)
refs/  screenshots/  artifacts/      local only, gitignored
```

Run before pushing: `dotnet test Jellyfin.Plugin.JellyPortal.sln`,
`python3 -m unittest discover -s tools/tests`, `tools/check_js.sh`.
