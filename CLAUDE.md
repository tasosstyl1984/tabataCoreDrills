# Tabata Core Drills

Public plans site for the Tabata Core Android app, on GitHub Pages:
https://tasosstyl1984.github.io/tabataCoreDrills/ . Plain HTML, CSS and JS. No build step, no framework, no package manager.
Sibling repo: `../TabataCore` (the Flutter app). Full user docs: [README.md](README.md).

## Layout

- `index.html` + `css/site.css`: the whole site shell.
- `js/catalog.js`: public catalog, plan preview, exercise lightbox, theme.
- `js/admin.js`: Admin mode (GitHub PAT sign-in, plan editor, cover and exercise image crop, save to GitHub). About 3.7k lines.
- `js/weekly-plans.js`: weekly plan cards. `js/zoom-pan.js`: wheel zoom and drag pan for previews.
- `tool/*.py`: maintainer scripts for rest timing and catalog version bumps (`audit_plan_rest.py`, `apply_plan_rest.py`, `bump_catalog_presets.py`).
- `tools/`: local Admin mockups and the parity preview. Not part of the site.
- `mockups/`: HTML mockups for TabataCore features. They use the app's real Material 3 colors (seed `#1E88E5`).
- `docs/TEMPLATE_GUIDE.md`: rest tiers and intensity bands for new plans. Read it before you change plan timing.

## Data files (the app reads these)

The app and the site both read them from `raw.githubusercontent.com/.../main/`, so a commit to `main` is live right away.

- `catalog.json`: online-only plans the app can download (`remote_*`). Bump `version` and `updatedAtMs` on every change.
- `presets.json`: plans that ship in the app (`default_*` ↔ `remote_*`). Shown only in Admin. Presets are never deleted.
- `drills/remote_*.json`: one plan per file. The `id` matches the file name and its catalog or presets entry.
- `weekly_plans.json`: Mon–Sun schedules. Each slot is a `remote_*` id or `null` for rest.
- `exercise_catalog.json`: the exercise ids, labels, `equipment` and `movement`. It must match TabataCore's `WorkoutActivities`. `test/exercise_catalog_contract_test.dart` in TabataCore checks this.
- `exercise_guides/{activityId}.webp` + `exercise_guides_manifest.json` + `exercise_guides/manifest.json`: guide pictures.
- `exercise_guides_copy.json`: Setup / Action / Form check text, synced from TabataCore tooling. It is not edited on the site.
- `plan_covers/`: plan hero and Ready pill images.

Keep these valid JSON with the existing formatting. Do not rename or remove ids: installed apps refer to them.

## Sync with TabataCore (run from the TabataCore root)

- Site → app (Admin edited presets): `python tool/import_presets_from_drills.py`
- App → site (Dart seed changed): `python tool/export_presets_catalog.py`
- Do not bump TabataCore's `pubspec.yaml` for a sync unless asked.

## Local preview

`py -m http.server 3456` from the repo root, then open `http://127.0.0.1:3456/index.html`.
Data still loads from GitHub raw, so local changes to the JSON files do not show until they are on `main`.

## Git

- `main` is the live site. **Never delete `main`.**
- Admin saves on the site commit straight to `main` on purpose (messages like `Update plan remote_x`). Leave those alone.
- Claude: no push, force-push or history rewrite on `main` without an explicit request. Use a branch (`release/...`, `sync/...`, `fix/...`), push it, and open a PR with `gh pr create`.
- Commit only when asked. Never commit a GitHub token. The Admin PAT lives only in `sessionStorage`.

## Working rules

- Change code or data only when the user asks for that change. Report findings otherwise.
- The Admin crop dialog is locked: [.claude/rules/admin-crop-display.md](.claude/rules/admin-crop-display.md). Read it before you touch `js/admin.js`, `css/site.css` or the crop markup in `index.html`.
- Shipped presets stay conservative ("train correctly, don't burn out"). Follow the tiers in `docs/TEMPLATE_GUIDE.md`.
- There are no tests and no CI here. After a JSON edit, check that it parses and that every catalog, presets and weekly id points to an existing `drills/` file.
