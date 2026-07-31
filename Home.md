# OptiTime

Client-side performance optimizations for Vintage Story. Shader cuts, entity animation LOD, frame pacing, recipe caching, and 15+ other individually toggleable patches.

**Current version: v1.5.16** | Vintage Story 1.22.0+ (verified up to 1.22.6)

## Optimizations
- Shader rewrites (Blur, Liquid Droplets, Shadow Alpha)
- Entity animation distance LOD
- Entity shadow distance culling
- Dynamic light view-distance culling
- Precise frame pacing (VSync off, Windows)
- Handbook and recipe lookup caching
- Weather wind throttle, ticking blocks GC reduction
- Entity interpolation smoothing (multiplayer)
- Repulse agents distance cull
- Shadow far vegetation cull
- Background FPS limiter

Each optimization auto-disables on Harmony conflict.

## Pages
- [Usage Guide](Usage-Guide): installation, commands, configuration, troubleshooting
- [How It Works](How-It-Works): technical details for each optimization
- [Mod Compatibility](Mod-Compatibility): 100+ mods tested, known conflicts, auto-detection

## Related mods
- [Synergy](https://github.com/Zaldaryon/Synergy): server-side performance and fluidity
- [Tungsten](https://github.com/Zaldaryon/Tungsten): server-side allocation reduction
