#### Table of Contents
[Design Goals](#design-goals)  
[Content Structure](#content-structure)  
[Actions](#actions)  
[Battlefields](#battlefields)  
[Equipment](#equipment)  
[Items](#items)  
[Jobs](#jobs)  
[Monsters](#monsters)  
[Quests](#quests)  
[Regions](#regions)  
[Spells](#spells)  
[Status Effects](#status-effects)  
[Zones](#zones)  

# Design Goals
Our primary goal for content is to streamline the creation process. The secondary goal is to support easy sever customization while still being able to pull in current mimic. These goals will be achieved by following the proceeding methods:
* DRY (Don't Repeat Yourself) Scripts
* Hierarchical Script Loading
* Hot Reloading
* Client DAT parsing
* Solid content framework

# Content Structure

Content will be divided into official patches found [here](https://forum.square-enix.com/ffxi/threads/17021?_ga=2.38269797.795809315.1588960709-119648441.1585938086) and more recent updates [here](https://forum.square-enix.com/ffxi/forums/84-Version-Updates). Monthly patches should likely be grouped in some manner; however, this can be decided at a later date. Each patch will be loaded chronologically building on content in previous patches.

## Content directory layout

```
patch/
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

## Patch Metadata
Metadata pertaining to a patch will be located info.js which contains a date and description. The date is used to determine the load priority for patches.

## Content Loading
Content within each patch builds on the previous patches. One example would be the patch where Sozu Rogberry is changed to be a forced spawn from a ???. Inside this patch it would contain a script to add the corresponding ??? npc, another for the mob dropping the pop item, and one more to disable the placeholder monster from spawning as Sozu Rogberry.

In order to fully support building on previous content, most script data can easily be overwritten or expanded upon. Scripts with logic (functions) will have delegates that are stored on the entity and they will support preloading, postloading and overloading. This means that existing logic can be extended upon or completely overwritten. Overloading a function completely replaces the functionality whereas preloading runs the new function before all previous functions and similarly postloading occurs after.

## Filtering Content

Each server is going to want to customize which content they would like to have enabled. This can be done by providing ignore paths that are used while loading content. These ignore paths support wildcards allowing for entire patches to be ignored.

## Custom Content

Servers can provide custom content by supplying their own patch. This content will not conflict with any official mimic content but will be able to fully change whatever they choose to.

# Actions

This encompasses any action that can be performed by any entity including player abilities, weaponskills, and monster skills. Every action interface is identical allowing for any entity to use any action. Actions generally fall into a predefined type such as a weaponskill, damage, buff, or debuff and logic is provided for each of these. If an action does not fit into one of these predefined types then it can provide its own check and/or use functions.

## Properties
* id
* name
* animation
* animation time
* prepare time
* valid targets
* is area of effect
* type of area of affect
* primary skillchain
* secondary skillchain
* tertiary skillchain
* knockback
* range
* action type
* action check
* action use

# Battlefields
# Equipment
# Items
# Jobs

* id
* name
* spells
* abilities
* skills
* traits
* job points

# Monsters

Archetypes generally represent monster families but can be more. Archetypes can inherit from other archetypes. This supports monster families that change from expansion to expansion as well NMs that change aspects of the base family. All archetype properties can be overwritten in subarchetypes or on individual monsters.

## Properties
* job
* secondary job
* how jobs are used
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
  * nonelemental_res
* Elemental Evasion
  * fire_eva
  * ice_eva
  * wind_eva
  * earth_eva
  * lightning_eva
  * water_eva
  * light_eva
  * dark_eva
  * nonelemental_eva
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

# Regions

# Spells

Spells generally only have a few properties that need to be set. Spells generally fall into a type such as a damaging spell, buff, or debuff. These different spell types are supported out of the box and only require the properties needed for that type to be set. If a spell does not fit into one of these predefined types then it can provide its own check and/or cast functions.

## Properties
 * id
 * name
 * which jobs can use it
 * requirements to be able to use it (merit or addendum)
 * group (white, black, summoning, etc.)
 * element
 * which zones the spell can be used in (summoning magic cant be used in towns)
 * valid targets (who can be targeted with the spell self, allies, enemies)
 * skill (which magic skill is it associated with)
 * mp cost
 * cast time
 * recast time
 * message
 * magic burst message
 * animation
 * animationTime?
 * is area of effect spell
 * base?
 * multiplier?
 * generated CE
 * generated VE
 * range
 * spell type
 * special params for each spell type
 * spell check function
 * spell cast function

# Status Effects
# Zones