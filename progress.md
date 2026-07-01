Original prompt: Build cascade-lanes.html as a facing / line-of-sight reaction-fire combat mode.

Progress:
- Started lanes variant as a standalone HTML file so the existing Squad puck game remains intact.
- Added `cascade-lanes.html` with facing, LOS lane rendering, movement/pivot input, live reaction fire, CTF/wipe wins, AI seats, and optional shockwave explosions.
- Fixed first browser-test bug: movement called `render()` from the old game name; lanes uses `draw()`.
- Fixed remaining old-name calls in reaction-fire and capture rendering.
- Added selection recovery after a moving unit is captured by reaction fire.
- Tightened the lanes UI styling after visual review: flatter page background, 8px panel/tool radii, and zero letter spacing.
- Verified with the develop-web-game Playwright client, full-page desktop/mobile screenshots, syntax parsing, pivot/move/reaction/AI/explosions smoke tests, and console-error checks.
- Updated lanes iteration: seven-trooper squads in a 2-3-2 formation, free facing/pivoting, short weak shield lanes, and stronger centerline lane visualization.
- Verified the iteration with syntax parsing, browser state checks, the web-game Playwright client, mobile/desktop screenshots, drag-to-face input, movement AP cost, and AI handoff.
- Refined Lanes into a same-game branch: shared Cascade Squad shell, branch selector on both pages, matching setup/rule-summary layout, advanced drawer hierarchy, and bidirectional Squad/Lanes navigation.
- Verified branch navigation, desktop/mobile screenshots, web-game client state, syntax parsing, and post-layout drag-to-face plus movement smoke.
- Reframed Lanes as a real-time command-sim branch: Run/Pause tempo, route orders, focus-hex sightlines, fog-of-war visibility, automated self-defense fire, AI movement planning, and fight/flight evasion.
- Cleaned out the copied turn/AP movement and reaction-fire hooks so the command loop is the single active combat model.
- Verified the command-sim pass with syntax parsing, direct Playwright state tests, route/focus/run input smoke tests, the develop-web-game Playwright client, desktop/mobile screenshots, and console-error checks.
- Updated command-sim rules to default to team deathmatch, with CTF preserved as an Advanced objective option.
- Replaced six-direction single-lane aiming with 12 aim positions and 60-degree cone coverage; LOS still blocks on walls and bodies.
- Added per-unit movement cooldown after each hex step, visible in status/state plus a cooldown ring on the unit.
- Hid HOME markers during TDM so the board no longer suggests a flag-return objective.
- Verified TDM/cone/cooldown with syntax parsing, direct Playwright state checks, CTF toggle smoke, desktop/mobile screenshots, and the develop-web-game Playwright client after the final visual tweak.
- Slowed the battle pace: default movement is now a two-second march, fire cooldown is longer, queued movement waits before the first step, and AI issues shorter supported moves instead of long rush paths.
- Fixed paused simulation ticking: `advanceTime`/the update loop no longer reduce cooldowns or move units while the sim is paused.
- Added battlefield fullscreen via the Fullscreen field button and `F`, targeting the hex battlefield panel rather than the whole page.
- Added cohesion/cover/exposure tactics: nearby allies, allied overwatch, and adjacent cover reduce capture chance; isolation and open ground increase risk. Human squads also render faint cohesion links.
- Verified with syntax parsing, paused-freeze timing checks, two-second movement pacing checks, fullscreen button/key checks, desktop/mobile screenshots, and the develop-web-game Playwright client.
- Fixed battlefield jitter from status updates: the status area now has a fixed height, and AI route-planning messages no longer replace the player-facing event line.
- Verified the jitter fix with browser layout measurements showing the stage top stayed fixed while the sim ran, plus a develop-web-game Playwright client pass and screenshot review.
- Added a Vision control with Fog as the default and Open vision for local multiplayer, including state/test hooks that report visible hexes versus total hexes.
- Replaced one-hit captures with role-based HP attrition: rifles/shields chip for 1, snipers and close shotguns hit harder, and units are removed at 0 HP. HP bars now render under every visible trooper.
- Clarified focus-lock behavior in help/status/state: player-set focus stays tagged as user focus, and the cone swivels during movement because the unit keeps watching the chosen hex.
- Verified the visibility, HP, and focus-lock pass with syntax parsing, direct Playwright assertions, desktop fog/open screenshots, mobile Open screenshot review, canvas nonblank checks, console-error checks, and the develop-web-game Playwright client.
- Added combat readability pass: a persistent field key explains tracer/red/cyan/dark states, help/status copy clarifies that red means enemy fire and dark means fog, and bullet tracers now show shooter-to-target paths with source and impact flashes for about 2.3 seconds.
- Verified the tracer/color-meaning pass with syntax parsing, forced-shot Playwright assertions, desktop/mobile tracer screenshots, console-error checks, and the standard develop-web-game client after installing its local Playwright dependency/browser.
- Added weapon-specific cone profiles: Sniper 8 range / 34°, Rifle 5 / 58°, Shotgun 4 / 96°, Shield 3 / 104°. Status and `render_game_to_text()` now expose the selected unit's range/cone and all weapon profiles.
- Improved trooper readability with distinct silhouettes plus role marks: SN, RF, SG, SH. Tracers now animate as a moving laser segment with a short wake instead of a full static line.
- Verified the cone/profile/role-mark pass with syntax parsing, direct Playwright assertions, selected-sniper and laser mid-flight desktop/mobile screenshots, no console errors, and the standard develop-web-game client smoke pass.

Notes:
- This folder is now a GitHub-backed repo at `IanKainoa42/cascade-deploy`; keep `main` synced and deploy Netlify project `cascadeian` after production-facing changes.
