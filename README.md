# ✦ WishVerse

**A wish worth opening.**  
A private, interactive birthday atelier — PROJECT 30 / Day 02 · v1.0.0

WishVerse turns a birthday greeting into a small interactive story. Create it in a visual studio, preview every scene, and send a personalized experience without accounts, paid APIs or a backend.

![WishVerse studio](docs/studio.png)

## Features

- Six art directions: **Emerald Deco**, **Love Letter**, **Star Map**, **Peach Party**, **Arcade**, and **Paper Memories**. Each has different typography, visual motifs, copy, colors and details.
- Seven configurable scenes: animated gift unwrapping, interactive cake and candles, photo memories, sealed letter, hidden message, countdown, and finale with confetti/fireworks/balloons. Scenes can be reordered and disabled. Empty secret and countdown scenes are skipped.
- Recipient name, sender, age, relationship, message suggestions, birthday date, four cake styles, and 1–12 candles.
- Upload up to eight photographs and caption each one. Photos are resized to a maximum 1200 px and encoded as JPEG locally. Up to 8 MB custom audio, or an original browser-synthesized chime loop.
- Interactive preview with scene jump, desktop/phone sizing and full-page preview. Optional microphone-based candle detection, with tap-to-extinguish fallback.
- Text/settings share link, QR PNG export, clipboard copy and native sharing where supported.
- Self-contained HTML export with photos and audio embedded, editable JSON import/export, automatic IndexedDB draft saving where supported.
- Reduced-motion support, responsive layout, labelled controls, no mandatory permissions, no external network dependencies.

## Run locally

1. Extract the ZIP.
2. Open `index.html` in a modern browser. No installation or build is required.
3. For a proper HTTP origin during development, optionally run `python -m http.server 8000` from the project folder, then open `http://localhost:8000`.

Local files can create portable HTML surprises, but a public share link requires a deployed copy of WishVerse. The recipient must open downloaded HTML in a browser, not a messaging app's document preview.

## Deploy to GitHub Pages (free public repository)

1. Create a public GitHub repository named `wishverse`.
2. Upload the contents of this folder (including `index.html` at the repository root). Commit to `main`.
3. Open **Settings → Pages**. Choose **Deploy from a branch**, `main`, and `/(root)`; save.
4. Once GitHub publishes the site, open the published URL. The share dialog automatically uses the current HTTP(S) address. Enter that address manually if creating from a local file.
5. Create a test wish, open the generated link in another browser, and verify the recipient view before sharing publicly.

The repository has no build step, environment variables, API keys, server database or runtime CDN requests. GitHub's own hosting limits still apply.

## How it works

| Component | Mechanism |
| --- | --- |
| Studio | Vanilla JavaScript state, validation, debounced preview, responsive CSS |
| Scene renderer | `mountExperience()` renders DOM scenes, CSS/SVG illustrations, Canvas particles and handles scene cleanup |
| Theme system | Per-theme CSS properties, patterns, typography, motif and greeting copy |
| Images | Browser Image decoding, Canvas resize and JPEG data URLs |
| Music | Web Audio oscillator melody or local uploaded audio; explicit user activation |
| Candles | Click/touch/keyboard or optional microphone RMS loudness threshold, with calibration and track cleanup |
| Sharing | Validated JSON → UTF-8 → optional native gzip → base64url URL fragment |
| QR | Vendored local QRCode for JavaScript implementation renders a matrix to Canvas |
| HTML export | Renderer, CSS and encoded data bundled in a self-contained document |
| Draft | IndexedDB, versioned editable JSON backup; no cloud sync |

The complete app is intentionally contained in `index.html`; inspect the named `studio-css`, `experience-css` and `experience-code` sections and the final creator script. The QR encoder is vendored in the same file. No build pipeline is needed.

## Privacy & limitations

- Share links encode **text and settings only**. Images and uploaded music are excluded; use HTML export for embedded media. Links are not encrypted and can be opened by anyone who has them. Avoid sensitive content.
- HTML and JSON files contain personal information and uploaded media; share carefully. No server upload takes place.
- Compressed links use modern `CompressionStream`/`DecompressionStream`; the encoder has a plain JSON fallback. Very long links may be truncated by other apps. QR generation is limited to practical payload sizes.
- Draft saving depends on browser storage availability. Clearing storage or switching browser/device loses the local draft. Export JSON as a backup.
- Microphone detection is an approximate loudness-based interaction, not actual breath recognition. Permission, supported browser and secure context are required; real-world background noise may trigger it. Tap fallback always remains available.
- The countdown uses the recipient's local midnight and is decorative, not a secure time lock.
- Illustrations use SVG/CSS (not photorealistic 3D), with procedural effects and chimes. The studio is not a video/GIF editor. No automatic music playback.
- Optional device permissions and browser-specific features may behave differently. See [audit](docs/AUDIT.md) for what was verified.

## Credits & licensing

Original interface, scene illustrations, animation and synthesized soundtrack are authored in code. The QR encoder is vendored under its upstream MIT terms; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). No blanket project license has been assigned; choose one for your repository if you want to grant reuse rights. There is no license notice in the recipient experience.

## Changelog

### 1.0.0
- Initial studio, six art directions, seven scenes, local media, share/QR and portable exports.
