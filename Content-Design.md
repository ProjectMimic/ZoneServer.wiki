Content directory layout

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