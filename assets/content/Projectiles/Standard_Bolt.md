---
shortcode: bltstd
name: {full: Standard Bolt}
type: projectilegear
subType: bolt
description: "Stout hardwood quarrel, simple iron head; cheap volley fire against unarmoured."
tags: []
data:
  kind: projectile
  icon: icon-lorcbroadheadarrow
  weight: 0.125
  value: 1.25
  quality: 0
  durability: 10
  craft: {skill: fltch, secondary: [wood, mtlc]}
  templatePriority: 0
  packFolder: projectiles
hm3:
  system:
    weight: 0.2
    assocSkill: Crossbow
    weaponQuality: 10
    weaponAspect: Piercing
    attackModifier: 0
    range: {short: 100, medium: 200, long: 400, extreme: 800}
    impact: {short: 8, medium: 7, long: 6, extreme: 5}
sohl:
  traits: {ARvalue: 4, bleed: false}
  system: {impactBase: {die: 12, modifier: -1, aspect: piercing}}
---

A short, stout crossbow quarrel of seasoned hardwood, trimmed to the weapon's channel and fitted with a simple iron head and two thin leather or boiled-wood vanes glued near the nock. Crossbowmen of every stripe — town watch, convoy guard, mercenary — draw these by the dozen from a belt-quiver, since the bolt is cheaper to make than an arrow and simpler to stack for volley fire against unarmoured foes.
