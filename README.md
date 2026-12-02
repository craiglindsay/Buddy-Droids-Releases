# Buddy Droids releases

Firmware binaries for the MoveBuddy and StorageBuddy droids, published
automatically by the build workflow in the private Buddy-Droids repo.

- `latest/` — the current build: `droid_body.bin`, `droid_head.bin`,
  `droid_eyes.bin` and `manifest.json`.
- `previous/` — the build before it, for rollback.

Droids read `latest/manifest.json` over WiFi and update themselves.
Do not commit here by hand.
