VOICE SNOOKER SCORER — prototype package

This package is ready to publish as a static website over HTTPS (for example, GitHub Pages).

Files:
- index.html: app
- manifest.json: home-screen app metadata
- sw.js: basic offline cache (speech recognition still requires browser/service support)

Once published on an HTTPS address, open that address in Chrome on Android, grant microphone permission,
and use Chrome's menu > Add to Home screen (or Install app, if offered).

Prototype limitations: scoring rules and speech recognition are still being tested; it is not a referee-grade scorer.
