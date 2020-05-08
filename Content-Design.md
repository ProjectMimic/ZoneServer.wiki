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

# Monster Archetypes

Archetypes generally represent monster families but can be more. Archetypes can inherit from other archetypes. This supports monster families that change from expansion to expansion as well NMs that change aspects of the base family. All archetype properties can be overwritten in subarchetypes or on individual monsters.

## Properties
* job
* secondary job
* (how secondary job is used)
* look (model)
* model size
* ecosystem
* speed
* subspeed?
* agressive
* linking
* detection method(s)
* roam behavior
* attack delay
* charmable
* entityFlags?
* namePrefix?
* spells
* abilities (TP moves)
* Stat ranks
  * hp_mod (rank?)
  * mp_mod (rank?)
  * strrank
  * dexrank
  * vitrank
  * agirank
  * intrank
  * mndrank
  * chrrank
  * evarank
  * defrank
  * attrank
  * accrank
  * mevarank
* Damage Taken
  * physical
  * magical
  * breath
* Physical Resistance
  * slash_res
  * pierce_res
  * ranged_res
  * h2h_res (remove?)
  * impact_res
  * breath_res
* Elemental Resistance
  * fire_res
  * ice_res
  * wind_res
  * earth_res
  * lightning_res
  * water_res
  * light_res
  * dark_res
* Elemental Evasion
  * fire_eva
  * ice_eva
  * wind_eva
  * earth_eva
  * lightning_eva
  * water_eva
  * light_eva
  * dark_eva
* Status Effect Evasion
  * gravity_eva
  * bind_eva
  * stun_eva
  * silence_eva
  * paralyze_eva
  * darkblind_eva
  * lightblind_eva
  * slow_eva
  * poison_eva
  * elegy_eva
  * requiem_eva
  * lightsleep_eva
  * darksleep_eva
  * addle_eva
  * terror_eva
  * statdrain_eva
  * plague_eva