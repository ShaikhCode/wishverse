# Release audit — v1.0.0

## Verified in the supplied environment

Browser: Chromium, controlled using Playwright. The environment blocked HTTP(S) and `file:` navigation (ERR_BLOCKED_BY_ADMINISTRATOR), so the exact page contents were loaded into an isolated test page using `set_content`. No real hosting was tested.

| Check | Result |
| --- | --- |
| Creator renders and all six themes can be selected | PASS |
| Personalized name, sender, age and candle count | PASS |
| Gift, candle taps, memories, letter, secret, countdown and finale | PASS |
| Image upload, local conversion, caption, image in exported experience | PASS |
| Share payload generation and recipient rendering, Unicode name | PASS (fragment simulated locally) |
| QR generation and downloadable PNG | PASS |
| Independent OpenCV QR decode | PASS (sample 474-character URL decoded) |
| Standalone HTML generated and rendered, with embedded photo | PASS (content loaded into isolated page) |
| Editable project JSON download, reset and re-import | PASS |
| 390 px mobile viewport: no horizontal page overflow | PASS |
| Browser page JavaScript errors across main test flow | None observed |
| JavaScript syntax | PASS in Node and browser |

## Design and code review

- The creator and recipient views have different visual roles. The studio uses a warm editorial paper palette, while theme-specific CSS controls the recipient worlds.
- All user-generated text is inserted with `textContent`; the exported state is encoded rather than interpolated as HTML. Imported media and fields are constrained by format and length.
- Media is processed locally; sharing is explicit. Microphone streams are stopped on scene changes, completion and renderer disposal. Audio begins on a user gesture. Scene intervals, animation callbacks and scheduled work are cleaned up when disposed.
- Visual inspection of desktop and mobile screenshots completed. Motion reduction is supported via CSS and JavaScript.

## Not independently verified

- Actual IndexedDB persistence/reload on a normal hosted origin (isolated test document has storage restrictions).
- Real microphone hardware and breath/noise threshold, physical mobile devices, Safari and Firefox, native share sheets, audio playback on real devices, clipboard across browsers.
- Real published URL resolution, GitHub Pages deployment, external messaging apps' link/HTML handling.
- Formal accessibility, security, performance and cross-browser certification. This is a focused v1.0 release, not an exhaustive production certification.

## Decisions and scope

- Self-contained HTML, CSS and JavaScript instead of a framework or CDN-based 3D engine; all illustrations are procedural. Canvas finale and synthesized soundtrack avoid external assets.
- Six theme designs have distinct motif, type, patterns and palette, but share the same scene engine for reliability.
- Text-only links and full-media HTML export are intentionally separate. No free cloud storage service was assumed.
- The countdown is decorative and optional. Media size limits and QR limits protect performance.

Before publishing, perform the unverified deployment, device and microphone checks described above.
