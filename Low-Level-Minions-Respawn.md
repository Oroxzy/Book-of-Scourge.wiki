
### Low Level Minions Respawn:

Small guidance how i did the scourge invasion event low level minion respawn outside from the cities.

![WoWScrnShot_120422_124644](https://user-images.githubusercontent.com/357606/205488599-c3c43a49-8441-4ff4-af8b-168b248ad453.jpg)

## 1. Requirements
* [HeidiSQL](https://www.heidisql.com/download.php)
* [Notepad++](https://notepad-plus-plus.org/downloads/)
* [WowPacketParser](https://github.com/ratkosrb/WowPacketParser)
* [Ymir (Current Sniffer for Classic)](https://github.com/TrinityCore/ymir/releases)

The knowledge how to sniff and parse sniffs to an sql file. If you already have some experience with heidisql would be useful.

## 2. Working with the gathered data
In my case everything is in the database "scourge_low_level_minions". My VMaNGOS world database is "mangos".
That means we can use the following query on "scourge_low_level_minions".
```sql
-- Create a Low Level Minions Respawn View
CREATE VIEW Minions AS
SELECT
    creature_create2_time.unixtimems,
    creature.id,
    creature_template.name,
    creature.map,
    creature.zone_id,
    area_template.name AS areaname,
    creature.position_x,
    creature.position_y,
    creature.position_z,
    creature.orientation,
    ROW_NUMBER() OVER(ORDER BY creature.zone_id, creature_create2_time.unixtimems, creature.position_x, creature.position_y) AS guid
FROM creature
JOIN creature_create2_time ON creature.guid = creature_create2_time.guid
JOIN mangos.creature_template ON creature_template.entry = creature.id
JOIN mangos.area_template ON creature.zone_id = area_template.entry
WHERE id IN (
    16438,  -- Skeletal Trooper
    16437,  -- Spectral Spirit
    16422,  -- Skeletal Soldier
    16423   -- Spectral Apparition
)
GROUP BY creature.map, creature.position_x, creature.position_y, creature.position_z
ORDER BY creature.zone_id, creature_create2_time.unixtimems, creature.position_x, creature.position_y
```
This will create a new table View "minions" in your database. Very well sorted and grouped so you will get no duplicates.
As you can see i use the VMaNGOS world database to get NPC names and Area names too, so if you're VMaNGOS world database is not called "mangos"
you have to change it in the query or remove it.

![grafik](https://user-images.githubusercontent.com/357606/205441798-7393654b-bf97-47b4-8835-d374b1505d2f.png)

Now we can work from this table to create an importable .sql files for VMaNGOS.
```sql
SET @SPAWNTIME_MIN = 300;
SET @SPAWNTIME_MAX = 670;
SET @WANDER_DISTANCE = 5;
SET @MOVEMENT_TYPE = 1;
SET @PATCH_MIN = 9;
SET @PATCH_MAX = 10;

-- Create a Low Level Minions Respawn File
SELECT CONCAT('INSERT INTO `creature` (`guid`, `id`, `id2`, `id3`, `id4`, `map`, `position_x`, `position_y`, `position_z`, `orientation`, `spawntimesecsmin`, `spawntimesecsmax`, `wander_distance`, `health_percent`, `mana_percent`, `movement_type`, `spawn_flags`, `visibility_mod`, `patch_min`, `patch_max`) VALUES (@NPC_LOW_LEVEL_MINION_GUID+', Minions.guid, ', ', Minions.id, ', 0, 0, 0, ', Minions.map, ', ',Minions.position_x, ', ', Minions.position_y, ', ', Minions.position_z, ', ', Minions.orientation, ', ', @SPAWNTIME_MIN, ', ', @SPAWNTIME_MAX, ', ', @WANDER_DISTANCE, ', 100, 100, ', @MOVEMENT_TYPE, ', 0, 0, ', @PATCH_MIN, ', ', @PATCH_MAX, '); -- ', Minions.name, ' in ', Minions.areaname) creature_insert
FROM Minions
ORDER BY Minions.guid
INTO OUTFILE 'C:/Users/Public/low_level_minions_respawn.sql'
```
You will find the file under C:\Users\Public\low_level_minions_respawn.sql.
Since we have the names from the world database we use them as comments for each line.

![grafik](https://user-images.githubusercontent.com/357606/205442039-1de94818-0428-40ad-98e9-e13822d950a2.png)

Because these mobs respawn in groups at the same time we add them to creature_groups with the flag "respawn together".

![grafik](https://user-images.githubusercontent.com/357606/205442560-badeb19f-2a94-486b-b1a2-dd94a900fd98.png)

We use the spawn time "unixtimems" column to partition the groups from each other.
```sql
-- create groups for low level minions since they spawn in groups
SELECT CONCAT('INSERT INTO `creature_groups` (`leader_guid`, `member_guid`, `dist`, `angle`, `flags`) VALUES (@NPC_MOUTH_OF_KELTHUZAD_GUID+', MIN(Minions.guid) OVER(PARTITION BY Minions.unixtimems), ', @NPC_LOW_LEVEL_MINION_GUID+', Minions.guid, ', 0, 0, 8);') creature_insert
FROM Minions
ORDER BY Minions.guid
INTO OUTFILE 'C:/Users/Public/low_level_minions_groups.sql'
```
Here we add always the lowest GUID from all npcs with the same spawn time "unixtimems" from table "minions" to the leader of the group.

![grafik](https://user-images.githubusercontent.com/357606/205442751-b8cf2b29-7369-47e8-95ca-e79a82cd5995.png)

That's it. Easy mode.

