## NpcInteractEvent
Fired when a player interacts with an NPC. Provides:
- `getPlayer()`
- `getNpc()`
- `getAction()` (`ClickActionType.LEFT/RIGHT/BOTH`)
It is cancellable.

### Listen normally (Bukkit listener)
```java
@EventHandler
public void onNpcInteract(NpcInteractEvent e) {
    e.getPlayer().sendMessage(Component.text("Clicked: ").append(e.getNpc().getName(e.getPlayer())));
}
```

### Per-NPC click action
NpcApi also has a convenience hook:
```java
npc.setClickEvent(event -> {
    // event is NpcInteractEvent
});
```

## Walking events

### NpcStartWalkingEvent (Cancellable)
Fired before walking begins. You can:
- cancel it
- modify speed (`setWalkSpeed(double)`)
- modify real-location updates (`setChangeRealLocation(boolean)`)

### NpcStopWalkingEvent
Fired when walking ends (success/cancelled). Contains:
- `getWalkingResult()` (`WalkingResult.SUCCESS` / `WalkingResult.CANCELLED`)
- `changeRealLocation()` and `setChangeRealLocation(...)`

Example:
```java
@EventHandler
public void onStart(NpcStartWalkingEvent e) {
    if (e.getWalkSpeed() > 0.5) e.setWalkSpeed(0.5);
}
```
