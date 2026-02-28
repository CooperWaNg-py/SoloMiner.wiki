<p align="center">
  <img src="https://raw.githubusercontent.com/CooperWaNg-py/SoloMiner/main/logo.png" width="128" alt="SoloMiner">
</p>

# SoloMiner Wiki

Welcome to the SoloMiner technical wiki. This documentation covers the internals of SoloMiner for developers who want to understand, modify, or contribute to the project.

**Version:** 1.3.0 | **Author:** Cooper Wang | **License:** MIT

---

## Pages

- **[Architecture](Architecture)** -- System overview, thread model, data flow
- **[Metal GPU Shader](Metal-GPU-Shader)** -- SHA-256d compute kernel, dispatch model, target comparison
- **[Mining Engine](Mining-Engine)** -- Mining loop, job processing, difficulty auto-tuning, reconnection
- **[Stratum Protocol](Stratum-Protocol)** -- Stratum v1 client, message routing, keepalive, share submission
- **[Configuration](Configuration)** -- Config fields, file paths, address validation, atomic writes
- **[UI System](UI-System)** -- macOS popover GUI, TUI, color palette, Core Animation
- **[Building](Building)** -- PyInstaller, py2app, CI/CD pipeline, app icon
- **[Modifying the Code](Modifying-the-Code)** -- Guide to changing SoloMiner: where things live, how to add features, conventions

---

## Quick Reference

| Component | File | Lines |
|-----------|------|-------|
| Metal SHA-256d shader | `solominer/metal_miner.py` | ~470 |
| Mining engine | `solominer/engine.py` | ~676 |
| Stratum v1 client | `solominer/stratum.py` | ~671 |
| Configuration | `solominer/config.py` | ~426 |
| macOS GUI | `solominer/ui.py` | ~2386 |
| Terminal UI | `solominer/tui.py` | ~1346 |
| Entry point | `main.py` | ~135 |
| CLI miner | `cli.py` | ~297 |

## Tech Stack

| Layer | Technology |
|-------|------------|
| GUI Framework | PyObjC + AppKit |
| GPU Compute | Apple Metal (MSL) |
| Hash Algorithm | SHA-256d (double SHA-256) |
| Pool Protocol | Stratum v1 (JSON over TCP) |
| Animation | Core Animation (Quartz) |
| Build Tools | PyInstaller, py2app |
| CI/CD | GitHub Actions (macOS 14 runner) |
| Platform | macOS 12+ (ARM + Intel) |
