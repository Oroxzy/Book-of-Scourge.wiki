There is a very simple way to perform a complete respawn for an existing game event like .
Let's assume you have a massparse db and a vmangos world db.

![grafik](https://user-images.githubusercontent.com/357606/209664876-1bb9bfab-b25b-469c-9759-ced96bd3adf3.png)


You can find all massparse sql files here:
[https://github.com/WowSniffParses/MassParses](https://github.com/WowSniffParses/MassParses)

Use the following query to get a full respawn for every GameObject yet in the vmangos world database used by Hallow's End (event 12).

```sql
SELECT CONCAT('INSERT INTO `gameobject` (`guid`, `id`, `map`, `position_x`, `position_y`, `position_z`, `orientation`, `rotation0`, `rotation1`, `rotation2`, `rotation3`, `spawntimesecsmin`, `spawntimesecsmax`, `animprogress`, `state`, `spawn_flags`, `visibility_mod`, `patch_min`, `patch_max`) VALUES (@GOBJ_EVENT_GUID+', ROW_NUMBER() OVER(ORDER BY gameobject.zone_id, gameobject.id), ', ', gameobject.id, ', ', gameobject.map, ', ',gameobject.position_x, ', ', gameobject.position_y, ', ', gameobject.position_z, ', ',gameobject.orientation, ', ', gameobject.rotation0, ', ', gameobject.rotation1, ', ',gameobject.rotation2, ', ',gameobject.rotation3, ', 120, 120, 100, ',gameobject.state, ', 0, 0, @PATCH_MIN, @PATCH_MAX); -- ', gameobject_template.name, ' in ', area_template.name, '.') gameobject_insert
FROM gameobject
JOIN gameobject_template ON gameobject.id = gameobject_template.entry
JOIN mangos.area_template ON gameobject.zone_id = area_template.entry
WHERE id IN (
    SELECT mangos.gameobject.id
    FROM mangos.game_event_gameobject
    JOIN mangos.gameobject ON mangos.gameobject.guid = mangos.game_event_gameobject.guid
    WHERE mangos.game_event_gameobject.event = 12
    GROUP BY mangos.gameobject.id
)
GROUP BY gameobject.id, gameobject.map, gameobject.position_x, gameobject.position_y, gameobject.position_z, gameobject.orientation
ORDER BY gameobject.zone_id, gameobject.id
INTO OUTFILE 'C:/Users/Public/hallows_end_gobjects.sql'
```

You'll get this file in result which you can import with heidisql for example:

![grafik](https://user-images.githubusercontent.com/357606/209665425-6cfc3c89-a81b-4b5e-b3b5-85ef3ef16a88.png)
