# OptiTime

Client-side performance optimizations for Vintage Story. Shader cuts, entity animation LOD, chunk tesselation throttling, frame pacing, and more.

**Current version: v1.5.10** — For Vintage Story 1.22.0+

## What it does
- Shader optimizations (Gaussian Blur, Liquid Droplets, Shadow Alpha — each independently toggleable)
- Entity animation distance LOD
- Entity shadow distance culling
- Dynamic light view distance culling
- Precise frame pacing (VSync off)
- Handbook and recipe lookup caching
- Weather wind throttle, ticking blocks GC reduction
- Entity interpolation smoothing for multiplayer
- Repulse agents distance cull
- Shadow far vegetation cull

All optimizations individually toggleable. Auto-disables on Harmony conflict.

## Pages
- [Usage Guide](Usage-Guide) — Installation, commands, configuration, and troubleshooting
- [How It Works](How-It-Works) — What OptiTime actually does under the hood
- [Mod Compatibility](Mod-Compatibility) — 100+ mods tested, known conflicts, and auto-detection

## Related mods
- [Synergy](https://github.com/Zaldaryon/Synergy) — Server-side performance and fluidity optimizations
- [Tungsten](https://github.com/Zaldaryon/Tungsten) — Server-side allocation reduction
