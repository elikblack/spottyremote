# SpottyRemote

Reusable Spotify control core plus browser and hardware-facing front ends.

The project is intentionally split so Spotify mechanics are not tied to a particular display, knob, browser, or microcontroller. Hardware owns device-specific interaction policy; SpottyServer owns OAuth, Spotify API mechanics, shared player state, retries, history, and generic playback primitives.

## Current structure

```text
core/
  spotify-client.js        browser/shared Spotify API commands
  playback-state.js        normalized playback state + interpolation

web/
  browser-auth.js          browser PKCE authorization + token refresh
  config.js                public browser configuration
  app.js                   reference web remote
  styles.css               reference UI

index.html                  GitHub Pages entry point
```

## Web remote

Canonical deployment:

```text
https://spotty.elistuff.com/
```

The browser version uses Authorization Code with PKCE. No Spotify Client Secret is used or required. The configured Client ID is public by design and lives in `web/config.js`.

The browser front end predates the LAN server and still owns its own browser-side Spotify session. It remains useful as an independent remote and for richer controls.

## SpottyServer

The Python LAN service now lives in [elikblack/spottyserver](https://github.com/elikblack/spottyserver). Its [operations and API guide](https://github.com/elikblack/spottyserver/blob/main/server/README.md) covers setup, authorization, launchd, logs, and hardware endpoints.

The browser remote still signs in to Spotify independently. Hardware such as SpottyDial and SpottySquare uses SpottyServer; moving the source does not change the LAN API or its default port, 8787.

**Existing installations:** If an active SpottyServer service runs from this checkout, do not pull this change into that checkout. Set up the new repository separately, keep local credentials and history out of Git, and switch the running service over when ready.

## Security rules

- The browser uses PKCE over HTTPS. The browser Client ID is public; never commit a Spotify Client Secret or tokens.
- The separate SpottyServer LAN API has no client authentication. Keep port 8787 on a trusted LAN and do not expose it publicly.
