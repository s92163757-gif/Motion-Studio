# Motion Studio

A sleek, responsive motion-graphics and voice-preview workspace built with plain HTML, CSS and JavaScript.

## Live site
Enable GitHub Pages in **Settings → Pages → Deploy from a branch → main → /(root)**. The landing page will be available at:
https://s92163757-gif.github.io/Motion-Studio/

The editor lives at `/app/`.

## Features
- Responsive landing page and editor
- Multi-scene timeline with editable text, duration, colour and background
- Six motion presets and landscape, portrait and square preview formats
- Twenty speech-style presets using browser-installed speech voices
- Local JSON project save/import, including uploaded background images
- Browser-based WebM video export where MediaRecorder and canvas capture are supported
- PWA manifest and service worker for an installable/offline shell after HTTPS hosting

## Voice and export notes
The 20 voice styles are rate/pitch presets, not twenty separate AI voice models. Available device voices depend on the operating system and browser. Voice preview is not embedded into exported video. WebM export support varies by browser; Chrome is recommended.

## Install on Android
1. Enable GitHub Pages as described above.
2. Open the site in Chrome on Android.
3. Open Chrome's menu and choose **Install app** or **Add to Home screen** when offered.

This is an installable web app (PWA), not a native APK.

## Technology
Vanilla HTML, CSS and JavaScript. No build step, account, paid API, or external runtime dependency.

## License
MIT. See [LICENSE](LICENSE).
