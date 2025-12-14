## NPC is not visible
Check:
- You called `NpcApi.createInstance(...)`
- You called `npc.setEnabled(true)`
- The player is in the same world as the NPC (`showNPCToPlayer` hides if worlds differ)
- NPC is disabled: only OP or players with `npc.admin` will see it

## Options don’t apply
- If `NpcConfig#autoUpdate(false)` (default), call `npc.reload()` after changing options.
- Some options may be version dependent.

## Skins don’t update / look wrong
- `NpcOption.USE_PLAYER_SKIN` overrides `NpcOption.SKIN`
- Mojang / MineSkin requests can fail; use async fetch and handle empty Optional.
- For Placeholder-based skins, ensure PlaceholderAPI is installed and enabled.

## Walking doesn’t start
- `NpcStartWalkingEvent` can be cancelled by another plugin.
- The path may be invalid (PathfindingUtils throws `PathfindingException`).

## NPCs don’t load after restart
- Ensure your plugin calls `NpcApi.createInstance(...)` early in `onEnable`.
- Check `NpcManager.loadExceptions` (enable `NpcConfig#debug(true)`).
- Worlds that load later will load NPCs later (queue mechanism).

## Memory / performance notes
- Avoid creating too many NPCs with frequent placeholder updates.
- Prefer `findPathAsync` for expensive pathfinding work.
