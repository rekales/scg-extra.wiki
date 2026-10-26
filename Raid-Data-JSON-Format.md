## Top-Level

| Field | Type | Notes |
|---|---|---|
| `raid_id` | string | Unique raid identifier. |
| `flare_raid_id` | string | Optional. Flare raid id used to start this raid. |
| `waves` | Wave[] | Ordered wave list. |
| `infantry` | RaiderEntry[] | |
| `elite` | RaiderEntry[] | |
| `miniboss` | RaiderEntry[] | |
| `boss` | RaiderEntry[] | |
| `loot` | ResourceLocation | Optional. Loot table rolled on completion. |

## Wave
Defines how many spawns of each rank are filled per wave.

## RaiderEntry

| Field | Type | Default | Notes |
|---|---|---|---|
| `entity_id` | ResourceLocation | — | ResourceLocation of the entity |
| `weight` | double | 1.0 | Optional. Spawn probability weight. Must be > 0. |
| `value` | double | 1.0 | Optional. Budget consumed per spawn (0.25 means 4 of this entry is equivalent to 1 spawn). Must be > 0. |
| `max_health` | double | — | Optional. Overrides max health. |
| `max_count` | int | — | Optional. Spawn cap per wave. |

Sampling is weighted random without replacement up to `max_count`. A wave budget of `8` with entries of `value: 1.0` spawns 8 entities.

## Example
```json
{
  "raid_id": "example",
  "flare_raid_id" : "vanilla",
  "finish_loot" : "scgextra:raid/vanilla",

  "waves": [
    {
      "infantry": 6,
      "elite": 2
    },
    {
      "infantry": 2,
      "elite": 1,
      "miniboss": 1
    },
    {
      "boss": 1
    }
  ],

  "infantry": [
    {
      "entity_id": "minecraft:zombie",
      "weight": 2.0
    },
    {
      "entity_id": "minecraft:skeleton",
      "value": 1.5
    }
  ],
  "elite": [
    {
      "entity_id": "minecraft:husk",
      "max_health": 60
    }
  ],
  "miniboss": [
    {
      "entity_id": "minecraft:witch"
    }
  ],
  "boss": [
    {
      "entity_id": "minecraft:wither_skeleton"
    }
  ]
}
```
