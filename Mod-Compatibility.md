# Mod Compatibility

OptiTime checks for several known mod interactions at startup. When an interaction affects one of its optimizations, OptiTime reports it and disables the affected feature. Other independent features can remain enabled.

## Known interactions

| Mod | What OptiTime does |
|---|---|
| Ancestral Bliss Shaders or Volumetric Shading Refreshed | Disables OptiTime shader assets so the other shader pack can take over. |
| CoriaenderShaders | Disables OptiTime's liquid and shadow shader replacements. Other shader features remain independent. |
| Combat Overhaul or Overhaullib | Disables OptiTime's entity animation optimization. |
| Electrical Progressive (Industry) | Disables OptiTime's handbook optimization. |
| Brutal Story or XBlood | Disables particle view-distance scaling to preserve blood effects. |
| Real Smoke or Firearms | Skips particle rejection for the affected off-thread particle pools. |

When an option is unavailable, check `.optitime status` and the game log for the reason. An affected option does not necessarily disable unrelated options.

## If an option is unavailable

1. Run `.optitime status` in game and check the message for that option.
2. Check `client-main.log` for an `[OptiTime]` compatibility message.
3. If another mod is listed, review its settings or temporarily disable it to confirm the interaction.
4. Report unexpected behavior with the Vintage Story and OptiTime versions, the relevant log excerpt, your mod list, and steps to reproduce.

For installation, commands, and configuration, see the [Usage Guide](Usage-Guide).
