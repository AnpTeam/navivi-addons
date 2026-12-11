---
name: developing-navivi-addons
description: Use when creating, changing, testing, packaging or publishing a Navivi add-on (theme, card style, storyboard, banner component, voice, photo clip effect), editing addon.json or the navivi-addons index.json, or when an add-on does not show up, fails to install or fails addon_check.
---

# Developing Navivi add-ons

An add-on is a folder with `addon.json` at its top. Its package is a zip of that folder named `.nvv.addon`.
Two repos, side by side:

- `navivi` is the app (`../navivi` from the catalog). Add-on source goes in its `addons/<id>/`.
- `navivi-addons` (the catalog) holds only `index.json`. Package files are release assets, never committed.

**The app's code and docs are the truth.** Read the page for your kind before writing; do not work from memory.

## Pick the kind

All paths and commands below start at the `navivi` repo root. `BUILTIN` means `src-tauri/src-python/services/addons/builtin`.

| `kind`        | Adds                                         | Code? | Read                                                | Copy to start                        |
| ------------- | -------------------------------------------- | ----- | --------------------------------------------------- | ------------------------------------ |
| `theme`       | card colors, artwork, optional font & layout | no    | `docs/addons/data.md`                               | `BUILTIN/light/` or `addons/sea/`    |
| `card-style`  | HTML/SVG of a card                           | no    | `docs/addons/data.md`, `docs/themed-card-styles.md` | `BUILTIN/default-cards/`             |
| `storyboard`  | beats of an overview style                   | no    | `docs/addons/data.md`                               | `docs/addons/examples/quiet-course/` |
| `component`   | item in a HUD banner                         | no    | `docs/addons/data.md`                               | `BUILTIN/progress-bar/`              |
| `voice`       | narration voice                              | yes   | `docs/addons/voice.md`                              | `docs/addons/examples/silent-voice/` |
| `clip-effect` | motion for a stop photo                      | yes   | `docs/addons/clip-effect.md`                        | `docs/addons/examples/slow-zoom/`    |

`scene`, `script-writer` and `importer` exist in the app, but third-party ones do not work yet. Do not build them.

## addon.json

```json
{
  "id": "harbor",
  "name": "Harbor",
  "version": "1.0.0",
  "api": 1,
  "kind": "theme"
}
```

| Field             | Rule                                                                                                                                                                                                                    |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`              | `[a-z0-9][a-z0-9-]*`, same as the folder name, unique                                                                                                                                                                   |
| `name`, `version` | non-empty text (`name` is a plain string here)                                                                                                                                                                          |
| `api`             | `1`                                                                                                                                                                                                                     |
| `entry`           | code kinds: required, `"main:ClassName"`. Data kinds: must be absent                                                                                                                                                    |
| `renderVersion`   | whole number from 1, default 1. **Raise it whenever the output changes**, or cached results are reused                                                                                                                  |
| `settings`        | `{"key": {"type": "number\|text\|switch\|choice", "default": ..., "label"?: ...}}`; `default` required; `number` takes optional `min`, `max`, `step` (`default` within `min`/`max`); `choice` needs non-empty `choices` |

## Optional files (any kind / themes)

- **Translations:** `locales/<lang>.json` (alphabetic code, e.g. `locales/ja.json`) with `{"name": "...", "settings": {"key": "label"}}` localizes the add-on name and setting labels in Settings.
- **Theme font:** `"font": "fonts/<name>.ttf"` (`.ttf` or `.otf` inside the theme folder) in `theme.json` loads a bundled card font.
- **Theme starter layout:** `layout.navilayout.json` at the theme folder root is applied the first time the theme is picked on a project that has no custom banners yet (see `addons/kada/` or `addons/mine/`).

## Code add-ons

- `voice`: `Engine(output_dir=Path, settings=dict)` with `async generate_speech(text, output_filename=None) -> str` (WAV path), `stop_server()` (safe to call twice) and a `bypass_cache` attribute.
- `clip-effect`: no-argument class with `render(photo, seconds, out, ctx) -> Path` (MP4). Project settings are not wired yet; defaults are used.
- Import only `services.addon_sdk`, the standard library, and packages the description tells the user to install. No other Navivi modules. The packaged add-ons in `addons/` (`irodori`, `qwen3`, `ltx`, `wan`) still break this rule, so copy the examples, not them.
- Write only to `output_dir`, `out` or `ctx.work_dir`. Raise a plain error; never swallow one.
- `entry` loads **one file**. `main.py` cannot import a helper file next to it, so keep the code there.

## Check, try, pack

```bash
(cd src-tauri/src-python && python main.py addon_check ../../addons/<id>)   # runs your code and tests/
python docs/addons/pack.py addons/<id> "$TMPDIR/<id>.nvv.addon"            # PowerShell: $env:TEMP\<id>.nvv.addon
```

To migrate an older `.nvaddon` file to `.nvv.addon`: `python docs/addons/convert.py <file.nvaddon> [output]`.

To try an add-on in the app, copy the folder to `Documents/Navivi/Addons/<id>/`. A code add-on also needs to be enabled in
Settings > Add-ons. `addon_check` proves it loads, not that it looks or sounds right: try it in a render.

## Publish (Navivi team only)

Publishing offers the file to every user. **Ask the user before uploading or pushing.**

1. Pack, then hash: `certutil -hashfile <path>\<id>.nvv.addon SHA256`.
2. Upload to a release of `AnpTeam/navivi-addons` tagged `<id>-<version>`.
3. Add or update the entry in `index.json`, by pull request:

```json
{
  "id": "harbor",
  "name": { "en": "Harbor", "ja": "港" },
  "description": { "en": "...", "ja": "..." },
  "kind": "theme",
  "version": "1.0.0",
  "api": 1,
  "url": "[https://github.com/AnpTeam/navivi-addons/releases/download/harbor-1.0.0/harbor.nvv.addon](https://github.com/AnpTeam/navivi-addons/releases/download/harbor-1.0.0/harbor.nvv.addon)",
  "sha256": "<64 hex characters>"
}
```

The app **silently hides** an entry that breaks a rule (`services/addons/catalog.py`):

- `name.en`, `version`, integer `api`, 64-character `sha256` are required.
- `url` starts with this repo's `releases/download/` and has no `..`, `\` or `%`.
- A `storyboard` must have id `walk`, `map` or `course`.
- A repeated `id`: only the first counts.
- An `id` of a built-in add-on is hidden if either one runs code (`kokoro`, `still`, ...). A data add-on may replace a built-in data one (`light`, `dark`, `default-cards`).

Never replace a published file; bump `version`. An updated code add-on is switched off until the user enables it again.
Older entries ending in `.nvaddon` still work; new ones use `.nvv.addon`.

## When it does not work

| Symptom                      | Look at                                                                                                                                                     |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Not offered in the app       | folder location, `addon_check`, code add-on not enabled, duplicate `id`                                                                                     |
| Install refused              | archive over 200 MB or 2,000 files, symlinks, unsafe paths (`..`, `:`), Windows reserved names (`con`, `nul`, ...), or case-insensitive filename collisions |
| Old output after a change    | `renderVersion` not raised                                                                                                                                  |
| Missing from the Marketplace | the `index.json` rules above; is it merged to `main`?                                                                                                       |
| "download does not match"    | `sha256` is not the hash of the uploaded file                                                                                                               |
| Storyboard ignored           | missing or unknown key in `storyboard.json`                                                                                                                 |
| Theme ignored                | no `theme.json`                                                                                                                                             |
