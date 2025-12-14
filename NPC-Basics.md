## Creating an NPC
```java
NPC npc = new NPC(location); // random UUID, empty name
```

Or with a fixed UUID:
```java
NPC npc = new NPC(location, uuid);
```

Or with a name:
```java
NPC npc = new NPC(location, uuid, NpcName.of(Component.text("Shop")));
```

## Enable / Disable
```java
npc.setEnabled(true);  // visible to normal players
npc.setEnabled(false); // hidden from normal players
```

### Permission note
In `NPC#showNPCToPlayer(Player)`:
- If the NPC is disabled, it is **only shown** to players with `npc.admin` (or OP).

## Showing / hiding
```java
npc.showNpcToAllPlayers();
npc.showNPCToPlayer(player);

npc.hideNpcFromAllPlayers();
npc.hideNpcFromPlayer(player);
```

## Moving
```java
npc.setLocation(newLocation);       // changes server-side location
npc.changeRealLocation(newLocation); // sends teleport packet to viewers
```

## Name handling (`NpcName`)
`NpcName` supports:
- **Static** names: `NpcName.of(Component.text("Bob"))`
- **Dynamic** names per player: `NpcName.of(player -> ..., fallbackComponent)`

```java
NpcName dynamic = NpcName.of(
  player -> Component.text("Hello " + player.getName()),
  Component.text("Hello")
);

npc.setName(dynamic);
```

## Animations
```java
npc.playAnimation(player, AnimatePacket.Animation.SWING_MAIN_ARM);
```

## Copying
```java
NPC clone = npc.copy(otherLocation);
clone.setEnabled(true);
```
