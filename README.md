# THE ROOM NODE — Spatial Compute Viability Instrument

Interactive browser-based simulation exploring the viability of a silent **<40 W room node** for offloading heavy spatial compute from lightweight wearables and household robotics.

**Core idea:** Moving compute 4 m away (instead of to the cloud or into the glasses) eliminates lag, device weight, and bulky face-mounted batteries while staying inside residential thermal and acoustic limits.

## Features

- Live physics engine with coupled power, latency, thermal, acoustic, and mass models
- Progressive disclosure: Overview (plain English) vs Engineering Specs
- Reality presets: 2026 Room Node Ideal, Cloud Offload, Conventional GPU Box
- Interactive levers for visual fidelity, silicon architecture (GPU / Digital CIM / Analog CIM / NVM CIM), and glasses optics
- Animated canvas visualizing room box, wireless link, and glasses comfort
- Physics drawer with stacked power breakdowns, governing equations, and stress-test sliders
- Automatic "Solve Bottleneck" that applies the nearest viable configuration

## Run it

Just open `index.html` in any modern browser. No build step required.

## Physical ceilings tracked

- Room acoustic / thermal envelope (≤ 40 W, silent passive ≤ 16 W)
- Motion-to-photon latency (≤ 20 ms comfort limit)
- Biological skin thermal limit (ΔT ≤ 1.0 °C)
- Glasses battery / delivery ceiling

Built as a single self-contained HTML file with Tailwind CSS (CDN) and a custom 60 fps canvas renderer.
