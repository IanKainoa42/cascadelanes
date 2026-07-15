# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**Hex Squad Lanes** — a real-time (and turn-based) hex-grid squad tactical combat game. Vanilla HTML/CSS/JS on a `<canvas>`, no framework, no bundler, no build step. Packaged as a universal iPhone/iPad app via Capacitor, plus a browser build deployed to the web. Core mechanics: free unit facing, weapon-cone line-of-sight, fog of war, automated reaction fire, wave/regroup cascades, PeerJS multiplayer, and a "core-kill" shard/armor combat model built from triangular unit silhouettes.

## Files and which one is source

- **`app/www/index.html` is THE source of truth.** It is the single, self-contained ~2280-line game (all HTML, CSS, and JS inline) shipped by Capacitor. Nearly all active development happens here — commits prefixed `App:`.
- `app/www/peerjs.min.js` — vendored multiplayer dependency.
- **Two deploy snapshots exist and diverge on purpose — don't cross-sync them blindly:**
  - Root `index.html` and `cascade-lanes.html` are kept byte-identical to each other and track `app/www/index.html`'s App Store build, including `RELEASE_HIDE_MP` and the PRO paywall gating. `App:` commits generally touch these too.
  - Root `lanes.html` is the **web/browser build** — it deliberately does NOT carry `RELEASE_HIDE_MP` or the PRO/paywall gating (multiplayer and all features stay open on the web). It gets its own `Lanes:`-prefixed commits and is served via `netlify.toml`'s `/lanes` redirect and via GitHub Pages on the separate `cascadelanes` remote (`git remote -v`: `origin` = this repo, `cascadelanes` = https://github.com/IanKainoa42/cascadelanes.git). `WEB_PLAY_URL` in `app/www/index.html` points at `iankainoa42.github.io/cascadeian/lanes/`.
  - When changing a feature flag or gameplay constant, decide deliberately whether it belongs in the App Store build only, the web build only, or both — check `progress.md` for the most recent precedent (e.g. `RELEASE_HIDE_MP` and PRO gating were explicitly NOT propagated to `lanes.html`).
- `app/ios/` and `app/node_modules/` are generated/ignored — regenerate, never edit as source.
- `store/` — App Store Connect listing materials: `listing.md` (copy/keywords/review notes), `privacy.html`, `support.html`, `screenshots/{iphone-6.9,ipad-13}/`.
- `progress.md` — running dev log; append focused notes only for meaningful behavior changes. Check the tail of this file for the most recent decisions before making product/monetization/flag changes — it's more current than this file for fast-moving decisions.
- `AGENTS.md` — Codex-facing equivalent of this file; keep the two in sync if you change conventions or commands here.

## Commands

Run from repo root unless noted. There is **no build, lint, or automated test** — verification is manual browser + simulator smoke testing.

```
python3 -m http.server 8080          # then open http://localhost:8080/app/www/index.html
cd app && npm install                # install Capacitor deps
cd app && npm run ios:sync           # sync app/www + config into generated iOS project
cd app && npm run ios:open           # open iOS project in Xcode
cd app && npm run ios:assets         # regenerate iOS icons/splash from app/assets
```

Smoke test after any change: load the local URL, start a match, move units, fire, enter regroup. If networking changed, test host + a second joiner tab. For Capacitor-facing changes, `ios:sync` then launch in Xcode.

## Architecture (app/www/index.html)

**Everything is global module scope inside one `<script>`.** Read top-to-bottom: constants/tables → hex math → sim → input → rendering → multiplayer.

- **Balance & config tables live at the top (~lines 420-500)** and are the intended edit surface for tuning. Keep gameplay tables next to the logic that reads them:
  - `FORMATS` (team layouts incl. `zomboids`), `WEAP` (range/cone/accuracy/reload per weapon: sniper/rifle/shotgun/shield/burst/mortar/zomboid), `HIT_TABLE` (per-distance hit % per weapon), `UNIT_HP`, `WATCH_SECTORS`, `SQUAD_PRESETS`, `weaponDamage()`. Combat feel is decided here, not in the loop.
  - `RELEASE_HIDE_MP` and `WEB_PLAY_URL` — the App Store build hides every multiplayer entry point (see Files section above); `DEV_IAP_STUB`, `PRO`, `PRO_GATES` — monetization: free vs. Pro-gated formats/squads/objectives/modes/boards, gated through `isPro()`/`proLocked()`. **`DEV_IAP_STUB` must be `false` before any App Store submission** or Pro is free.
  - `EXP_DEFAULTS`/`EXP_BAKED`/`EXP` — the experiments panel. Flags listed in `EXP_BAKED` are graduated (forced on regardless of saved state); triangle-being silhouettes, class shapes, wedge cover, shield wall, and shard fire are now core gameplay, not experimental — see `EXP_META` for what's still toggleable (`freeAim`, `shapeSheet`, `shardSheet`, `plasmaArt`, `shardArmor`).
- **Hex grid:** axial coords. `genCoords`/`buildAdj` build `coordsG`, `adj`, `centers[]` (pixel centers), `cells[]` (per-hex state incl. `wall`). `DIRS` is the 6-neighbor table. Distance/angle helpers (`hexDistance`, `dirBetween`, `coverageInfo`, `visibleFraction`) drive all LOS/cone math.
- **Being/shard combat:** each unit is rendered and hit-tested as a set of 24 shard pieces of its own hex (`BEING_SHAPE`, `beingShape()`, `drawTriBeing()`). Inner shards = body/core, outer shards = armor plates; a hit shatters plates before it can wound the core (core-kill model). `bodyMaskMap()`/`bodyFire()` read per-class silhouette + muzzle-port overrides, with device-saved edits (`BODYPAT`) taking priority over shipped art (`BODY_ART`) over the procedural default.
- **Game state:** `units[]`, `S` (match/session), and `rt` (real-time runtime: `phase`, `phaseMs`, `running`, `wave`, `ready`). `settings` holds the chosen format/squad/objective/tempo/mode/board.
- **Objectives** (`settings.objective`): `tdm` (default), `ctf` (`flag` state, `checkFlag()`), `raid` (`raidOn()`), `zomboids` (`zomboidsOn()`, endless waves vs. a horde team, arena never shrinks).
- **Phases** (`rt.phase`): `setup` → `combat` (sim runs) → `regroup` (ring cascades, plan next wave) → back to `combat`; plus `turns` for turn-based mode (separate `tb` state object, `tbOn()`). `updateSim(dt)` is the driver, called each animation frame; `draw()` renders.
- **Turn-based mode** is a distinct code path keyed off `rt.phase==='turns'` with its own `tb*` functions (`tbStart`, `tbBudget`/`tbBudgetLeft` — a shared team action-pool per turn, not a per-unit activation cap, `tbOrderMove`, `tbOrderShoot`). Real-time and turn-based share tables and geometry but diverge in flow — check `tbOn()` when editing combat.
- **`renderGameToText()`** serializes full match state (units, phase, tb, flag, scoreboard, active shots) to JSON — a text-mode view of the board, useful for understanding what state exists without reading rendering code.

## Multiplayer — the one hard invariant

PeerJS, **host-authoritative real-time sync**. **Both `new Peer(...)` calls must pass `PEER_OPTS` (`{host:'0.peerjs.com',port:443,secure:true,path:'/'}`)** — inside the native Capacitor build the page scheme isn't `https:`, so PeerJS falls back to `ws://`, which iOS/macOS App Transport Security blocks and hosting fails with "couldn't reach the room server." Forcing secure WSS fixes it. **Only the host ever runs `updateSim()`** (`if(mp.active&&!mp.isHost)return;` guards it) — one writer of shared state, so no reentrancy guard. Non-host peers never mutate `units[]` directly: they call `mpSendInput(...)` and the host applies it; they only render what the host broadcasts. Every order function (`orderMove`, `orderFocus`, `orderPush`, `tbOrderMove`, etc.) branches on `mp.active&&!mp.isHost` to send-vs-apply. **Preserve this split** — any new command that mutates game state must route peer input through the host, never apply locally on a joiner.

Note: the App Store build (`RELEASE_HIDE_MP=true`) hides every multiplayer entry point but keeps the whole MP stack in code — this invariant still applies there and fully applies on the web build (`lanes.html`), which ships with multiplayer live.

## Conventions

- Plain HTML/CSS/JS, `const`/`let`, camelCase functions/state, UPPERCASE shared constants (`HIT_TABLE`, `WEAP`, `DIRS`). 2-space indent for new multi-line blocks. No formatter — keep diffs small and readable.
- Commits: `<Area>: <specific change>` imperative, e.g. `App: fix TB shoot-after-move`. `App:` for `app/www` (+ synced `index.html`/`cascade-lanes.html`) work, `Lanes:` for the standalone `lanes.html` web snapshot.
- Inline `//` and `/* */` comments in this file carry real balance/design rationale (often attributed "Ian: ...") — read them before changing a number or flag; they usually explain *why* a value is what it is, not just what it does.
