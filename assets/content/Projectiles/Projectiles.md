---
shortcode: projectilegear
name: {full: Projectiles}
type: doc
subType: reference
description: "Every arrow, bolt, bullet and dart, grouped by kind."
---

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

Projectiles are what a ranged weapon looses: arrows, bolts, stones, bullets and darts. Each is a note of its own, named for its weight and its head, such as the Heavy Broad Arrow with its wide flanged barbs, the Light Bodkin Bolt that pierces light mail, or the Siege Stone, a dressed round shot for an engine. The tables below group them by kind.

The bows, crossbows, slings, blowguns and siege engines that loose them are listed under Weapons.

## Every projectile {#every-projectile}

```sql {section-level=3}
SELECT CASE subType
         WHEN 'arrow'  THEN 'Arrows'
         WHEN 'bolt'   THEN 'Bolts'
         WHEN 'bullet' THEN 'Bullets'
         WHEN 'dart'   THEN 'Darts'
         ELSE 'Other projectiles'
       END                    AS _section,
       address.slug           AS _ref,
       name.full              AS "Name",
       data.value             AS "Base value",
       data.weight            AS "Weight",
       description            AS "Description"
FROM notes
WHERE type = 'projectilegear' AND NOT list_contains(coalesce(tags, []), 'gm')
  AND documents IS NULL
ORDER BY _section, name.full COLLATE NOCASE
```
