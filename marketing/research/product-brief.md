# Hex Squad Tactics — Product Brief

*Marketing research input. Verified against the live source of truth (`app/www/index.html`), `CLAUDE.md`, and the tail of `progress.md` (through 2026-07-22). Where a claim could not be confirmed on-device, it is labeled unverified — do not upgrade those to marketing promises.*

---

## 1. What the app does

Hex Squad Tactics is a squad-tactics game played on a hex grid, where **where each trooper is looking matters as much as where it stands.** You command a small fireteam; every trooper sees down a weapon-shaped vision cone, fog of war hides whatever nobody is watching, and slow-traveling bolts make moving a genuine dodge — so fights are won by angle, cover, and flanking rather than by trading raw firepower. It plays in relaxed continuous **real-time** or, if you'd rather think, in a **turn-based** mode where every 15 seconds the whole board simulates at once. Units aren't hit-point bars: each is a triangular silhouette built from shard pieces — outer shards are armor plates that must be shattered before the inner core can be wounded — and a free-spinning armor ring tries to swing an intact plate toward whoever shot last. It ships as a universal iPhone/iPad app with host-authoritative peer-to-peer online multiplayer, plus solo objective modes and a horde survival mode.

---

## 2. Target user

**Primary:** mobile tactics/strategy players who want **short, thinky, low-stress sessions** — the *Into the Breach* / *XCOM* / *Frozen Synapse* / *Tiny Metal* crowd who like positional, readable combat over twitch execution or deep RPG systems. The design north star (per project memory) is explicit: *"a chill real-time maneuver game, NOT an RPG"* — slow bullets, fast troopers, decisions about positioning.

**Secondary:**
- **Hex-wargame / grid-tactics enthusiasts** who appreciate facing, line-of-sight cones, and cover as first-class mechanics.
- **Players who like both real-time and turn-based** and are tired of picking one — this is one game that is both.
- **Couch/online co-op-curious friends** who want a quick 1v1 or small-team skirmish with no accounts and no grind.

**Explicitly NOT the target:** hardcore MOBA/competitive-shooter players wanting reflex duels, or deep-4X/grand-strategy players wanting economy and tech trees. The game is deliberately narrow and calm — messaging that promises "hardcore" or "esports" fights the product.

---

## 3. Feature inventory (grouped by job-to-be-done)

### Play solo, right now
- Single-player vs. AI with selectable difficulty (difficulty tunes AI behavior levers, **never** the hit roll — a fair fight).
- No accounts, no login, no ads, no timers — launch and tap Play.
- A live pre-game lobby/sandbox: your squad notices, tracks, and auto-fires at practice dummies so you can feel aim and tempo before committing.
- Persistent win/loss service record (`hsl_record_v1`).

### Play with friends (online)
- Host-authoritative **peer-to-peer multiplayer** (PeerJS) — host a room, get a 4-letter code, friends take open teams; the rest stay AI.
- Self-healing connection: a dropped phone/app-switch auto-rejoins the same room; the seat is held and plays as AI until they return.
- **Turn-based works online too** — each player takes their turn from their own device with their own fog.
- **Preset-only quick chat** (a fixed whitelist of tap buttons — no free text, by design, for App Review UGC safety).

### Different ways to win (objective modes)
- **Wreck / TDM** — team deathmatch (default; free tier).
- **CTF** — capture the flag, scored at the enemy base.
- **Raid** — grab and bank the enemy token; a tunable death penalty raises the stakes.
- **Zomboids** — endless horde survival; two allied squads vs. an ever-growing horde on an arena that never shrinks (excluded from W/L record).
- **Red Rover** — round-based offense-vs-defense; runners must breach a defended *side* of the hexagon while defenders hold the line, with offense rotating each round.

### Customize your squad
- Preset loadouts sized 2–6 (Duo, Trio, Quad, Fireteam, Breach) and a fully **custom 6-trooper squad** builder.
- Distinct classes, each with its own range/cone/reload/role: **Sniper** (long-range body hunter), **Rifle** (fastest-reloading generalist), **SMG** (rapid-fire close spray), **Shield** (reliable up-close bulwark), **Burst** (4-round turret).
- Team formats from 2-team up to 6-player free-for-all.

### Tune the feel (power-user surface)
- Live "Feel Dials" and Experiments panels: bullet arc, camera zoom, armor-ring behavior, audio mix, vision grace, and more — saved per device. (Internal tuning surface; not a headline marketing feature, but demonstrates depth.)

---

## 4. The 3 most differentiated capabilities

*(Vs. a generic mobile tactics game. Exactly three — the load-bearing ones.)*

1. **Core-kill shard / armor combat model.** Units are not HP bars — each is a 24-shard triangular silhouette. Outer shards are armor plates; inner shards are the body/core. A shot shatters exactly the plates its pattern overlaps (laser-tag style), and the core can only be wounded once a plate is gone. **The vivid expression of this** is the *live armor ring*: a free-spinning 12-plate bearing that idles calmly, then snaps an intact plate toward whoever fired — capped turn rate, staggered by each impact, and it can only face one way, so a second shooter on another arc is the counter. This is the game's single most ownable mechanic and its best-looking one.

2. **Weapon-cone facing + fog — line of sight you *aim*, not a stat.** Each trooper sees and shoots down a physical vision cone tied to its free (analog) facing; fog of war hides anything nobody is watching. "In contact" and flanking are geometric facts of where a unit is pointed, not dice modifiers. Positioning literally changes what you can see and where an enemy's armor isn't — the flank *is* the kill.

3. **One game that is real-time *or* turn-based.** The same tables, geometry, and combat model drive two full flow modes: relaxed continuous real-time, or a WEGO-style turn-based mode where all commanders plan at once and the board simulates every 15 seconds (with a cinematic fade-in/out replay). Most tactics games pick one lane; this ships both and lets the player choose per match — and turn-based even works in online multiplayer.

*Supporting texture (not headline): slow-traveling bolts that make movement a real dodge, automated reaction fire so you play the general, and wave/regroup cascades where the arena tightens.*

---

## 5. Screenshot-worthy moments

Ordered by how well they demo the product. All tie to real, shipping modes/FX.

1. **Armor plates shattering / the live armor ring mid-fight** — the spinning 12-plate bearing with a plate snapped toward an incoming bolt, one plate blown open exposing the core. This is the signature visual; make it hero art.
2. **Weapon-cone + fog board** — a trooper's vision cone lit across the hexes, an enemy just clipping the cone's edge, the rest of the board fogged. Sells the core loop in one glance.
3. **Red Rover round** — runners breaching a defended board-edge side while clustered defenders hold; strong, legible "offense vs. defense" composition. *(Caveat: newest mode — see §6.)*
4. **CTF carrier under fire** — a flag carrier force-marching toward the enemy base while bolts converge; clear objective drama.
5. **Zomboids horde wave** — two allied squads back-to-back against an encircling horde; conveys "survival mode" instantly.
6. **The bolt light show** — per-team situational bolt colors, arc-reactor cooldown glow (gold = move charging, magenta = warp, orange = reload), and wall-impact light flashes on a darkened board. Best captured mid-firefight; showcases the "quiet but alive" visual language.
7. **Turn-based planning / resolve** — the WEGO plan screen or the cinematic faded resolve replay, to signal "also a thinky turn-based game."

*Note on capture: the newest FX (reveal fade, vision grace, Red Rover edge zones) are verified in Chrome/Playwright only, not on device — screenshots relying on #3 and #6 should be captured and eyeballed on real hardware first.*

---

## 6. Do-not-promise list (unfinished / parked / unverified)

Marketing must not imply any of these are polished, shipping, or stable:

- **"Mortar" and "shotgun" no longer exist.** Mortar was **deleted entirely** (build 98, 2026-07-20 — the whole arc/splash subsystem is gone). The old "shotgun" class is now the **SMG** (rapid-fire). The current listing draft's class line ("sniper, rifle, shotgun, shield, and burst") is stale — copy must say **Sniper, Rifle, SMG, Shield, Burst** and never mention mortar or shotgun.
- **"Cascade" is parked, not a mode.** Despite the `cascade-lanes.html` filename and app branding history, the original Cascade paint/chain-detonation mode is shelved for a possible future toggle. Do not advertise a "Cascade mode."
- **Newest gameplay is device-unverified.** Red Rover edge-side defense zones, the 5-second vision grace period, and the reveal fade-in are Chrome/Playwright-verified only; the 2026-07-22 dev log explicitly says *"not verified on device/TestFlight."* Treat them as real but unproven on hardware.
- **Multiplayer beyond 1v1 real-time is unproven on devices.** Online turn-based / simultaneous MP is flagged in code as *"needs a 2-device smoke test."* There is also a **known internal issue**: a non-host guest's READY button in the live setup lobby (memory note, 2026-07-21; no fix entry found in `progress.md`, and the silent `if(!setupTeamValid(team))return` guard is still on the joiner path). Status is *unverified on device* — not confirmed fixed, not confirmed shipping-broken. Don't promise flawless drop-in guest multiplayer.
- **Multiplayer needs a real browser on Mac.** Apple omits WebRTC from the Mac app web view, so inside a Mac (Catalyst) build, MP redirects the user to Safari/Chrome. On iPhone/iPad native it connects normally. Don't imply seamless MP on every platform.
- **The public web build (`lanes.html`) is a deliberately stale snapshot** (~3,110 lines vs. the ~3,452-line shipping trio) — missing whole gameplay batches, and it carries **no paywall** (all features open). It is not the paid App Store product; don't point ASO/paid-app copy at it as a representative demo.
- **General rule:** "build succeeded / verified in Chrome" ≠ "works on device." Anything not confirmed on TestFlight/hardware should not become a promise.

---

## 7. ⚠️ CALLOUT: The pricing / IAP discrepancy (must fix before any ASO copy)

**The current `store/listing.md` draft is out of date with what the code actually ships. Three of its claims are now false. Marketing/ASO copy must NOT repeat them.**

The listing draft (targeting an old build 62) states:
1. *"No in-app purchases"* — **FALSE.**
2. Pricing: *"Free"* — **FALSE** (it's free-with-paid-unlock, i.e. freemium).
3. *"Online multiplayer is not enabled in this version; it is planned for a future update"* — **FALSE.**

**What the live code (`app/www/index.html` ~lines 757–765) actually does:**
- `DEV_IAP_STUB = false` → **real purchases go live** through a wired **RevenueCat** integration.
- There is a **one-time $3.99 "Pro" unlock** (non-consumable IAP; product `hexsquad_pro_unlock`, entitlement `pro`).
- `RELEASE_HIDE_MP = false` → **multiplayer ships in v1** (with preset-only chat for App Review safety).

**The free vs. Pro split (from `PRO_GATES`, line 763 — quoted exactly):**

| | **Free** | **Pro ($3.99 one-time)** |
|---|---|---|
| **Teams** | 2-team only | 3 / 4 / 5 / 6-player free-for-all |
| **Squads** | Preset loadouts | Custom squads + tuning |
| **Objectives** | Wreck / TDM | CTF, Raid, Zomboids, Red Rover |
| **Turn-based** | ✅ Free | (free) |
| **Multiplayer** | ✅ Free — but content capped at **1v1 Wreck** | All modes/formats online |

So multiplayer and turn-based are **free**; what Pro buys is the *content* (bigger formats, custom squads, the four objective modes) — including the ability to play that content online. The paywall copy itself already reflects this correctly; the App Store *listing draft* does not.

**What the listing still gets right (so the fix is surgical, not a rewrite):** "no ads" and "no data collection / Data Not Collected" both still appear accurate in code (no analytics, no tracking; settings stay in local `localStorage`). Only the three items above broke.

**Action for marketing:** any ASO/store copy, screenshots, or promo text must present this as **freemium with a $3.99 unlock and live multiplayer** — never "free, no IAP" and never "multiplayer coming later." The App Review notes in particular must be corrected (an IAP present but declared absent is a review-rejection and compliance risk).

*Framing note: figures above are "current code vs. the listing draft." Build numbers have drifted (listing → 62, code → ~99, TestFlight → ~72 per memory); the exact state on TestFlight/App Store at any moment should be confirmed with `fastlane ios asc_build_status` before publishing, not asserted from the repo.*
