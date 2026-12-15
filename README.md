# Shahnawaz Telegram Bot — consolidated 2-file Python layout

## Files
- `bot.py` — main Telegram bot, database, owner/access controls, and startup.
- `Jarvis.py` — contains the embedded add-on modules from the supplied ZIP.
- `requirements.txt` — Python dependencies.
- `README.md` — this guide.

All add-on Python sources from the archive are embedded in `Jarvis.py`. At startup, `bot.py` calls `Jarvis.install()` so the existing imports (`bot3`, `bot_ai`, `bot4`, `bot_genius`, `bot_islamic`, `command_panel`, and `jarvis_giveaway`) continue to resolve without separate files.

The expanded `bot3 (1).py` is selected as the active `bot3` implementation. The older `bot3.py` is retained inside `Jarvis.py` as `bot3_legacy`; the `bot (6).py` alternative is also retained as `bot6_variant`. Duplicate variants are preserved but are not both registered simultaneously, to avoid duplicate Telegram handlers.

## Render
- Root Directory: leave blank if these files are at repository root.
- Start Command: `python3 bot.py`
- Add the environment variables required by the original bot (`API_ID`, `API_HASH`, `BOT_TOKEN`, `OWNER_ID`; add `SESSION_STRING` and AI provider keys only if the related features are used).
- Do not upload `.env`, Telegram session files, OTPs, or API secrets to GitHub.

## Notes
This consolidation keeps the source code for every Python file in the supplied archive inside the two Python files. The selected active module variants are documented above. A successful syntax/import check does not guarantee live Telegram, API-provider, or Render behavior; those require deployment with valid environment variables.
