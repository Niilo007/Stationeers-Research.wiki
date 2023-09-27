* [Home](../wiki)
* [Autominers](../wiki#Autominers)
  * [Kit (Deep Miner)](../wiki/Autominers#kit-deep-miner)
    * [Structure (Deep Miner)](../wiki/Autominers#structure-deep-miner)
  * [Kit (Autominer Small)](../wiki/Autominers#kit-autominer-small)
    * [Structure (Autominer Small)](,,/wiki/Autominers#structure-autominer-small)
  * [Kit (OGRE)](../wiki/Autominers#kit-ogre)
    * [Structure (OGRE)](../wiki/Autominers#structure-ogre)

--------------------------------------------------------------------------------------------------------------------------------------------

# Autominers

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Deep Miner)

> Creates [Structure (Deep Miner)](#Structure-Deep-Miner) which can drill through the terrain into bedrock to mine [Dirty Ore]().

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Deep Miner)

> Drills through terrain until it hits bedrock. Once inside bedrock [Dirty Ore]() is produced roughly every 90s.

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (Autominer Small)

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (Autominer Small)

> The [Recurso](../wiki/Factions#recurso-espaciais) SquareDig autominer is a structure that when built will mine a vertical 2x2 shaft until it hits bedrock. The autominer can be connected to a chute system, and is controllable by a logic network. Note that the autominer outputs more [ore](../wiki/ores#ores) than a conventional [Mining Drill](../wiki/Tools#Mining-Drills) over the same area.

------------------------------------------------------------------------------------------------------------------------------------------------

## Kit (OGRE)

> Creates a [OGRE](#Structure-OGRE).

------------------------------------------------------------------------------------------------------------------------------------------------

### Structure (OGRE)

> The [Recurso](../wiki/Factions#recurso-espaciais) OGRE (Orthogonal Ground Rotating Excavator) is a base structure with attached mining vehicle, which will mine a horizontal shaft up to X meters long. When full, the mining vehicle will return to the base to empty itself, before returning to dig. If it encounters empty space, it will also return to base and await instruction. The unit will return if deactivated.
>      
> The OGRE can be connected to a chute system, and is controllable by a logic network. Note that the OGRE outputs more [ore](../wiki/ores#ores) than a conventional [Mining Drill](../wiki/Tools#Mining-Drills) over the same area, due to more efficient processing.
>
> **MODES**
>
> Idle - 0
> Mining - 1
> Returning - 2
> DepostingOre - 3
> Finished - 4

------------------------------------------------------------------------------------------------------------------------------------------------