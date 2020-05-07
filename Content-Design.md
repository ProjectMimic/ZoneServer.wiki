# Content directory layout

```
era/
  info.js
  zones/
    <zone>/
      regions/
      monters/
      npcs/
      battlefields/
      fishing/
      helm/
  quests/
  missions/
  spells/
  items/
  effects/
  abilities/
  monsters/
  jobs/
```

info.js contains a date as well as a description. The date is used to determine the load priority for era folders with them being loaded chronologically.

Scripts will contain delegates that are stored on the entity and they will support preloading, postloading and overloading. This means that existing functionality can be extended upon or completely overwritten in later era scripts.

One example would be having an "era" which would contain a patch for Sozu Rogberry as a pop NM. Inside it'd contain the scripts including adding the ??? npc, another for the mob dropping the pop item one to disable the PH from popping Sozu. This would allow for server admin to choose to keep the entire era, remove the era or choose to delete these specific scripts to make Sozu be a PH NM once more. This would also support custom changes by creating a custom era where any changes could easily be placed and distributed.

```
// sozu_rogberry.js

@overload
function onMobDespawn(mob)
    GetNPCByID(ID.npc.SOZU_ROGBERRY_QM):updateNPCHideTime(FORCE_SPAWN_QM_RESET_TIME)
end
```


# Quests

Every quest should be fully defined within a single script. Common functionality should be streamlined to be as simple as possible to implement including:
 * Interacting with an NPC
 * Trading an NPC
 * Starting/progressing/finishing a quest
 * Receiving an item/key item
 * Entering a region
 * Zoning in
 * Mob death
 * Specifying priority
 * Checking requirements
 * Specify if it is a CS (and should remove the player from the battlefield temporarily)


Quests are composed of multiple stages. Each stage is associated with some trigger that starts it. Such as interacting with an NPC causes the quest system to look at all quest stages associated with that NPC and if the player is on that quest stage then the quest stage is started which is usually playing some event. Once the stage finishes it will by default progress to the next stage in the quest or finish the quest if it is the last.