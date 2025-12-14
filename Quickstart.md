## 1) Initialize the API (your plugin `onEnable`)
```java
@Override
public void onEnable() {
    NpcApi.createInstance(this, new NpcConfig());
}
```

## 2) Clean shutdown (your plugin `onDisable`)
```java
@Override
public void onDisable() {
    NpcApi.disable();
}
```

## 3) Create & show an NPC
```java
Location loc = player.getLocation();

// Names are `NpcName` (static or dynamic)
NPC npc = new NPC(loc, NpcName.of(Component.text("Hello!")));

// Enable => shows to players (it reloads internally)
npc.setEnabled(true);

// Optionally persist
npc.save();
```

## 4) React to clicks
```java
npc.setClickEvent(event -> {
    Player p = event.getPlayer();
    p.sendMessage(Component.text("You clicked: ").append(event.getNpc().getName(p)));
});
```

## 5) Update after changes
- Some changes can be pushed automatically if `NpcConfig#autoUpdate(true)` is enabled.
- Otherwise call `npc.reload()` after changes to ensure all viewers see them.
