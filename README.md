# CurveTrace Website

Marketing website for **CurveTrace**, a Windows desktop application for turning
curve images into structured data.

CurveTrace accepts common image files and clipboard captures from charts,
technical figures, scanned documents, and well logs. The workflow covers image
import, region selection, axis calibration, curve tracing, visual quality
control, and export to CSV, LAS, or PNG. Processing and licensing are designed
to work offline.

## Product status

- Available on the Microsoft Store as of 2026-11-28 (KST); first installation on a separate Windows PC confirmed by the developer.
- 64-bit Windows 10 and Windows 11
- Free download with a 7-day LAS/CSV export trial; a valid license is required for LAS/CSV export after the trial. Digitizing, project save/load and PNG export remain available.
- Offline license activation; contact support for an evaluation license.
- [Microsoft Store — CurveTrace](https://apps.microsoft.com/detail/9nqqr9985s32)

## Website

```text
https://dancingbrushlabs.github.io/curvetrace/
```

## Local preview

Serve the repository with any static file server:

```bash
python -m http.server 8082
```

Then open `http://localhost:8082`.
