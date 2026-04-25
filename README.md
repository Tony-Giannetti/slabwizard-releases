# SlabWizard Releases

Public binary releases for [SlabWizard](https://stoneos.com.au) — a CAD/CAM application for stone slab layout, cutting, and post-processing.

This repository hosts only the compiled installers. The source code lives in a private repository and is not distributed here.

## Releases

Each release is tagged with the edition it targets:

- `farnese-v1.0.2` — Farnese Technicut edition, version 1.0.2
- `trial-v1.0.2` — Trial edition (30-day full-features)
- `demo-v1.0.2` — Demo edition (no G-code output)

For critical security/legal updates, the tag prefix is
`<edition>-critical-v…` (e.g. `farnese-critical-v1.0.3`). Customers
running the affected edition cannot dismiss the in-app update dialog
for these releases.

## Customer-facing flow

The SlabWizard application itself checks this repository on every
launch and prompts to update when a new release is available for the
running edition. There is no need for customers to visit this page or
download manually — the app does it for them.

## Support

For licensing, hardware-fingerprint issues, or installer problems,
contact `tony@giannetti.com.au`.
