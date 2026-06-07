# How It Works

OptiTime uses two techniques: custom shader variants and [Harmony](https://github.com/pardeike/Harmony) code patches. Shader assets load as overrides; code patches apply in memory. Remove the mod and everything reverts to vanilla.

## Shader optimizations

OptiTime ships replacement shaders that do the same visual work with fewer GPU instructions. Visual output matches vanilla. The cuts target redundant work, not quality.

### Gaussian Blur (`blur.fsh`, `blur.vsh`)

Vanilla's blur shader uses 17 taps in a single pass. OptiTime reduces this to 9 taps by sampling between texel pairs (each fetch returns a weighted average of two texels). Visually identical, half the texture reads.

### Liquid Droplets (`chunkliquid.fsh`)

Vanilla's droplet hash uses `sin()` for pseudo-random generation. GPUs execute `sin()` slowly. OptiTime replaces it with a `fract()`-based hash (Dave Hoskins hash22) that produces equivalent visual distribution at a fraction of the cost. Active whenever water is visible.

## Code optimizations

All code patches apply via Harmony at startup. Each targets a specific bottleneck found through profiling.

### Dynamic Lights

**Target:** `SystemRenderPlayerEffects.onBeforeRender`

Vanilla scans a 120-block radius for light-emitting entities every frame and sorts them with LINQ. OptiTime reduces the radius to 35-60 blocks (scaled by view distance) and replaces LINQ with an allocation-free partial selection sort. Field reads go through `FieldRefAccess` for zero overhead.

### Entity Animations

**Target:** `SystemRenderEntities.OnBeforeRender`

Vanilla calls `BeforeRender` (lighting, tesselation) and `OnClientFrame` (animation tick) for every entity every frame. OptiTime adds distance-based LOD for the visual `BeforeRender` call: entities beyond 48 blocks skip render prep at half rate, beyond 80 blocks at quarter rate. `OnClientFrame` always runs for all entities (matching vanilla) since animation state machines, frame callbacks, and sound systems depend on it. Projectiles (arrows, bobbers) are exempt from LOD and always get full updates.

### Particles

**Target:** Particle system spawn rate

At 384+ blocks view distance, the particle system generates particles no player can see. OptiTime scales spawn budgets: 75% at 384+, 50% at 512+. Affects spawn rate only, not existing particles.

### Occlusion Culling

**Target:** `OcclusionCuller` enable gate

Vanilla's occlusion culling has overhead that pays off only at certain view distances. OptiTime enables/disables it dynamically, clamped between 70 and 200 chunks. Below 70 the overhead exceeds savings; above 200 the savings dominate.

### Ambient Sounds

**Target:** `AmbientSoundSystem` position updates

Vanilla updates ambient sound source positions every tick. OptiTime updates only when the player moves several blocks, with a 200ms fallback to prevent stale audio. Eliminates unnecessary audio API calls.

### Fly Sound

**Target:** Fly buzz volume updates

Vanilla recalculates fly buzz volume every frame. OptiTime recalculates only when volume changes by a perceptible amount (>1%).

### GUI Manager

**Target:** `GuiManager.OnFinalizeFrame`

Vanilla iterates open GUI dialogs using LINQ queries that allocate iterator objects every frame. OptiTime replaces these with direct array iteration. Zero allocations per frame. The render patch is on by default; the input patch defaults to off (higher conflict risk with UI mods).

If another mod patches `GuiManager.OnFinalizeFrame` first, OptiTime skips its GUI patch.

### Handbook

**Target:** `CollectibleBehaviorHandbookTextAndExtraInfo.GetHandbookInfo`

Vanilla recalculates item relationships (created by, used in, etc.) every time you open a handbook page. OptiTime caches these after an initial async indexing pass at world load. The cache invalidates when the item registry changes. With large mod packs (200+ items), page loads drop from hundreds of milliseconds to single digits.

### Recipe Lookup

**Target:** `InventoryCraftingGrid.FindMatchingRecipe`

Vanilla iterates all recipes on every crafting grid change. OptiTime adds three layers:
1. **Previous-match fast path**: last successful recipe still matches? Return it.
2. **Positive cache**: grid states that previously matched are cached and revalidated.
3. **Candidate narrowing**: filter recipes by ingredient presence before full matching. Preserves vanilla recipe order.

All layers revalidate against vanilla logic. If narrowing finds no candidates but the grid has items, OptiTime falls through to vanilla as a safety net. If another mod patches recipe methods, the entire optimization disables.

### Background FPS Limiter

**Target:** Frame rate cap when unfocused

When the game window loses focus, OptiTime drops the cap to a configurable value (default 20 FPS). Cuts CPU/GPU usage while alt-tabbed.

### Weather Wind

**Target:** `WeatherSystemClient.OnRenderFrame` wind speed lookups

Vanilla calls `GetWindSpeedAt` twice per frame through a slow path involving region lookups and locks. The results are lerp-smoothed, making per-frame updates redundant. OptiTime throttles to every 4th frame. Smoothed values continue updating every frame from the cached target.

### Ticking Blocks

**Target:** `SystemClientTickingBlocks.onOffThreadParticleTick` BlockPos allocations

Vanilla allocates a new `BlockPos` for every ticking block on every particle tick (~30Hz). With 1000-3000 ticking blocks (water, vegetation, torches), this creates 30K-90K heap allocations per second. OptiTime reuses a single `BlockPos` via `Set()` instead of `new`, eliminating the GC pressure entirely.

### Frame Pacing

**Target:** Frame rate limiting when VSync is off

Vanilla uses `Thread.Sleep` for frame limiting (~15ms granularity on Windows). OptiTime replaces this with a hybrid: sleep for the bulk, yield/spin for the remainder. Frame times become consistent and the micro-stutter from coarse sleep disappears.

A safety prefix on `FrameProfilerUtil.Leave()` guards a vanilla race condition where the profiler can be null if toggled mid-frame. The longer pacing wait widens this window, so the guard ships alongside the pacing patch.

### TranslationService Thread-Safety Fix

**Target:** `TranslationService.HasTranslation`

Vanilla tracks missing translation keys in a `HashSet<string>`. The game also calls `CreativeTab.CreateSearchCache` on a background thread during world load, which writes to that `HashSet` concurrently. `HashSet` is not thread-safe; this causes `InvalidOperationException` crashes with large mod packs. OptiTime replaces the `HashSet.Add` with `ConcurrentDictionary.TryAdd` via transpiler. Same semantics, zero crash risk. Always active, no config toggle.

### Shadow PCF Reduction

**Target:** `fogandlight.fsh` / `getBrightnessFromShadowMap()`

Vanilla uses a 3×3 PCF kernel (9 texture lookups) for both near and far shadow cascades. The far cascade covers 150-510 blocks. At that distance, the extra 5 taps produce no visible quality improvement. OptiTime replaces the far cascade sampling with a 4-tap Vogel disk pattern using precomputed offsets (zero trig overhead). The near cascade keeps the full 9-tap kernel since shadow detail matters up close. Result: 56% fewer shadow texture lookups on the far cascade.

### Shadow Alpha Threshold

**Target:** `chunkshadowmap.fsh` fragment discard threshold

Vanilla discards shadow map fragments with alpha below 0.02. Nearly every semi-transparent vegetation fragment runs the full fragment shader before being discarded, defeating early-Z optimization. OptiTime raises the threshold to 0.15, allowing the GPU to discard more fragments earlier. The visual difference is negligible; shadow edges on leaves are already soft from PCF filtering.

### Shadow Vegetation Cull

**Target:** `ChunkRenderer.RenderShadow` BlendNoCull pass in far cascade

Vanilla renders all vegetation (leaves, grass, flowers) into both shadow cascades at full detail. Alpha-tested geometry with backface culling disabled is the most expensive part of shadow rendering. OptiTime skips the BlendNoCull pass in the far cascade via transpiler. Leaf and grass shadows at 150+ blocks are invisible anyway. Opaque geometry (trunks, blocks) still casts shadows. Configurable via `ShadowFarVegetationCullEnabled`.

### Entity Interpolation

**Target:** `EntityBehaviorInterpolatePosition.OnReceivedServerPos`

Vanilla interpolates remote entity positions with a queue that recursively drains at 20+ entries. When packets pile up (lag spike), the entity teleports in one frame. OptiTime replaces this with graduated flood protection:

- **15-50 queued snapshots:** accelerated playback (up to 4x speed), smooth catch-up
- **50+ queued snapshots:** hard teleport (same as vanilla but at a higher threshold)

Avoids the jarring teleport vanilla triggers at just 20 packets while preventing unbounded queue growth. In singleplayer, positions are authoritative and this has no effect.

### Repulse Agents

**Target:** `EntityBehaviorRepulseAgents.OnGameTick`

Vanilla runs entity separation logic for every entity every tick. On client, non-player entities check repulsion only against the player (O(1) per entity). OptiTime skips this for non-player entities beyond 64 blocks. Repulsion at that distance has zero visual effect. The player entity's own WalkEntities query (handling all nearby repulsion) is never skipped. With 200+ creatures loaded, 60-70% are beyond 64 blocks.

## Safety model

### Startup validation

Each Harmony patch verifies its target method exists with the expected signature. If the game updated and a method changed, the patch stays disabled. Vanilla code runs.

### Conflict detection

Before patching, OptiTime checks if another mod already patched the same method. If so, OptiTime skips that patch. A log entry records what happened.

### Shader fallback

If Ancestral Bliss, Volumetric Shading Refreshed, or CoriaenderShaders is detected, OptiTime skips shader file replacements. Code optimizations stay active. Blur has its own independent toggle.

## Measured Performance (v1.5.9)

All measurements captured via the built-in diagnostic framework (`.optitime diag all dump`) during a 5-minute multiplayer session with ~20 entities, view distance 256, shadow quality 1.

| Optimization | Work Avoided | Reduction |
|---|---|---|
| Particles | 45,607 spawns culled | 76.5% |
| Ambient Sound | 5,836 updates skipped | 81.3% |
| Weather Wind | 5,890 ticks skipped | 75.0% |
| Entity Animations | 29,024 ticks skipped via LOD | 21.4% |
| Repulse Agents | 158,284 physics ticks skipped | 47.3% |
| Shadow Vegetation | 7,853 passes fully culled | 100% |
| Shadow Entities | 51,745 draws culled | 21.5% |
| Ticking Blocks | 69,810 allocations avoided (1.6 MB) | 248/s |
| GUI Manager | 7,853 renders via zero-alloc path | 100% |
| Fly Sound | 141 calls suppressed | 54.0% |
| Entity Interpolation | Flood protection (accelerated playback) | n/a |
| Background FPS | ~27 fps unfocused vs 60+ focused | ~55% less work |
| Frame Pacing | 461 precise frames, avg overshoot 0.40ms | 100% precise |

### Measure it yourself

1. `.optitime diag all on` (zero cost when off)
2. Play 3-5 minutes
3. `.optitime diag all dump` (results in chat and `client-main.log`)

Counters use `Interlocked` operations. Overhead when enabled: <0.3% CPU.
