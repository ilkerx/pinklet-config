# Pinklet shared config

`config.json` is the app's remote configuration (symptom/mood/protection
catalogs, chat prompts, economy values). The Pinklet app fetches it once per
24h and falls back to its bundled copy when offline.

Served at: https://ilkerx.github.io/pinklet-config/config.json

## Updating

Bump `version` (integer, must strictly increase) and `updatedAt`, edit the
payload, then commit. The app applies a new config only when `version` is
higher than the one it already has.
