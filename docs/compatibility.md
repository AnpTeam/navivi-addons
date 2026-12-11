# Publishing without breaking installed apps

Users do not all run the newest Navivi, and `index.json` cannot say which app version an add-on needs.
So before publishing a new version of a code add-on:

1. **Do not use an app function it did not use before.** Older apps would offer the update and then fail to load it.
2. **Run the app's checks** from `navivi/src-tauri/src-python`: `python -m pytest tests/addons` and
   `python main.py addon_check ../../addons/<id>`.
3. **Try it in the oldest app version you still support.**

Published `irodori`, `qwen3`, `ltx` and `wan` files import internal app code. The app must keep those names;
a test for that is planned in `navivi/docs/superpowers/plans/2026-12-11-addon-safety-fixes.md`.
Nothing needs to be republished for that plan.
