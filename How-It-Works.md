# How It Works

OptiTime uses two techniques to improve client performance: custom shader variants and [Harmony](https://github.com/pardeike/Harmony) code patches. It doesn't change any game files — shader assets are loaded as overrides and code patches are applied in memory. Everything reverts to vanilla when the mod is removed.

## Shader optimizations

OptiTime ships replacement fragment/vertex shaders that do the same visual work with fewer GPU instructions. The visual output is nearly identical to vanilla — the cuts target redundant work, not quality.

### GodRays (`godrays.fsh`, `godrays.vsh`)

The vanilla godrays shader always runs the full ray march (180 samples) even when the sun is behind the player or the glow intensity is near zero. OptiTime adds an early-out: if the combined intensity and glow are below a threshold, the shader returns immediately. When it does run, it uses 90 samples instead of 180 — the visual difference is negligible because godrays are a low-frequency effect.

### Volumetric Clouds (`cloudvolumetric.fsh`)

The vanilla cloud shader marches up to 200 steps through the cloud volume. OptiTime reduces this to 128 steps and adds an early alpha clamp: once the accumulated alpha reaches near-opaque, it stops marching. This cuts overdraw significantly in dense cloud scenes without visible quality loss. Updated for the 1.22.0 depth-binned OIT system with 6 render targets.

### SSAO (`ssao.fsh`)

Screen-space ambient occlusion uses a kernel of random samples to estimate occlusion. Vanilla uses 24 samples (20 at lower quality). OptiTime reduces this to 16/14 and adds a depth-scaled radius — samples spread wider for distant geometry where fine detail isn't visible anyway. This also reduces the "shimmer" artifact that SSAO can produce at distance.

### Gaussian Blur (`blur.fsh`)

The vanilla blur shader uses 17 taps in a single pass. OptiTime reduces this to 9 taps using paired texture samples (sampling between two texels to get a weighted average of both in a single fetch). The result is visually identical but uses roughly half the texture reads.

### Liquid Droplets (`chunkliquid.fsh`)

The vanilla droplet hash function uses `sin()` for pseudo-random number generation, which is expensive on GPUs. OptiTime replaces it with a `fract()`-based hash that produces equivalent visual distribution at a fraction of the cost. Active in most non-desert, non-frozen biomes whenever water is visible.

## Code optimizations

All code optimizations use Harmony patches applied at startup. Each one targets a specific performance bottleneck identified through profiling.

### Dynamic Lights

**Target:** `SystemRenderPlayerEffects.onBeforeRender`

Vanilla scans a 120-block radius for light-emitting entities every frame and uses LINQ to sort them. OptiTime reduces the search radius to 35-60 blocks (scaled by view distance) and replaces the LINQ sort with an allocation-free partial selection sort. Uses direct field access via `FieldRefAccess` for zero-overhead instance field reads.

### Entity Animations

**Target:** `EntityShapeRenderer.OnBeforeRender`

Vanilla updates animation matrices for every visible entity every frame. OptiTime adds distance-based LOD: entities beyond 48 blocks update at half rate, and entities beyond 80 blocks update at quarter rate. These thresholds are conservative — animation quality is visually indistinguishable at those distances.

### Particles

**Target:** Particle system spawn rate

At very high view distances (384+ blocks), the particle system generates particles that are invisible to the player. OptiTime scales the particle budget: 75% at 384+ blocks view distance, 50% at 512+. Only affects spawn rate, not existing particles.

### Occlusion Culling

**Target:** `OcclusionCuller` enable gate

Vanilla's occlusion culling system has overhead that isn't always justified. OptiTime dynamically enables/disables it based on view distance, clamped between 70 and 200 chunks. At low view distances the overhead isn't worth it; at very high distances it provides significant savings.

### Chunk Tesselation

**Target:** `ChunkTesselatorManager.OnBeforeFrame` upload budget

Vanilla uploads chunk meshes using a fixed multiplier of 3 in the budget formula. OptiTime replaces this constant with an adaptive multiplier via a transpiler: 4x boost when queue is 50-150 (helps berry bushes and block entities), normal at low queue, throttle at 150+, emergency throttle at 300+. Frame time pressure further scales the multiplier to prevent frame drops during heavy loading.

### Ambient Sounds

**Target:** `AmbientSoundSystem` position updates

Vanilla updates ambient sound source positions every tick. OptiTime only updates when the player has moved a meaningful distance (several blocks), with a fallback interval to prevent sounds from going stale. Eliminates unnecessary audio API calls.

### Fly Sound

**Target:** Fly buzz volume updates

Similar to ambient sounds — vanilla recalculates fly buzz volume every frame. OptiTime only recalculates when the volume would actually change by a perceptible amount.

### GUI Manager

**Target:** `GuiManager.OnFinalizeFrame`

Vanilla iterates over open GUI dialogs using LINQ queries that allocate iterator objects every frame. OptiTime replaces this with a direct array-based iteration that allocates nothing. The render patch is on by default; the input patch is off by default because it's more likely to conflict with UI mods.

If another mod already patches `GuiManager.OnFinalizeFrame`, OptiTime auto-disables its GUI patch to avoid conflicts.

### Handbook

**Target:** `CollectibleBehaviorHandbookTextAndExtraInfo.GetHandbookInfo`

Vanilla recalculates item relationships (created by, used in, etc.) every time a handbook page is opened. OptiTime caches these relationships after an initial indexing pass at world load. The cache is invalidated when the item registry changes. This makes handbook pages load significantly faster, especially with large mod packs.

### Recipe Lookup

**Target:** `InventoryCraftingGrid.FindMatchingRecipe`

Vanilla iterates through all recipes on every crafting grid change. OptiTime adds three layers of optimization:
1. **Previous-match fast path** — if the last successful recipe still matches, return it immediately
2. **Positive cache** — exact grid states that previously matched are cached and revalidated before full search
3. **Candidate narrowing** — recipes are filtered by ingredient presence before full matching, while preserving vanilla recipe order

All three layers revalidate against vanilla logic to ensure correctness. If another mod patches the same recipe methods, OptiTime auto-disables the entire recipe optimization.

### Background FPS Limiter

**Target:** Frame rate cap when window is unfocused

When the game window loses focus, OptiTime drops the frame rate cap to a configurable value (default 20 FPS). This reduces CPU/GPU usage when the game is in the background.

### Weather Wind

**Target:** `WeatherSystemClient.OnRenderFrame` wind speed lookups

Vanilla calls `GetWindSpeedAt` twice per frame through a slow-access path involving region lookups and locks. The results are already lerp-smoothed, making per-frame updates redundant. OptiTime throttles these lookups to every 4th frame — the smoothed values continue updating every frame with the cached target.

### Ticking Blocks

**Target:** `SystemClientTickingBlocks.onOffThreadParticleTick` BlockPos allocations

Vanilla allocates a new `BlockPos` for every ticking block on every particle tick (~30Hz). With 1000-3000 ticking blocks (water, vegetation, torches), this creates 30K-90K heap allocations per second. OptiTime reuses a single `BlockPos` via `Set()` instead of `new`, eliminating the GC pressure entirely.

### Frame Pacing

**Target:** Frame rate limiting when VSync is off

Vanilla uses a simple `Thread.Sleep` for frame limiting, which has ~15ms granularity on Windows. OptiTime replaces this with a hybrid approach: sleep for the bulk of the wait time, then yield/spin for the remainder. This produces much more consistent frame times and eliminates the micro-stutter that coarse sleep causes.

A safety prefix on `FrameProfilerUtil.Leave()` guards against a vanilla race condition where the profiler's internal state can be null if profiling is toggled mid-frame. The longer frame pacing wait widens the window for this race, so the guard is applied alongside the pacing patch.

### TranslationService Thread-Safety Fix

**Target:** `TranslationService.HasTranslation` — `notFound` HashSet

Vanilla tracks missing translation keys in a plain `HashSet<string>` to deduplicate "lang key not found" log messages. However, the game calls `CreativeTab.CreateSearchCache` on a background thread during world load, which ends up calling `HasTranslation` and writing to that `HashSet` concurrently with the main thread. Since `HashSet` is not thread-safe, this causes an `InvalidOperationException` crash on some mod configurations. OptiTime replaces the `HashSet.Add` call with a `ConcurrentDictionary.TryAdd` via transpiler — same semantics, zero crash risk. This fix is always active and has no config toggle.

### Shadow PCF Reduction

**Target:** `fogandlight.fsh` — `getBrightnessFromShadowMap()`

Vanilla uses a 3×3 PCF kernel (9 texture lookups) for both near and far shadow cascades. The far cascade covers 150–510 blocks — at that distance, the extra 5 taps produce no visible quality improvement. OptiTime replaces the far cascade sampling with a 4-tap Vogel disk pattern using precomputed offsets (zero trig overhead). The near cascade keeps the full 9-tap kernel since shadow detail matters up close. Result: 56% fewer shadow texture lookups on the far cascade.

### Shadow Alpha Threshold

**Target:** `chunkshadowmap.fsh` — fragment discard threshold

Vanilla discards shadow map fragments with alpha below 0.02. This means nearly every semi-transparent vegetation fragment runs the full fragment shader before being discarded, defeating early-Z optimization. OptiTime raises the threshold to 0.15, allowing the GPU to discard more fragments earlier. The visual difference is negligible — shadow edges on leaves are already soft from PCF filtering.

### Shadow Vegetation Cull

**Target:** `ChunkRenderer.RenderShadow` — BlendNoCull pass in far cascade

Vanilla renders all vegetation (leaves, tall grass, flowers) into both shadow cascades at full detail. This is the most expensive part of shadow rendering — alpha-tested geometry with backface culling disabled. OptiTime skips the BlendNoCull render pass in the far shadow cascade via transpiler. Leaf and grass shadows at 150+ blocks are invisible to the player anyway. Opaque geometry (trunks, blocks) still casts shadows normally. Configurable via `ShadowFarVegetationCullEnabled` and `.optitime shadowveg on/off`.

### Entity Interpolation

**Target:** `EntityBehaviorInterpolatePosition.OnRenderFrame`

Vanilla interpolates remote entity positions using a simple queue-drain approach that can stutter when packets arrive in bursts or at irregular intervals. OptiTime adds four improvements:
1. **Flood protection** — accelerated playback instead of recursive queue drain when packets pile up
2. **Interval correction** — halves the interpolation interval (1/15s → 1/30s) for smoother motion
3. **Extrapolation** — constant-velocity prediction (200ms cap) with exponential decay when no new data arrives
4. **Hermite spline** — cubic interpolation using 3-point position history for natural-looking curves

All improvements target multiplayer smoothness. In singleplayer, entity positions are already authoritative and this optimization has no effect.

### Repulse Agents

**Target:** `EntityBehaviorRepulseAgents.OnGameTick`

Vanilla runs entity separation logic (push entities apart to prevent overlap) for every entity every tick. On client, non-player entities only check repulsion against the player — an O(1) operation per entity. OptiTime skips this entirely for non-player entities beyond 64 blocks from the player, since repulsion at that distance has zero visual effect. The player entity's own WalkEntities query (which handles all nearby repulsion) is never skipped. With 200+ creatures loaded, 60-70% are typically beyond 64 blocks.

## Safety model

### At startup

Each Harmony patch checks that its target method exists and has the expected signature. If the game updated and a method changed, the patch isn't applied. The optimization stays disabled and vanilla code runs normally.

### Conflict detection

Before applying patches, OptiTime checks if another mod has already patched the same method. If so, OptiTime skips its patch to avoid unpredictable interactions. This is logged so the user knows what happened.

### Shader fallback

If Ancestral Bliss Shaders or Volumetric Shading Refreshed is detected, OptiTime doesn't load its shader assets at all. Code optimizations remain active.
