# SkyMonitor PI2 : Interactive Presentation

Public static showcase for **SkyMonitor** (ESILV A4 PI2, Project P52, Team T3): optical airspace surveillance with low-cost ground fisheye cameras, real-time Edge AI verification, and multi-camera 3D triangulation validated against ADS-B ground truth.

**Live site (GitHub Pages):** https://skymonitor-pi2.github.io/presentation/

## Contents

- `index.html`: interactive monochrome presentation with pipeline walkthrough, model comparison (`v0` to `v5 Edge`), real vs simulated prediction clarity, interactive scatter and top-down plots, and 5 collapsible technical guides with SVG schematics.
- `assets/`: masked sky captures, MP4 H.264 demo videos, comparison grids, analytical charts, and official SkyMonitor logos.
- `data/`: aggregated benchmark summaries and relative local ENU coordinates (`results.json`, `clips_meta.json`, `scatter_points.json`).

## Confidentiality Notice

This public repository contains **no source code**, **no model training scripts**, and **no station GPS coordinates**. All exported sky imagery is ground-masked, and all 3D trajectory plots use relative local East-North-Up (ENU) coordinates in kilometres only.

## Related Organization Repositories

- `skymonitor-pi2/skymonitor` (private): full software source code, `MODEL_REGISTRY.md`, evaluation history, and model releases.
- `skymonitor-pi2/rendu` (private): official ESILV deliverables and R&D PDF reports.
- `skymonitor-pi2/cao` (private): mechanical CAD models and enclosure drawings.
