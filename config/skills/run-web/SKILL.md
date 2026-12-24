---
name: run-web
description: Drive a web app headlessly on Windows (navigate, click, screenshot, read console/network) when chromium-cli is unavailable. Covers the Flutter-web-specific gotchas (debug mode hangs headless, CanvasKit has no real DOM). Use for any project under w:/balossi, not just one repo.
---

Windows has no `chromium-cli` (it's not an npm package, not bundled here).
This skill replaces it with a small Playwright-based REPL driver, usable for
any browser-driven app, not just Flutter.

## Prerequisites

The driver lives in the socle repository, `w:/balossi/socle/tools/socle_scenarios`
(Playwright pinned by its `package-lock.json`). Cockpit Dev checks Node.js and
Playwright on the workstation page and installs them (`npm ci` +
`npx playwright install chromium` in that folder).

## Files

- `w:/balossi/socle/tools/socle_scenarios/driver.mjs` — headless-Chromium REPL.
  Pipe commands to stdin. `run.mjs` next to it plays `.scenario` files (see
  « Scenarios » below).
- `static-proxy.mjs` (this skill) — serves a static build directory and proxies one
  URL prefix to a real backend. Needed for SPAs whose release build talks
  to the backend on the same origin (no dev server involved).

## Driving any web app

```bash
SCREENSHOT_DIR=/path/to/shots node w:/balossi/socle/tools/socle_scenarios/driver.mjs <<'EOF'
nav http://localhost:PORT
wait-for text=Dashboard
screenshot 01-landing
click text=New item
type Smoke test
press Enter
screenshot 02-after
console --errors
network --failed
quit
EOF
```

Screenshots land in `<SCREENSHOT_DIR>/<SESSION>/` (`SESSION` env var,
default `default`); the latest is also copied to `screenshot.png`.

### Commands

| command | what it does |
|---|---|
| `nav <url>` | launch Chromium (first call) and navigate |
| `wait-for <sel\|text=…> [timeoutMs]` | wait for an element (default 15s) |
| `screenshot [name]` | full-page screenshot |
| `screenshot-element <sel>` | crop to one element |
| `burst <name> [count] [intervalMs]` | screenshot series (`<name>-00.png`…, default 10 × 250 ms) to catch transient UI states |
| `click <sel\|text=…>` | CSS click (works for real DOM apps) |
| `ids [filter]` | Flutter: list the semantics tree (role, `#identifier`, label, centre) — read this instead of a screenshot to find what to act on |
| `tap <query>` | Flutter: click a semantics node by exact identifier, identifier prefix, then exact label, label prefix, label substring; `<query> [n]` picks the n-th match of the first tier that matches |
| `wait-id <query> [timeoutMs]` | Flutter: wait for a semantics node (default 20 s); quote the query (`"SOFIA 0,055 125"`) when it ends with a number |
| `wait-gone <query> [timeoutMs]` | Flutter: wait until no node matches (default 20 s), e.g. a deleted row or a closed dialog |
| `tap-if <query> [timeoutMs]` | Flutter: tap the node if it shows up within the delay (default 3 s), for optional dialogs |
| `auto-tap <query>` | Flutter: from now on, tap this node (exact id or label) whenever it shows up, before each step and while waiting, for dialogs that pop up at any time (survey « Plus tard ») |
| `fill-id <query> \| <value>` | Flutter: tap the field, check it holds the focus (retaps otherwise), select all and type the value through the keyboard, checked; prefer it over `tap` + `type` |
| `scan-id <query> \| <value>` | Flutter: focus the field and type the value at once, like a barcode scanner (no delay, no value check; add `press Enter` if the field expects it) |
| `remember <name> <query>` | Flutter: store the value of the field (or the label of the node) found by the query into `{name}`, usable by the next steps of the scenario (e.g. a provisioning code shown on screen); a `SelectableText` exposes neither: give it a `semanticsLabel` |
| `wait-label <query> \| /pattern/flags [timeoutMs]` | Flutter: wait for a node found by the query whose label matches the JS regular expression (default 20 s), e.g. `wait-label H965SCH647080 \| /À commander : {attendu}$/m`; on timeout, prints the label last shown; the pattern filters the nodes before the query tiers apply |
| `wait-text <text> [timeoutMs]` / `wait-text /pattern/flags [timeoutMs]` | Flutter: wait until the page text (every element's `aria-label` and own text nodes) contains the text, case-sensitive, or matches the pattern (default 20 s); reaches plain text in a `<span>` under `flt-semantics`, which `wait-id` misses; quote a text that ends with a number |
| `read-label <name> <query> \| /pattern/flags [timeoutMs]` | Flutter: same wait, then store the first capture group (or the whole match) into `{name}`, e.g. `read-label avant H965SCH647080 \| /À commander : (\d+)/`; write `\d\d` rather than `\d{2}`, since `{…}` is read as a variable |
| `fill-label <label> \| <value>` | Flutter: focus the field with this label or hint and fill it, checked |
| `login <user> <password>` | Socle apps: two-step login through `fill-label`, waits for the home page |
| `click-xy <x> <y>` | pixel-coordinate click — last resort for a Flutter widget without semantics |
| `hover-xy <x> <y>` | move the mouse without clicking, to reveal hover-only buttons (CanvasKit included) |
| `wheel <x> <y> <dy>` | scroll the widget under (x, y) by dy pixels (positive = down) |
| `fill <sel> <value…>` | fill a real DOM input |
| `type <text>` / `press <key>` | keyboard input at current focus |
| `eval <js-expression>` | evaluate in page, prints JSON |
| `text [sel]` | print innerText |
| `console [--errors]` | dump captured console messages |
| `network [--failed]` | dump captured requests (status + URL) |
| `netcount` | quick count of requests seen so far — cheap progress probe |
| `check-clean` | fail if a console error (`error`, `pageerror`, `crash`) or a failed request (network failure or HTTP ≥ 400) was recorded since the previous `check-clean` (or since the browser started), listing them; end a page-opening test with it |
| `sleep <ms>` | blind wait, use when there's no reliable selector to wait for |
| `probe-boot` | (Flutter only, call before `nav`) instruments `_flutter.loader` to log each boot stage — see Gotchas |
| `quit` | close browser |

`VIEWPORT=1600x1100` (env, default `1280x720`) sets the page size: use it when
a side rail or menu is cut off. Centered widgets (login cards) move with it,
so re-read coordinates from a screenshot after changing it.

`GPU=hardware` (env, default) renders WebGL on the machine's GPU; a machine or
container without one needs `GPU=software` (SwiftShader, much slower for 3D views).

Each `node driver.mjs` invocation is one fresh browser (no session reuse
across invocations). Commands run strictly sequentially even when piped in
one heredoc — don't add manual synchronization.

## Flutter web — critical gotcha: never `flutter run` for headless testing

`flutter run -d web-server` (or `-d chrome`) serves a **debug** build via
`dwds`. In debug mode, dwds deliberately withholds `main()` from executing
until a real debugger attaches to the app's VM-service websocket — this is
by design (so you can debug from the first line), but a headless Playwright
tab is not a debugger, so that websocket never connects and the app **hangs
forever** on a blank page. Symptoms that confirm this diagnosis rather than
a real bug: all ~2000+ DDC module requests succeed (`network` shows no
failures), `console --errors` is empty, but `window.$dartMainTearOffs`
exists (length 1) while `window.$dartMainExecuted` stays `undefined` even
after several minutes. `probe-boot` (called before `nav`) confirms this
directly — it patches `_flutter.loader.didCreateEngineInitializer` and
logs each boot stage; with the debug hang, none of the `PROBE:` lines ever
print.

**Fix: always build release for headless verification.**

```bash
flutter build web
# if it fails with "Avoid non-constant invocations of IconData":
flutter build web --no-tree-shake-icons
```

A release build has no dwds, no debug gate, no VM service — it's a plain
static SPA and boots in Chromium the moment its JS runs (tens of requests,
not thousands — DDC's per-module debug files collapse into one bundle).

### Serving it: static-proxy.mjs

A release build resolves its backend URL relative to its own origin (no
`localhost:8080` debug default), so if the client and backend aren't
already served from the same origin, plain static hosting isn't enough —
API calls 404/501 against the static server. `static-proxy.mjs` serves the
build and forwards one path prefix to the real backend:

```bash
MSYS_NO_PATHCONV=1 node static-proxy.mjs <build/web dir> <port> <api-prefix> <backend-url>
# example (deployment_client, backend already running on 8282):
MSYS_NO_PATHCONV=1 node static-proxy.mjs \
  w:/balossi/deployment/deployment_client/build/web 8767 /deployment http://localhost:8282
```

`MSYS_NO_PATHCONV=1` is required in Git Bash — without it, an argument
starting with `/` (the API prefix) gets silently rewritten into a Windows
path (`/deployment` → `C:/Program Files/Git/deployment`).

Find the right `<api-prefix>` by grepping the client's `main.dart` (or
equivalent) for where it builds its base `Uri` — for Sing-based clients
it's `AppDataControler`'s first argument in `main()`.

### CanvasKit gotcha: there is no real DOM until you click

Flutter's CanvasKit renderer paints everything to a single `<canvas>`.
`querySelectorAll('input')` returns **0** on a fresh page even when a
visible text field is on screen — the native `<input>` backing a field is
only created once that field gains focus. Consequences:

- `click <css-selector>` will time out on anything Flutter-rendered.
- Navigate through the semantics tree instead: an app that calls
  `SemanticsBinding.instance.ensureSemantics()` exposes `flt-semantics` nodes
  with role, `aria-label` and `flt-semantics-identifier` (from
  `Semantics(identifier:)`). `ids` lists them, `tap` clicks them. Socle apps
  do this when the URL carries `?essai`.
- `ids` lists every visible node, including the page behind an open menu or
  dialog; a modal dialog hides the page behind it.
- Fall back to `click-xy <x> <y>` with coordinates read off a screenshot
  only for a widget absent from `ids` (viewport is 1280×720 by default).
- After `click-xy` on a text field, a real `<input>` now exists — verify
  with `eval document.querySelectorAll('input').length` if unsure — then
  `type <text>` goes to it via the keyboard, not `fill`.
- Multi-step forms (e.g. a login that reveals the password field only
  after a first submit) need a `click-xy` → `type` → `click-xy` (submit)
  → `screenshot` → repeat sequence; don't assume all fields exist upfront.

## Non-Flutter web apps (Vite/Node dev servers, etc.)

No special handling needed — start the dev server, poll its port, then use
`nav`/`wait-for`/`click`/`fill` as in the generic table above (real DOM,
`click`/`fill` work directly). See the built-in `run` skill's
`examples/playwright.md` for the general dev-server pattern this driver
was built to substitute for `chromium-cli` in.

## Socle-based apps (gbom, patient_activities…)

- The dev server (`tool/run_dev.dart`, port 8181 for gbom; `socle_dev server
  status <repo>` gives it) serves the web client itself from
  `<app>_client/build/web` under `/web/`: no proxy needed, open
  `http://localhost:8181/web/?essai` (`?essai` turns the semantics tree on). It serves the build's `index.html` as is,
  so build with `MSYS_NO_PATHCONV=1 flutter build web --release --base-href /web/
  --no-tree-shake-icons --no-wasm-dry-run`. Without `--base-href /web/` the page
  stays blank (`flutter_bootstrap.js` refused, MIME `text/plain`); without
  `MSYS_NO_PATHCONV=1` Git Bash turns `/web/` into `C:/Program Files/Git/web/`.
- A failed `flutter build web` empties `build/web`: the server then serves no
  client until a build succeeds. Tell the user.
- `--profile` keeps readable class names in logs and `StackTrace.current`;
  release prints `minified:xx`. Timing differs between the two modes: a race
  seen in release may not show in profile.
- Login: `login <user> <password>`. Ask the user for a dev account, never
  store it. A survey dialog may open on the home page: `tap Plus tard`.
- No URL routes to pages: navigate by labels, e.g. `tap Administration`,
  `tap Sécurité`, `tap Utilisateurs`; `ids` after each step shows what the
  screen offers.
- Socle bricks carry stable identifiers (`ids :` lists only them); prefer
  them to labels, which are translated:
  - `page:<helpId>` on the page title, e.g. `wait-id page:security/users`
    to know a screen is open;
  - `nav:<helpId>` on page entries: side rail, rail sub-menus and the
    entries of a section page (Sécurité, Système…);
  - `group:<id>` on a side-rail group opening a sub-menu
    (`group:administration`);
  - `row:<entity>:<primary key>` on paginated list rows: `tap row:users: [2]`;
  - `menu:<entity>` on the « ⋮ » button of a row;
  - `action:<entity>.<key>` on registered entity actions, as button or menu
    item (`action:users.edit`);
  - `action:<subject>.add` on « Ajouter » buttons (`AddButton` brick):
    subject is the entity name on list pages (`action:users.add`), a noun
    for sub-items (`action:level.add`, `action:item.add [2]`);
  - `menu:<subject>.add` on « Ajouter » menus (`AddMenuButton` brick), whose
    entries carry `action:<subject>.add:<value>` (enum name or key);
  - `tab:<id>` on tabs (`LabeledTab` brick): `tab:general` then the child
    entity name on record tabs, a noun elsewhere (`tab:mailSendings`);
  - `action:montage.<action>` on gbom montage element buttons
    (`addProduct`, `insertElement`, `deleteElement`…, one per element: `[n]`);
  - `field:<entity>.<field>` on Sing field editors and views;
  - `action:back|refresh|save|cancel` on the page toolbar;
  - `dialog:confirm|cancel` on dialog buttons bound to Enter / Escape.
- Each run replays the whole login + navigation: put the full scenario in one
  heredoc, and `> log` the output then `grep` it.
- Temporary instrumentation: `print("SONDE …")` in the widget under study
  shows up in `console`; back up the files first, restore them byte for byte
  afterwards, and rebuild a clean client.
- Review a `burst` as one contact sheet (Pillow: resize each shot to 400 px
  wide, paste 4 per row, label with the time) instead of reading N images.

## Scenarios (automated UI tests)

`<client package>/scenarios/*.scenario` files hold driver commands. Lines before
the first `test <title>` are the preamble; each `test` block is one test, a
failing step fails it (with line, console errors and screenshot) and skips the
following tests of the file. `{base}`, `{user}`, `{password}` are filled in by
the runner, `{unique}` is a token fixed for the whole run, `{date}` is today as
`dd/mm/yyyy` and `{date+30}` / `{date-7}` shift it by days.

Reusable steps: `define <name> {param}…` followed by indented commands, in the
scenario itself or in `*.steps` files. A call `<name> <values>` is resolved in
the scenario, then in the client's `scenarios/*.steps`, then in
`socle/socle_client/scenarios` (login `connexion`, `ouvrir-section {section}`,
security, system and configuration screens), then in
`socle/tools/socle_scenarios/steps`. A name defined twice or shadowing a
command is refused. Inside a `test`, a `finally` line starts cleanup
steps played even when the test failed (restore a preference, delete created
data); a failing cleanup fails the test. `until <query> <max> <step>` plays the
step (a command or a call) while no node matches the query, at most `<max>`
times, with `{tour}` bound to the pass number from 1, and fails if the node is
still absent after the last pass; quote a query that holds spaces, e.g.
`until page:per_op/main_per_op 4 essayer-intervention {tour}`. A failure reports the call chain and the steps played. Run them without VSCode:
`socle_dev tests --scenarios <repo>` (builds the web client if stale, starts the
dev server if stopped, reads the `claude` account from
`<repo>/private/security/users.json`); results show in Cockpit Dev under the
client package, node « Scénarios ».
