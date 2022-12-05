Sometimes you want to add some Creatures or GameObjects to your World Database. Instead of just adding new GUIDe to the table you should check if there are some gaps between existing GUIDes already.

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