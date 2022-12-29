Use this query on your world database:
```sql
-- All Duplicated Objects
SELECT
    gameobject_template.name,
    gameobject.guid,
    gameobject.map,
    gameobject.position_x,
    gameobject.position_y,
    gameobject.position_z,
    gameobject.orientation,
    COUNT(gameobject.id) AS spawns,
    CONCAT('.go xyzo ', gameobject.position_x, ' ', gameobject.position_y, ' ', gameobject.position_z, ' ', gameobject.orientation, ' ', gameobject.map) Teleport_command
FROM gameobject
JOIN gameobject_template ON gameobject.id = gameobject_template.entry
LEFT JOIN pool_gameobject ON pool_gameobject.guid = gameobject.guid AND pool_gameobject.guid = 1
LEFT JOIN gameobject_scripts ON gameobject_scripts.id = gameobject.guid AND gameobject_scripts.id = 1
WHERE gameobject.guid != 1 and pool_gameobject.guid IS NULL AND gameobject.guid != 1 and gameobject_scripts.id IS NULL
GROUP BY
    gameobject.id,
    gameobject.map,
    gameobject.position_x,
    gameobject.position_y,
    gameobject.position_z,
    gameobject.orientation
HAVING COUNT(gameobject.id) > 1
ORDER BY spawns DESC
```
The result, including ingame world teleports to copy paste.

![grafik](https://user-images.githubusercontent.com/357606/209948345-d3031cd7-55d9-42da-aec0-9da2d2f0612d.png)
