### Recreating the event for VMaNGOS

GameEvent 17 adds all Quest NPCs and GameObjects for Cities and Light's Hope Chapel to the Map.
It also spawns the City attack NPCs and Bosses in Dungeons.

```cpp
    GAME_EVENT_SCOURGE_INVASION                         = 17,
```

It also summons the NPC "Mouth of Kel'thuzad" in every invasion Zone.
This NPC controls and handles the attacked zones. He contains the only Hardcoded Script beside some Gossips and Qest stuff.
Each Invasion Zone has a seperated GameEvent:

```cpp
    GAME_EVENT_SCOURGE_INVASION_WINTERSPRING            = 90,
    GAME_EVENT_SCOURGE_INVASION_TANARIS                 = 91,
    GAME_EVENT_SCOURGE_INVASION_AZSHARA                 = 92,
    GAME_EVENT_SCOURGE_INVASION_BLASTED_LANDS           = 93,
    GAME_EVENT_SCOURGE_INVASION_EASTERN_PLAGUELANDS     = 94,
    GAME_EVENT_SCOURGE_INVASION_BURNING_STEPPES         = 95,
```

Every event spawns the NPCs and GameObjects in their zone.

If all Necropolises in the Zone are destroyed, the Mouth of Kel'thuzad NPC stops the Game Event at his defeated zone and has a configurable timer to start it again at some point.