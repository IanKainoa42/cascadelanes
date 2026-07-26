# Home Screen Trooper Exhibition — Design

Date: 2026-07-25

## 1. Overview

Add an ambient, auto-rotating showcase to the home screen (`#home` in `app/www/index.html`) that cycles through the 5 playable trooper classes — rifle, sniper, shotgun (SMG), shield, burst — rendering each with its real shard silhouette and live-spinning armor ring, dimmed behind the existing PLAY hexagon as atmosphere. A separate, fully legible stat card shows that trooper's real stats pulled live from the game's own constant tables. `zomboid` is excluded — it's a horde-mode-only enemy type, not part of the player-buildable roster (confirmed against `WATCH_SECTORS`'s 5 keys and the class-mark maps used throughout the codebase).

Today the home screen is a plain DOM overlay with zero canvas rendering; the main sim/draw loop is explicitly gated off while `body[data-screen="home"]` (`app/www/index.html:3263-3267`). This feature adds the first canvas-driven visual to that screen.

## 2. Visual & Animation Design

- A new `<canvas id="homeCanvas">` is inserted as the first child of `#home` (`app/www/index.html:379`), styled `position:absolute;inset:0;z-index:-1`. Because `#home` is already `position:fixed` (establishing a stacking context) and its existing children (`h1.wordmark`, `#playHex`, `.home-nav`, etc.) are unpositioned/static, a `z-index:-1` child paints below that static-content layer — the standard decorative-background-canvas trick. The canvas is sized to `#home`'s bounding box and scaled for device pixel ratio the same way `#cv` already is.
- One trooper is centered in the canvas at a medium-large scale, rendered at reduced global alpha (~0.45) and muted color via `drawTriBeing`'s existing `dim` parameter — enough presence to read as a deliberate exhibit, not so much that it competes with the PLAY button or wordmark for attention. This matches the project's "quiet, glanceable" visual language.
- Cycle order: rifle → sniper → shotgun → shield → burst → repeat. Each class holds for ~4 seconds, then fades out (~0.3s) and the next fades in (~0.3s) — a simple sequential fade rather than a true crossfade of two simultaneously-rendered troopers, to keep the render path simple.
- While a trooper is shown, its facing eases slowly back and forth across a small arc (a "looking around" idle). This is deliberate: `updateRing`'s momentum/inertia layer (`app/www/index.html:952`) reacts to facing changes by giving the ring a whip/lag, so the idle sway is what actually demonstrates the "free-spinning bearing" mechanic, not just the ripple breathing which would be visible even standing still.
- The armor ring is always shown at full health for every class — no scripted damage or regen. Real matches have no armor regeneration, so faking a break-then-heal cycle would misrepresent how the mechanic actually works. The idle spin/sway/ripple already demonstrates that the ring exists and moves independently of the body.
- The stat card is explicitly NOT dimmed. It is a separate, fully legible foreground DOM panel styled consistently with the existing `.home-rec` / `.chip-link` elements, positioned clear of the PLAY hexagon (e.g. anchored near the top of the screen, below the wordmark). It cross-fades in sync with the canvas trooper swap. Reconciling the "dimmed background" and "fuller stat card" requirements: the trooper+ring is the dimmed ambient layer, the stat card is a distinct, undimmed UI element — never rendered as part of the dimmed canvas layer itself.
- Stat card contents per class: class name/role, HP, Range, Move, Reload, Cone angle, Pellets (where applicable), plus a compact accuracy-by-range readout.

## 3. Data Source

All numbers are read directly from the live constant tables at render/cross-fade time — `WEAP[type]`, `UNIT_HP[type]`, `HIT_TABLE[type]` (`app/www/index.html:666-668`) — with zero hand-copied values. This mirrors the existing `renderStatsRef()` pattern (`app/www/index.html:2624`), whose own comment states the numbers are "regenerated every time... never hand-typed, never stale." Any future balance tuning automatically reflects in the showcase with no additional maintenance.

## 4. Technical Architecture

### Rendering plumbing
- `const cv=document.getElementById('cv'),ctx=cv.getContext('2d');` (`app/www/index.html:1063`) changes `const ctx` to `let ctx`. `HEXR` is already declared `let` (`app/www/index.html:1017`).
- Verified by reading the full body of `drawTriBeing` (`app/www/index.html:2956-2977`): every helper it calls either takes `ctx` as an explicit parameter already (`shardPieceInto(ctx,...)`, `ringWedgeInto(ctx,...)`) or is pure math with no canvas dependency (`subRimPt`, `facingFacet`, `bodyFire`). The only global-`ctx`/`HEXR` reads happen directly inside `drawTriBeing`/`drawUnit` themselves. This means no signature changes are needed on `drawTriBeing`/`drawUnit`/their helpers — a showcase render can temporarily swap the module-level `ctx`/`HEXR` bindings, draw, and restore them.
- This swap is safe because JS is single-threaded (no interleaving mid-swap) and the board's real `draw()` never runs while `data-screen==='home'` — the two rendering paths are already mutually exclusive by the existing home/battle screen gate, so there's no scenario where a swapped `ctx` leaks into a board frame or vice versa.
- Showcase render sequence per frame: save current `ctx`/`HEXR` → set both to the home canvas's context and the showcase's chosen scale → clear/translate/draw the current showcase unit via `drawUnit`/`drawTriBeing` → restore `ctx`/`HEXR`.

### Showcase unit / armor ring
- One lightweight object per class, created once: `{type, hex:undefined, alive:true, facing:<eased value>, faceAngle:<eased value>, underFireMs:0}`. `armorInit(u)` (`app/www/index.html:854`) is called once per object to seed `u.ring`.
- Each home-screen frame calls `updateRing(showcaseUnit, dt)` (`app/www/index.html:947`) directly for the currently-visible unit — bypassing `ringTick`, which iterates the real global `units[]` array and is irrelevant here.
- Verified safe: `updateRing`'s threat-response path (`ringBestRest`, which needs a threat angle) only activates when `u.underFireMs>0` (`app/www/index.html:960-964`). A showcase unit never sets `underFireMs` above 0, so that path — and the NaN-angle risk it could otherwise introduce — never executes. `ringOpenMap` (referenced via `facetWallBlocked`) already treats an unresolved `centers[hex]` as "fully open," so the ring idles with even plate spacing and no wall-crowding logic, which is exactly the desired standalone behavior.
- Idle facing sway is produced by directly nudging the showcase unit's `facing`/`faceAngle` over time in the showcase's own update step — this is what feeds `updateRing`'s momentum-kick logic (`app/www/index.html:952`) and makes the ring visibly lag/whip.

### Loop integration
- Rendering is driven from the existing single `loop()` function (`app/www/index.html:3261`), not a second `requestAnimationFrame` chain. Currently, when `onHome` is true, the loop skips `updateSim`/`draw` entirely (`app/www/index.html:3263-3267`). This changes to: when `onHome`, call a new `drawHomeShowcase(dt)` function instead of doing nothing.
- This preserves the "exactly one `requestAnimationFrame` registration per frame" invariant (see `raf-double-registration-leak` project history) and means the showcase automatically starts/stops in step with screen transitions — no separate lifecycle management needed.

### Device customization consistency
- The showcase resolves each class's silhouette via the same `bodyMaskMap(type)` (`app/www/index.html:843`) the real game uses everywhere else — device-saved shard edits (`BODYPAT`) take priority over shipped art (`BODY_ART`) over the procedural default (`BEING_SHAPE`), exactly as on the battle board. This is a single-source-of-truth consistency choice, not new risk: shipped App Store builds have no `BODYPAT` override, so this only affects Ian's own device during development.

## 5. Scope Boundaries

- Changes land in `app/www/index.html` and are synced to the trio (`index.html`, `cascade-lanes.html`), matching the existing `App:`-prefixed commit convention for this subsystem.
- `lanes.html` (the standalone web build) is explicitly **not** touched. It is a deliberately stale snapshot that predates the shard-silhouette/live-armor-ring system entirely, and per project convention it is caught up as its own deliberate task, not via line-by-line porting.
- Not PRO-gated (`PRO_GATES` untouched) — this is a first-impression/marketing feature and should be visible to every user regardless of Pro status.
- Exactly 5 classes are cycled: rifle, sniper, shotgun, shield, burst. `zomboid` is excluded (horde-only, not squad-buildable).

## 6. Testing Plan

- Manual browser smoke test via `python3 -m http.server 8080` (`app/www/index.html`):
  - Showcase renders behind the PLAY hexagon without blocking taps on PLAY, MULTIPLAYER, or any nav button.
  - All 5 classes cycle in order with correct silhouette, armor ring, and stat card contents; stat card numbers cross-checked against `WEAP`/`UNIT_HP`/`HIT_TABLE` for each class.
  - Leaving the home screen (tapping PLAY or any nav item) cleanly stops showcase rendering with no leftover state or duplicated `requestAnimationFrame` registration.
  - Returning to the home screen (e.g. after a match, via any path that sets `data-screen="home"`) resumes the showcase correctly.
- `cd app && npm run ios:sync` then open in Xcode/simulator to check canvas sizing and z-index stacking behavior on iPhone and iPad form factors — the project has prior history of layout/stacking gotchas (a documented `dock !important` issue) worth explicitly re-verifying here.
- This is a pure UI/rendering feature with no AVFoundation/video involvement, so simulator verification is sufficient per project convention — no real-device requirement.
