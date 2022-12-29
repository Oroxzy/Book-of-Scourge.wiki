1. Add this table to your world database.
```sql
INSERT INTO `spell_immunity` (`name`, `entry`, `mechanic_immune_mask`) VALUES
    ('MECHANIC_CHARM', 1, 2),
    ('MECHANIC_DISORIENTED', 2, 4),
    ('MECHANIC_DISARM', 3, 8),
    ('MECHANIC_DISTRACT', 4, 16),
    ('MECHANIC_FEAR', 5, 32),
    ('MECHANIC_FUMBLE', 6, 64),
    ('MECHANIC_ROOT', 7, 128),
    ('MECHANIC_PACIFY', 8, 256),
    ('MECHANIC_SILENCE', 9, 512),
    ('MECHANIC_SLEEP', 10, 1024),
    ('MECHANIC_SNARE', 11, 2048),
    ('MECHANIC_STUN', 12, 4096),
    ('MECHANIC_FREEZE', 13, 8192),
    ('MECHANIC_KNOCKOUT', 14, 16384),
    ('MECHANIC_BLEED', 15, 32768),
    ('MECHANIC_BANDAGE', 16, 65536),
    ('MECHANIC_POLYMORPH', 17, 131072),
    ('MECHANIC_BANISH', 18, 262144),
    ('MECHANIC_SHIELD', 19, 524288),
    ('MECHANIC_SHACKLE', 20, 1048576),
    ('MECHANIC_MOUNT', 21, 2097152),
    ('MECHANIC_PERSUADE', 22, 4194304),
    ('MECHANIC_TURN', 23, 8388606),
    ('MECHANIC_HORROR', 24, 16777216),
    ('MECHANIC_INVULNERABILITY', 25, 33554432),
    ('MECHANIC_INTERRUPT', 26, 67108864),
    ('MECHANIC_DAZE', 27, 134217728),
    ('MECHANIC_DISCOVERY', 28, 268435456),
    ('MECHANIC_IMMUNE_SHIELD', 29, 536870912),
    ('MECHANIC_SAPPED', 30, 1073741824);
```

2. Select the desired sniff database in heidisql and use this query, which assumes that the table contains "creature_spell_immunity"
and your world database is called "mangos".
```sql
SELECT creature_spell_immunity.entry, creature_template.name, creature_spell_immunity.spell_id, spell_template.name, spell_immunity.name, spell_immunity.mechanic_immune_mask
FROM creature_spell_immunity
JOIN mangos.creature_template ON creature_spell_immunity.entry = creature_template.entry
JOIN mangos.spell_template ON creature_spell_immunity.spell_id = spell_template.entry
JOIN mangos.spell_immunity ON spell_template.mechanic = spell_immunity.entry
GROUP BY creature_spell_immunity.spell_id
```

3. The result:
![grafik](https://user-images.githubusercontent.com/357606/209946626-c87ab457-a9de-4955-ae70-73e6f0bf17bd.png)
