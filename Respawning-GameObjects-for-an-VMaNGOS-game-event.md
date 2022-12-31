There is a very simple way to perform a complete respawn for an existing game event.
Let's assume you have a massparse db and a vmangos world db. Of course the same procedure is possible for creatures.
You can find all massparse sql files here:
[https://github.com/WowSniffParses/MassParses](https://github.com/WowSniffParses/MassParses)

<img src="https://user-images.githubusercontent.com/357606/209664876-1bb9bfab-b25b-469c-9759-ced96bd3adf3.png" width=25%>

## 
Every GameObject yet in the vmangos world database used by Hallow's End (event 12):

```sql
SET @GAME_EVENT = 12;
SELECT
    gameobject.id,
    gameobject_template.name AS gobj_name,
    area_template.name AS zone_name,
    gameobject.map,
    gameobject.position_x,
    gameobject.position_y,
    gameobject.position_z,
    gameobject.orientation
FROM gameobject
JOIN gameobject_template ON gameobject.id = gameobject_template.entry
JOIN mangos.area_template ON gameobject.zone_id = area_template.entry
WHERE id IN (
    SELECT mangos.gameobject.id
    FROM mangos.game_event_gameobject
    JOIN mangos.gameobject ON mangos.gameobject.guid = mangos.game_event_gameobject.guid
    WHERE mangos.game_event_gameobject.event = @GAME_EVENT
    GROUP BY mangos.gameobject.id
)
GROUP BY gameobject.id, gameobject.map, gameobject.position_x, gameobject.position_y, gameobject.position_z, gameobject.orientation
ORDER BY gameobject.zone_id, gameobject.id
```

If you instead want a complete respawn as sql file use the following query.
```sql
SET @GAME_EVENT = 12;
SELECT CONCAT('INSERT INTO `gameobject` (`guid`, `id`, `map`, `position_x`, `position_y`, `position_z`, `orientation`, `rotation0`, `rotation1`, `rotation2`, `rotation3`, `spawntimesecsmin`, `spawntimesecsmax`, `animprogress`, `state`, `spawn_flags`, `visibility_mod`, `patch_min`, `patch_max`) VALUES (@GOBJ_EVENT_GUID+', ROW_NUMBER() OVER(ORDER BY gameobject.zone_id, gameobject.id), ', ', gameobject.id, ', ', gameobject.map, ', ',gameobject.position_x, ', ', gameobject.position_y, ', ', gameobject.position_z, ', ',gameobject.orientation, ', ', gameobject.rotation0, ', ', gameobject.rotation1, ', ',gameobject.rotation2, ', ',gameobject.rotation3, ', 120, 120, 100, ',gameobject.state, ', 0, 0, @PATCH_MIN, @PATCH_MAX); -- ', gameobject_template.name, ' in ', area_template.name, '.') gameobject_insert
FROM gameobject
JOIN gameobject_template ON gameobject.id = gameobject_template.entry
JOIN mangos.area_template ON gameobject.zone_id = area_template.entry
WHERE id IN (
    SELECT mangos.gameobject.id
    FROM mangos.game_event_gameobject
    JOIN mangos.gameobject ON mangos.gameobject.guid = mangos.game_event_gameobject.guid
    WHERE mangos.game_event_gameobject.event = @GAME_EVENT
    GROUP BY mangos.gameobject.id
)
GROUP BY gameobject.id, gameobject.map, gameobject.position_x, gameobject.position_y, gameobject.position_z, gameobject.orientation
ORDER BY gameobject.zone_id, gameobject.id
INTO OUTFILE 'C:/Users/Public/hallows_end_gobjects.sql'
```

You'll get this file in result which you can import with heidisql for example:

![grafik](https://user-images.githubusercontent.com/357606/209665425-6cfc3c89-a81b-4b5e-b3b5-85ef3ef16a88.png)

But be careful, maybe there are several tables, in which some gameobjects guids are involved:
* conditions
* creature_ai_scripts
* generic_scripts
* pool_gameobject
* gameobject_scripts
* creature_movement_scripts
* gossip_scripts
* quest_start_scripts
* quest_end_scripts

For example search for a GameObject guid used by Hallow's End in generic_scripts:

```sql
SET @GAME_EVENT = 12;
SELECT
    generic_scripts.id,
    gameobject.guid,
    generic_scripts.datalong,
    generic_scripts.datalong2,
    generic_scripts.datalong3,
    generic_scripts.datalong4,
    generic_scripts.target_param1,
    generic_scripts.target_param2,
    generic_scripts.target_type
FROM gameobject
JOIN generic_scripts ON
    gameobject.guid = generic_scripts.datalong OR
    gameobject.guid = generic_scripts.datalong2 OR
    gameobject.guid = generic_scripts.datalong3 OR
    gameobject.guid = generic_scripts.datalong4 OR
    gameobject.guid = generic_scripts.target_param1 OR
    gameobject.guid = generic_scripts.target_param2
WHERE gameobject.guid IN (
    SELECT guid
    FROM game_event_gameobject
    WHERE game_event_gameobject.event = @GAME_EVENT
)
```
As for creatures you should also check the npc_gossip table to make sure there are not any guids involved.

```sql
SET @GAME_EVENT = 2;
SELECT
    npc_gossip.textid AS npc_gossip_textid,
    gossip_menu.entry AS gossip_menu_entry,
    creature.guid AS creature_guid,
    creature.id AS creature_entry,
    creature_template.name,
    creature.map,
    creature.position_x,
    creature.position_y,
    creature.position_z,
    npc_text.BroadcastTextID0,
    npc_text.BroadcastTextID1,
    npc_text.BroadcastTextID2,
    npc_text.BroadcastTextID3,
    npc_text.BroadcastTextID4,
    npc_text.BroadcastTextID5,
    npc_text.BroadcastTextID6,
    npc_text.BroadcastTextID7,
    IF ( (npc_text.BroadcastTextID0 > 0), (SELECT male_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID0), 0) AS Broadcast_male_text0,
    IF ( (npc_text.BroadcastTextID0 > 0), (SELECT female_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID0), 0) AS Broadcast_female_text0,
    IF ( (npc_text.BroadcastTextID1 > 0), (SELECT male_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID1), 0) AS Broadcast_male_text1,
    IF ( (npc_text.BroadcastTextID1 > 0), (SELECT female_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID1), 0) AS Broadcast_female_text0,
    IF ( (npc_text.BroadcastTextID2 > 0), (SELECT male_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID2), 0) AS Broadcast_male_text2,
    IF ( (npc_text.BroadcastTextID2 > 0), (SELECT female_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID2), 0) AS Broadcast_female_text0,
    IF ( (npc_text.BroadcastTextID3 > 0), (SELECT male_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID3), 0) AS Broadcast_male_text3,
    IF ( (npc_text.BroadcastTextID3 > 0), (SELECT female_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID3), 0) AS Broadcast_female_text0,
    IF ( (npc_text.BroadcastTextID4 > 0), (SELECT male_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID4), 0) AS Broadcast_male_text4,
    IF ( (npc_text.BroadcastTextID4 > 0), (SELECT female_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID4), 0) AS Broadcast_female_text0,
    IF ( (npc_text.BroadcastTextID5 > 0), (SELECT male_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID5), 0) AS Broadcast_male_text5,
    IF ( (npc_text.BroadcastTextID5 > 0), (SELECT female_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID5), 0) AS Broadcast_female_text0,
    IF ( (npc_text.BroadcastTextID6 > 0), (SELECT male_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID6), 0) AS Broadcast_male_text6,
    IF ( (npc_text.BroadcastTextID6 > 0), (SELECT female_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID6), 0) AS Broadcast_female_text0,
    IF ( (npc_text.BroadcastTextID7 > 0), (SELECT male_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID7), 0) AS Broadcast_male_text7,
    IF ( (npc_text.BroadcastTextID7 > 0), (SELECT female_text FROM broadcast_text WHERE entry = npc_text.BroadcastTextID7), 0) AS Broadcast_female_text0
FROM creature
JOIN npc_gossip ON creature.guid = npc_gossip.npc_guid
JOIN npc_text ON npc_gossip.textid = npc_text.id
JOIN gossip_menu ON npc_gossip.textid = gossip_menu.text_id
JOIN creature_template ON creature_template.entry = creature.id
WHERE creature.guid IN (
    SELECT guid
    FROM game_event_creature
    WHERE game_event_creature.event = @GAME_EVENT
)
```