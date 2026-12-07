# Live Mic

Instant live microphone-to-speaker app with an Android (Material 3) look. Installable as a PWA. No server, no dependencies.

## Features
- **Live**: big mic button, reactive visualizer, latency + noise gate status, volume, L/R balance, mute
- **Equalizer**: 7 bands (60 Hz–15 kHz, ±12 dB), preamp, presets
- **Effects**: echo with delay, repeats, mix and tone
- **Settings**: mic and speaker selection, noise suppression, echo cancellation, auto gain, noise gate (threshold + hold), low/high-cut filters, limiter, keep screen on, theme (auto/dark/light) and accent colour
- **Connect**: wireless link between two phones (WebRTC, no server), Bluetooth device finder and headset buttons, NFC tags that run commands
- **Pro**: recorder, reverb, robot voice, output delay, push-to-talk, sleep timer, 3 scenes, install button
- Handles permission denied, no mic, mic busy, unplugged mic, device changes and tab switching

## Deploy on GitHub Pages
Upload all files (`index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `README.md`), then Settings → Pages → `main` / root. Open the page in Chrome on Android and choose "Add to Home screen" / "Install app".

Mic access requires HTTPS. Use headphones to avoid feedback.
