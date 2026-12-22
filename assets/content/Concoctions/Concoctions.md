---
shortcode: concoctiongear
name: {full: Concoctions}
type: doc
subType: reference
description: "Every simple and potion, grouped by kind and strength, with the remedies and poisons they answer to."
---

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

Concoctions are the prepared draughts and brews that a character can carry and use. They fall into two kinds: simples and potions. Simples include washes, plasters, poultices and poisons. Potions come in three strengths, mild, strong and great.

Many concoction notes say how the concoction is made, what it does and where it is lawful.

## Poisons and the afflictions they cause {#afflictions}

Some concoctions are poisons, and the note names the affliction that follows. Afflictions lists every disease, curse, poison and toxin.

## Simples {#simples}

```sql {allow-empty=true}
SELECT
       address.slug           AS _ref,
       name.full              AS "Name",
       data.value             AS "Base value",
       data.weight            AS "Weight",
       description            AS "Description"
FROM notes
WHERE type = 'concoctiongear'
  AND data.kind = 'simples'
  AND NOT list_contains(coalesce(tags, []), 'gm')
ORDER BY name.full COLLATE NOACCENT.NOCASE
```

## Potions {#potions}

Potions are filed by strength.

```sql {allow-empty=true section-level=3}
SELECT CASE data.packFolder
         WHEN 'commons-none-folder-mild'   THEN 'Mild potions'
         WHEN 'commons-none-folder-strong' THEN 'Strong potions'
         WHEN 'commons-none-folder-great'  THEN 'Great potions'
         ELSE 'Other potions'
       END                    AS _section,
       address.slug           AS _ref,
       name.full              AS "Name",
       data.value             AS "Base value",
       data.weight            AS "Weight",
       description            AS "Description"
FROM notes
WHERE type = 'concoctiongear'
  AND documents IS NULL
  AND data.kind IS DISTINCT FROM 'simples'
  AND data.kind IS DISTINCT FROM 'elixir'
  AND NOT list_contains(coalesce(tags, []), 'gm')
ORDER BY CASE data.packFolder
           WHEN 'commons-none-folder-mild'   THEN 1
           WHEN 'commons-none-folder-strong' THEN 2
           WHEN 'commons-none-folder-great'  THEN 3
           ELSE 4
         END,
         name.full COLLATE NOACCENT.NOCASE
```
