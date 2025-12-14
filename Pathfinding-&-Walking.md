## Create a path
Use `PathfindingUtils` to compute a `Path` from waypoints.

### Sync
```java
List<Location> waypoints = List.of(a, b, c);

Path path = PathfindingUtils.findPath(
  waypoints,
  20_000,  // maxIterations
  true,    // allowDiagonalMovement
  (segment, total) -> {} // optional progress listener
);
```

### Async
```java
PathfindingUtils.findPathAsync(waypoints, 20_000, true, null)
  .thenAccept(path -> npc.walkTo(path, 0.3, true));
```

## Walk the NPC
```java
npc.walkTo(path, 0.3, true);
```

Full overload:
```java
npc.walkTo(path, 0.3, true, result -> {
    // result is WalkingResult.SUCCESS or WalkingResult.CANCELLED
}, player1, player2);
```

Notes:
- speed is clamped to `[0.1, 1.0]`
- if `changeRealLocation` is false, it can be “visual-only”
- starting a new walk cancels the previous one

## Cancel walking
```java
if (npc.isWalking()) npc.cancelWalking();
```
