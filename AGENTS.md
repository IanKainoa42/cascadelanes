# Repository Guidelines

## Project Structure & Module Organization

This repository is a static web game packaged for iOS with Capacitor.

- `app/www/index.html` is the primary app source shipped by Capacitor.
- `app/www/peerjs.min.js` is the bundled multiplayer dependency.
- `app/assets/` contains app icons and visual assets.
- `app/package.json` and `app/capacitor.config.json` define Capacitor tooling and iOS app metadata.
- `app/ios/` is generated locally and ignored by git; regenerate it instead of editing it as source.
- Root `index.html` and `cascade-lanes.html` are standalone/deploy snapshots. Keep changes synchronized intentionally if behavior should match the packaged app.
- `progress.md` tracks development notes and should stay concise and factual.

## Build, Test, and Development Commands

Run commands from the repository root unless noted.

- `cd app && npm install` installs Capacitor dependencies.
- `python3 -m http.server 8080` serves the repo for browser testing; open `http://localhost:8080/app/www/index.html`.
- `cd app && npm run ios:sync` syncs `app/www` and config into the generated iOS project.
- `cd app && npm run ios:open` opens the generated iOS project in Xcode.
- `cd app && npm run ios:assets` regenerates iOS icon and splash assets from `app/assets`.

There is no automated build or test script configured yet.

## Coding Style & Naming Conventions

Use plain HTML, CSS, and JavaScript consistent with `app/www/index.html`. Prefer `const`/`let`, camelCase functions and state fields, and uppercase names for shared constants such as `HIT_TABLE`. Keep gameplay tables near related logic so balancing changes are easy to review. Use 2-space indentation for new multi-line HTML, CSS, and JavaScript blocks. No formatter or linter is currently configured, so keep diffs small and readable.

## Testing Guidelines

Manually smoke test gameplay after changes: load the local browser URL, start a match, move units, fire, enter regroup, and verify multiplayer controls if networking code changed. For Capacitor-facing changes, run `npm run ios:sync`, open Xcode, and launch on a simulator or device. Add focused manual notes to `progress.md` only when they explain a meaningful behavior change.

## Commit & Pull Request Guidelines

Recent commits use short, imperative messages with a scoped prefix, for example `Lanes: fix fog overlay tessellation mismatch`. Follow that style when possible: `<Area>: <specific change>`. Pull requests should include a brief behavior summary, manual test notes, linked issue if applicable, and screenshots or screen recordings for visible UI/gameplay changes.
