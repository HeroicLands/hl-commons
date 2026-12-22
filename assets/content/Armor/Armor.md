---
shortcode: armorgear
name: {full: Armor}
type: doc
subType: reference
description: "Every piece of armor and clothing, grouped by what it is made of, from padded and leather armor to mail and plate."
---

<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->

Armor is what a person wears, and the notes keep two shelves of it together: protective gear and ordinary clothing. Each piece is a note of its own, such as the Quilted Monsoon Coat, a waxed quilted cotton coat worn on coastal patrol duty. Armor is grouped below by what it is made of: cloth, leather, padded and quilted work, ring, scale, mail and plate.

Clothing follows the same grouping by cloth or leather: tunics, cloaks, robes, trousers, caps and the rest of what is worn day to day.

## Armor {#armor}

```sql {section-level=3}
SELECT coalesce(data.material, 'Other') AS _section,
       address.slug           AS _ref,
       name.full              AS "Name",
       data.value             AS "Base value",
       data.weight            AS "Weight",
       description            AS "Description"
FROM notes
WHERE type = 'armorgear'
  AND documents IS NULL
  AND data.kind IS DISTINCT FROM 'clothing'
  AND NOT list_contains(coalesce(tags, []), 'gm')
ORDER BY _section COLLATE NOACCENT.NOCASE, name.full COLLATE NOACCENT.NOCASE
```

## Clothing {#clothing}

```sql {section-level=3}
SELECT coalesce(data.material, 'Other') AS _section,
       address.slug           AS _ref,
       name.full              AS "Name",
       data.value             AS "Base value",
       data.weight            AS "Weight",
       description            AS "Description"
FROM notes
WHERE type = 'armorgear'
  AND data.kind = 'clothing'
  AND NOT list_contains(coalesce(tags, []), 'gm')
ORDER BY _section COLLATE NOACCENT.NOCASE, name.full COLLATE NOACCENT.NOCASE
```
