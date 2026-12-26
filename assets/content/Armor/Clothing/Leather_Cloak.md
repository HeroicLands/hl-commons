---
shortcode: ltcloak
name: {full: Leather Cloak}
type: armorgear
description: "Rugged leather outer garment protecting against wind and light rain."
tags: []
data:
  kind: clothing
  icon: icon-lucasmscloak
  armorType: Cloak
  detailMaterial: Leather
  material: Leather
  weight: 3.5
  value: 280
  durability: 9
  craft: {skill: hide, secondary: []}
  templatePriority: 0
  packFolder: clothing
hm3:
  system:
    value: 134
    weight: 9
    material: Leather
    armorQuality: 0
    locations: [Upper Arm, Shoulder, Thorax, Abdomen, Hip]
    protection: {blunt: 2, edged: 4, piercing: 3, fire: 3}
    size: 6
sohl:
  system:
    material: Leather
    locations:
      flexible:
        - lshldloc
        - rshldloc
        - thrxloc
        - abdmnloc
        - plvisloc
        - lthghloc
        - rthghloc
        - lkneeloc
        - rkneeloc
        - lcalfloc
        - rcalfloc
      rigid: []
      facing:
        - {location: thrxloc, side: back}
        - {location: abdmnloc, side: back}
        - {location: plvisloc, side: back}
        - {location: lthghloc, side: back}
        - {location: rthghloc, side: back}
        - {location: lkneeloc, side: back}
        - {location: rkneeloc, side: back}
        - {location: lcalfloc, side: back}
        - {location: rcalfloc, side: back}
    protectionBase: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    encumbrance: 0
    perceptionPenaltyBase: 0
---

The Leather Cloak combines rugged style with practical protection against wind and light rain. This cloak is perfect for adventurers and travelers who need an outer garment that can withstand the elements.
