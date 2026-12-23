# Cynthia Twitch

Twitch chat, broadcast controls, metadata, and clips for Cynthia.
Requires CyCapture and Cynthia OBS; CyCV optionally supplies game/hunt metadata.

## Getting started

Use Cynthia 2.3+ and Python 3.11. Merge into `plugins.toml` and restart through
the non-root environment:

```toml
plugins = ["serenagrace/cynthia-twitch"]
```

Cynthia resolves dependencies; configure capture and OBS separately.
Keep Twitch credentials and token files in Cynthia's private working directory.
Use owner `/twitch auth` for broadcaster authorization and `/twitch botauth`
for a separate chat account.

## FAQ

**Must chat forwarding follow stream state?** No. `/twitch notifychat` controls
it independently, including offline chat.

**Do overlays require CyStream?** No. Templates are bundled; CyAPI enables
the API/pane, controlled by `twitch.api_enabled` and `twitch.overlay_enabled`.
Controller visualization belongs to CyNX.

**What happens at shutdown?** The plugin sends configured announcements; after
a successful goodbye it waits five seconds before stopping the stream.

[Twitch setup](https://serenegrace.io/docs/cynthia/plugins/cynthia-twitch/).
Licensed under [GPL-3.0-or-later](LICENSE).
