Options are defined in `NpcOption` and set via:
```java
npc.setOption(NpcOption.GLOWING, ChatFormat.RED);
```

Read:
```java
ChatFormat current = npc.getOption(NpcOption.GLOWING);
```

## Common options

### Tab list visibility
```java
npc.setOption(NpcOption.SHOW_TAB_LIST, false);
```

### Equipment
```java
Map<EquipmentSlot, ItemStack> eq = new HashMap<>();
eq.put(EquipmentSlot.HAND, new ItemStack(Material.DIAMOND_SWORD));
npc.setOption(NpcOption.EQUIPMENT, eq);
```

### Skin parts
```java
npc.setOption(NpcOption.SKIN_PARTS, new SkinParts[] { SkinParts.HAT, SkinParts.JACKET });
```

### Look at nearby players
`LOOK_AT_PLAYER` is a radius in blocks. The scheduled task runs every `NpcConfig#lookAtTimer(...)` ticks.
```java
npc.setOption(NpcOption.LOOK_AT_PLAYER, 6.0);
```

### Pose
```java
npc.setOption(NpcOption.POSE, Pose.SITTING);
```

### Scale
```java
npc.setOption(NpcOption.SCALE, 0.75);
```

## Auto updates vs reload
`NPC#setOption(...)` can send packets automatically when `NpcApi.config.autoUpdate()` is true.
If auto-update is false (default), do:
```java
npc.reload();
```

## Version compatibility
Some options are version-locked internally (`NpcOption#since(...)`) and may do nothing on newer/older MC versions.
Example: `LIST_ORDER` only affects versions older than 1.21.2.
