# Publishing without breaking installed apps

Users do not all run the newest Navivi, and `index.json` cannot say which app version an add-on needs.
So before publishing a new version under `api: 1`:

1. **Do not rely on anything older `api: 1` builds lack:** no new app function, SDK attribute, `addon.json` field, or `settings` type. Older apps would offer the update and then fail to load it.
2. **Watch `storyboard.json`:** unlike `theme.json`, `layout.navilayout.json`, or `locales/`, storyboard add-ons reject unknown keys on older builds.
3. **Run the app's checks** from `navivi/src-tauri/src-python`: `python -m pytest tests/addons` and
   `python main.py addon_check ../../addons/<id>`.
4. **Try it in the oldest app version you still support.**

Published `irodori`, `qwen3`, `ltx` and `wan` files import internal app code. The app must keep those names;
a test for that is planned in `navivi/docs/superpowers/plans/2026-12-11-addon-safety-fixes.md`.
Nothing needs to be republished for that plan.

## When a new feature needs a newer app (`api: 2`)

Once a newer Navivi raises `SUPPORTED_API` (e.g. `{1, 2}`), put the `api: 2` entry **above** the older `api: 1` entry in `index.json`. Older apps silently skip `api: 2` and stay on `api: 1`, while newer apps pick the first valid entry (`api: 2`).
