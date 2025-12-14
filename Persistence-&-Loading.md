## Where NPCs are stored
`NPC#save()` writes files to:
- `<plugin data folder>/NPC/<uuid>.npc`

## Saving
```java
npc.save();
```

## Auto-loading on startup
When you call `NpcApi.createInstance(...)` it does:
- `NpcManager.loadNPCs()`

NPC loading behavior:
- If the world is not loaded yet, the NPC is queued
- When a world loads (`WorldLoadEvent`), queued NPCs are loaded via `NpcManager.loadWorld(world)`

## Loading failures
`NpcManager.loadNPCs()` collects exceptions in:
- `NpcManager.loadExceptions` (map: filename -> exception)

If `NpcApi.config.debug()` is true, stacktraces are printed.

## Click actions persistence
`NpcClickAction` is `Serializable`.
During deserialization, the click action is `initialize()`'d:
- `clickEvent.initialize()`
