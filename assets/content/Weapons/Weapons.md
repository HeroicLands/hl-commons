---
shortcode: weapongear
name: {full: Weapons}
type: doc
subType: reference
description: "Every weapon, grouped by kind of arm, from swords and axes to bows, thrown weapons and siege engines."
---

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

Weapons are the arms used in combat. Each weapon is a note of its own, from swords such as the Wakizashi to thrown weapons such as the Bolas, Boomerang and Chakram. The tables below group them by kind of arm: the blades, the hafted and polearm weapons, the bows and crossbows, the thrown and flung weapons, and the shields and siege engines that the same catalog files with them.

## Every weapon {#every-weapon}

```sql {section-level=3}
SELECT data.category          AS _section,
       address.slug           AS _ref,
       name.full              AS "Name",
       data.value             AS "Base value",
       data.weight            AS "Weight",
       description            AS "Description"
FROM notes
WHERE type = 'weapongear' AND NOT list_contains(coalesce(tags, []), 'gm')
  AND documents IS NULL
ORDER BY data.category COLLATE NOCASE, name.full COLLATE NOCASE
```
