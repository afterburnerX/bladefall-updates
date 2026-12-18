# Bladefall updates

Public update feed for **Bladefall**. Android builds of the game read `update.json` from this repo when the hub opens or when you press **CHECK FOR UPDATES**.

- `update.json` — latest version, release notes, APK link and APK SHA-256.
- `Bladefall.apk` — signed Android build (arm64-v8a) for that version.

The game source lives in a private repo. To publish a new version, raise the version, export the APK, then run `python3 tools/write_update_feed.py --notes "<what changed>" --out <this repo>` and push.
