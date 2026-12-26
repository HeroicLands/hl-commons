---
shortcode: arwstd
name: {full: Standard Arrow}
type: projectilegear
subType: arrow
description: "Ash or birch shaft, goose-feather fletching; workaday deer or skirmish arrow."
tags: []
data:
  kind: projectile
  icon: icon-lorcbroadheadarrow
  weight: 0.125
  value: 1
  quality: 0
  durability: 10
  craft: {skill: fltch, secondary: [wood, mtlc]}
  templatePriority: 0
  packFolder: projectiles
hm3:
  system:
    value: 1.25
    weight: 0.2
    assocSkill: Bow
    weaponQuality: 10
    weaponAspect: Piercing
    attackModifier: 0
    range: {short: 125, medium: 250, long: 500, extreme: 1000}
    impact: {short: 8, medium: 7, long: 6, extreme: 5}
sohl:
  traits: {ARvalue: 4, bleed: false}
  system: {impactBase: {die: 12, modifier: -1, aspect: piercing}}
---

A workaday arrow of ash or birch, fletched with three trimmed goose feathers bound in sinew and pitch, and tipped with a small socketed iron head suitable for deer, game, or a skirmish at middling range. Archers, scouts, and militia keep quivers of these for common work; a fletcher can turn out a bundle in a morning, and a careful shooter will draw a shaft from the carcass and refletch it for another day's shooting.
