in EnchantWithMob mod. It make Enchanted Entity has Glow Eye

You can make Own Enchanted Glow Eye for Another Modded Mob(Such as Alex Caves and TwilightForest etc...) in Datapack

## How To Work

for add own Glow Eye in modded entity. you can use datapack to add Glow Eye

first. you need to setup two things what texture use to. and what this glow eye add to entity type.

here is example 1:

"entity_type" can set what entity type should have those texture.

```
{
  "entity_type": [
    "minecraft:guardian",
    "minecraft:elder_guardian"
  ],
  "texture": "enchantwithmob:textures/entity/enchant_eye/enchanted_guardian_eyes.png"
}
```

and entity_type can use with tag :

```
{
  "entity_type": "#minecraft:skeletons",
  "texture": "enchantwithmob:textures/entity/enchant_eye/enchanted_skeleton_eyes.png"
}
```