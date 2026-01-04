There are 3 related types:
- `Skin` (static skin: name/value/signature)
- `NpcSkin` (static or dynamic, implements `SkinData`)
- `NpcOption.SKIN` expects a `NpcSkin` (or any `SkinData` that resolves to a `Skin`)

## 1) Use the viewing player's skin
```java
npc.setOption(NpcOption.USE_PLAYER_SKIN, true);
```

## 2) Apply a skin from an online player
```java
Skin s = Skin.fromPlayer(player);
if (s != null) {
    npc.setOption(NpcOption.SKIN, NpcSkin.of(s));
}
```

## 3) Fetch a skin from Mojang (UUID or name)
```java
Skin.fetchSkinAsync(uuid).thenAccept(opt -> opt.ifPresent(s ->
    npc.setOption(NpcOption.SKIN, NpcSkin.of(s))
));
```

## 4) Upload a local PNG skin via MineSkin
```java
File png = new File(getDataFolder(), "skin.png");
Skin.fetchSkinAsync(png).thenAccept(opt -> opt.ifPresent(s ->
    npc.setOption(NpcOption.SKIN, NpcSkin.of(s))
));
```

## 5) Dynamic skins (per-player/per-npc)
NpcApi supports dynamic skins using `NpcSkin.of((player, npc, input) -> ..., fallbackSkin)`.

```java
NpcSkin dyn = NpcSkin.of(
  (viewer, npc1, input) -> Skin.fromPlayer(viewer), // per-viewer skin
  new Skin(null, "", "") // fallback (must be a valid skin to show anything)
);

npc.setOption(NpcOption.SKIN, dyn);
```

## PlaceholderAPI integration
If PlaceholderAPI is installed:
- dynamic `NpcName` updates run on a timer (`NpcConfig#placeholderTimer(...)`)
- dynamic skins are also refreshed when placeholders change
