Sometimes you want to add some Creatures or GameObjects to your World Database. Instead of just adding new GUIDs to the table you should check if there are some gaps between existing GUIDs already. This Query takes quiet some time but its returns a very nice list of GUID gaps.

### Creatures
```sql
-- Find creature Guid gaps
SET @MIN_GAP_SIZE_BETWEEN = 300;
SELECT a AS guid, b AS next_guid, (b - a) -1 AS missing_inbetween
FROM
(
    SELECT a1.guid AS a , MIN(a2.guid) AS b
    FROM creature AS a1
    LEFT JOIN creature AS a2 ON a2.guid > a1.guid
    WHERE a1.guid <= (select max(guid) from creature)
    GROUP BY a1.guid
) AS tab

WHERE
b > a + @MIN_GAP_SIZE_BETWEEN
```

`SET @MIN_GAP_SIZE_BETWEEN = 300;`

Sets the minimum size of the gap to 300.

For example that means: If there is a gap of 299 between 69444 and 69743 it would ignore it and show only gaps with the size of 300 or more.

### GameObjects

```sql
-- Find gameobject Guid gaps
SET @MIN_GAP_SIZE_BETWEEN = 300;
SELECT a AS guid, b AS next_guid, (b - a) -1 AS missing_inbetween
FROM
(
    SELECT a1.guid AS a , MIN(a2.guid) AS b
    FROM gameobject AS a1
    LEFT JOIN gameobject AS a2 ON a2.guid > a1.guid
    WHERE a1.guid <= (select max(guid) from gameobject)
    GROUP BY a1.guid
) AS tab

WHERE
b > a + @MIN_GAP_SIZE_BETWEEN
```
### The Result
![grafik](https://user-images.githubusercontent.com/357606/205661241-5ea76899-9840-4769-bada-077303e8e47f.png)
