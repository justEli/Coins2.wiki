Every event within a drop has a filter, and that filter has a few different aspects. The settings within these aspects are different for every event. Here are the most common aspects:
- `initiator`: The trigger for the event to occur, like a player, entity or it could even be anything for some events.
- `target`: The target of the event, like an entity that was hit, a block that was mined, or an advancement that was completed.
- `location`: The location where the event occured at. 

Down here are all the available filter options for all events. When a `List<String>` is left empty (`[]`), it means that *any* will be accepted.
> Last updated on May 7, 2026.
## advancement_done
```yml
initiator:
  permission: String
target:
  type: List<String> # advancement types
location:
  disabled-worlds: List<String>
```

## block_break
```yml
initiator:
  type: List<String> # 'minecraft:player' and/or 'minecraft:enderman'
  permission: String
target:
  type: List<String> # block types
  min-xp-drop: Integer
  allow-same-block: Boolean
location:
  disabled-worlds: List<String>
  cooldown:
    cap-amount: Boolean
    duration: TimeString
```

## crop_harvest
```yml
initiator:
  type: List<String> # 'minecraft:player' and/or 'minecraft:villager'
  permission: String
target:
  type: List<String> # block types
location:
  disabled-worlds: List<String>
  cooldown:
    cap-amount: Boolean
    duration: TimeString
```

## entity_breed
```yml
initiator:
  type: List<String> # 'minecraft:player', or [] if accepting any
  permission: String
target:
  type: List<String> # entity types
  category: List<String> # passive, hostile, tameable, from_spawner, from_split, etc.
location:
  disabled-worlds: List<String>
  cooldown:
    cap-amount: Boolean
    duration: TimeString
```

## entity_catch
```yml
initiator:
  permission: String
target:
  type: List<String> # entity type; 'minecraft:cod', etc.
  category: List<String> # passive, hostile, tameable, from_spawner, from_split, etc.
  min-xp-drop: Integer
location:
  disabled-worlds: List<String>
  cooldown:
    cap-amount: Boolean
    duration: TimeString
```

## entity_death
```yml
initiator:
  any: Boolean # set to false to prevent this drop to trigger if there is no initiator entity
  permission: String
  type: List<String> # 'minecraft:player', 'minecraft:skeleton', or [] if accepting any (also natural death)
  # (not yet added) action: List<String> # 'projectile' and/or 'stabbing', or [] if accepting any
target:
  type: List<String> # entity types
  category: List<String> # passive, hostile, tameable, from_spawner, from_split, etc.
  min-xp-drop: Integer
  prevent-alts: Boolean # if initiator and target are player
  min-player-damage: Double # percentage
location:
  disabled-worlds: List<String>
  cooldown:
    cap-amount: Boolean
    duration: TimeString
```

## entity_tame
```yml
initiator:
  permission: String
target:
  type: List<String> # entity types
  category: List<String> # passive, hostile, tameable, from_spawner, from_split, etc.
location:
  disabled-worlds: List<String>
  cooldown:
    cap-amount: Boolean
    duration: TimeString
```

## item_enchant
```yml
initiator:
  permission: String
target:
  type: List<String> # enchantment types
location:
  disabled-worlds: List<String>
  cooldown:
    cap-amount: Boolean
    duration: TimeString
```

## item_repair
```yml
initiator:
  permission: String
target:
  type: List<String> # item types
location:
  disabled-worlds: List<String>
  cooldown:
    cap-amount: Boolean
    duration: TimeString
```

## loot_chest_open
```yml
initiator:
  permission: String
location:
  disabled-worlds: List<String>
```

## potion_brew
```yml
location:
  disabled-worlds: List<String>
  cooldown:
    cap-amount: Boolean
    duration: TimeString
```

## recipe_unlock
```yml
initiator:
  permission: String
location:
  disabled-worlds: List<String>
```
