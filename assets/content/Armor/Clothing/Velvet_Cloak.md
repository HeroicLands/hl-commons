---
shortcode: vclk
name: {full: Velvet Cloak}
type: armorgear
description: "Soft plush velvet cloak; opulent garment for nobility and grandeur."
tags: []
data:
  kind: clothing
  icon: icon-lucasmscloak
  armorType: Cloak
  detailMaterial: Velvet
  material: Cloth
  weight: 1.7
  value: 125
  durability: 10
  craft: {skill: txtl, secondary: []}
  templatePriority: 0
  packFolder: clothing
hm3:
  system:
    value: 201
    weight: 6.6
    material: Cloth
    armorQuality: 0
    locations: [Upper Arm, Shoulder, Thorax, Abdomen, Hip]
    protection: {blunt: 1, edged: 1, piercing: 1, fire: 1}
    size: 6
sohl:
  system:
    material: Cloth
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
    protectionBase: {blunt: 0, edged: 1, piercing: 0, fire: 1}
    encumbrance: 0
    perceptionPenaltyBase: 0
---

Soft and plush, the Velvet Cloak exudes opulence and refinement. It's designed more for show than for hardcore weather protection, perfect for nobility and high-status individuals making a grand impression.
