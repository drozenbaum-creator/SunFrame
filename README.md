# SunFrame — v1 PWA (live A55 viewfinder)

Live camera viewfinder with camera/lens frame lines and the **real** sun position, path, and phase — driven by the phone's compass, tilt (pitch/roll), and GPS. Ported from the verified mockup compute (SunCalc-core solar, frame-crop, DoF) and wired to real sensors with a full gnomonic overlay projection (fixes the mockup's fixed-horizon vertical bug).

This is a **hosted PWA** — it must run over HTTPS on a real host. It will **not** work inside the Claude artifact sandbox (camera, compass, install, and IndexedDB all need a secure browser context).

## Files
- `index.html` — the whole app
- `manifest.webmanifest` — install metadata
- `sw.js` — service worker (offline + install)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`

## Deploy (pick one)
**Netlify Drop (fastest):** go to https://app.netlify.com/drop and drop the whole `sunframe` folder (or `sunframe_deploy.zip`). You get an HTTPS URL instantly. Open it on the A55.

**GitHub Pages:** create a repo, upload all files to the root (or `/docs`), enable Pages on that branch/folder. Open the `https://<user>.github.io/<repo>/` URL on the A55.

## Install on the A55
Open the URL in Chrome or Samsung Internet → menu → **Add to Home screen / Install app**. It then launches fullscreen like a native app and works offline.

## Using it
- **Start viewfinder** — grants camera, motion/orientation, and location in one tap.
- **Frame** — body, framing ratio, focal (slider + presets), and the **Phone FOV calibration** slider.
- **Sun** — sunrise/golden/sunset, a day scrubber (leave on *Live* for now-time), declination (Israel ≈ +5°), **Point at sun & lock heading**, and a manual ±1° nudge.
- **Focus** — subject distance + T-stop → near/far/total DoF + hyperfocal (the manual LiDAR replacement).
- **Scout** — capture a reference still (JPEG + best-effort EXIF + sidecar JSON), toggle overlay/data-strip, and open the on-device gallery to share to crew.
- **Clean-capture** (eye icon, top) — hides all UI so you can OS-screen-record clean camera moves.

## Calibration (do this first, once)
1. On **Sun**, set your declination (Israel +4–5°E).
2. Point the phone's back camera **at the real sun** and tap **Point at sun & lock heading** — this back-solves the heading offset so the overlay sun sits on the real sun. Fine-tune with ±1°.
3. On **Frame**, nudge **Phone FOV calibration** until the frame-line box matches a known reference (or until the sun's on-screen position tracks correctly as you pan). This is load-bearing — frame lines are only trustworthy after this.

## Known v1 limits (feed the next handoff)
- **Capture resolution** is whatever the browser grants; the app shows the real number in the Scout card and on start. Measuring this on *this* A55 is the open question that decides whether the Capacitor upgrade is ever needed.
- **Preview vs still FOV:** the fullscreen preview is cropped (`object-fit: cover`), while `ImageCapture.takePhoto()` may return the full (wider) sensor frame. The overlay is drawn *in capture space* so the saved still is internally consistent, but the still's field of view can be wider than what you framed. Native capture (Capacitor) is the fix if this matters.
- **Compass on Samsung Chrome** can be noisy/slow to settle — hence declination + sun-lock + manual nudge. If it proves unreliable in the field, that's the second Capacitor trigger.
- **EXIF is best-effort** (GPS + timestamp + rig in a compact APP1); the **sidecar JSON is authoritative** for conform/comp in Resolve.
