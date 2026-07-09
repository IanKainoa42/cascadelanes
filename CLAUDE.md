# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

**Hex Squad Lanes** — a real-time (and turn-based) hex-grid squad tactical combat game. Vanilla HTML/CSS/JS on a `<canvas>`, no framework, no bundler, no build step. Packaged as a universal iPhone/iPad app via Capacitor. Core mechanics: free unit facing, weapon-cone line-of-sight, fog of war, automated reaction fire, wave/regroup cascades, and PeerJS multiplayer.

## Files and which one is source

- **`app/www/index.html` is THE source of truth.** It is the single, self-contained ~1300-line game (all HTML, CSS, and JS inline) shipped by Capacitor. Nearly all active development happens here — recent commits are prefixed `App:`.
- `app/www/peerjs.min.js` — vendored multiplayer dependency.
- Root `index.html` and `cascade-lanes.html` are **standalone deploy snapshots**, not live source. `index.html` is the original "Cascade Squad" branch; `cascade-lanes.html` is an older Lanes snapshot. Only touch them to deliberately re-sync a deployed build — don't develop against them.
- `app/ios/` and `app/node_modules/` are generated/ignored — regenerate, never edit as source.
- `progress.md` — running dev log; append focused notes only for meaningful behavior changes.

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

- **Balance & config tables live at the top (~lines 358-430)** and are the intended edit surface for tuning. Keep gameplay tables next to the logic that reads them:
  - `WEAP` (range/cone/accuracy/reload per weapon), `HIT_TABLE` (per-distance hit % per weapon), `UNIT_HP`, `WATCH_SECTORS`, `SQUAD_PRESETS`, `FORMATS`, `weaponDamage()`. Combat feel is decided here, not in the loop.
- **Hex grid:** axial coords. `genCoords`/`buildAdj` build `coordsG`, `adj`, `centers[]` (pixel centers), `cells[]` (per-hex state incl. `wall`). `DIRS` is the 6-neighbor table. Distance/angle helpers (`hexDistance`, `dirBetween`, `coverageInfo`, `visibleFraction`) drive all LOS/cone math.
- **Game state:** `units[]`, `S` (match/session), and `rt` (real-time runtime: `phase`, `phaseMs`, `running`, `wave`, `ready`). `settings` holds the chosen format/squad/objective/tempo/mode.
- **Phases** (`rt.phase`): `setup` → `combat` (sim runs) → `regroup` (ring cascades, plan next wave) → back to `combat`; plus `turns` for turn-based mode (separate `tb` state object, `tbOn()`). `updateSim(dt)` is the driver, called each animation frame; `draw()` renders.
- **Turn-based mode** is a distinct code path keyed off `rt.phase==='turns'` with its own `tb*` functions (`tbStart`, `tbStartTurn`, `tbOrderMove`, `tbOrderShoot`, `tbArmSight`). Real-time and turn-based share tables and geometry but diverge in flow — check `tbOn()` when editing combat.

## Multiplayer — the one hard invariant

PeerJS, **host-authoritative real-time sync**. **Both `new Peer(...)` calls must pass `PEER_OPTS` (`{host:'0.peerjs.com',port:443,secure:true,path:'/'}`)** — inside the native Capacitor build the page scheme isn't `https:`, so PeerJS falls back to `ws://`, which iOS/macOS App Transport Security blocks and hosting fails with "couldn't reach the room server." Forcing secure WSS fixes it. **Only the host ever runs `updateSim()`** (`if(mp.active&&!mp.isHost)return;` guards it) — one writer of shared state, so no reentrancy guard. Non-host peers never mutate `units[]` directly: they call `mpSendInput(...)` and the host applies it; they only render what the host broadcasts. Every order function (`orderMove`, `orderFocus`, `orderPush`, `tbOrderMove`, etc.) branches on `mp.active&&!mp.isHost` to send-vs-apply. **Preserve this split** — any new command that mutates game state must route peer input through the host, never apply locally on a joiner.

## Conventions

- Plain HTML/CSS/JS, `const`/`let`, camelCase functions/state, UPPERCASE shared constants (`HIT_TABLE`, `WEAP`, `DIRS`). 2-space indent for new multi-line blocks. No formatter — keep diffs small and readable.
- Commits: `<Area>: <specific change>` imperative, e.g. `App: fix TB shoot-after-move`. `App:` for `app/www` work, `Lanes:` historically for the standalone snapshot.
- Inline `//` comments in this file carry real balance rationale — read them before changing a number.
