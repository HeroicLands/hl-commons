---
shortcode: miscgear
name: {full: Miscellaneous Gear}
type: doc
subType: reference
description: "Everyday equipment and sundry goods, grouped by kind of gear."
---

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

Miscellaneous gear is everything a person owns that is not a weapon, a piece of armor, a projectile, a container or a concoction. The notes shelve it by kind of equipment: cooking gear, lighting, food, tack, instruments, scribe's tools, religious items and jewelry, with cloth and dye, furniture, stone and natural goods besides. The spirits shelf holds ale, beer, cider, mead, wine and brandy. Each item is a note of its own.

## Gear by kind {#by-kind}

```sql {section-level=3}
SELECT upper(left(data.category, 1)) || substr(data.category, 2)
                              AS _section,
       address.slug           AS _ref,
       name.full              AS "Name",
       data.value             AS "Base value",
       data.weight            AS "Weight",
       description            AS "Description"
FROM notes
WHERE type = 'miscgear'
  AND data.category IS NOT NULL
  AND NOT list_contains(coalesce(tags, []), 'gm')
ORDER BY _section COLLATE NOACCENT.NOCASE, name.full COLLATE NOACCENT.NOCASE
```
