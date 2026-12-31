# hl-commons

## 0.0.5

Update package-build to 25.13.34.

Update package-build to 25.13.35.

Update the file headers to 2027.

## 0.0.4

**Content and notes**

- Miscellaneous gear and containers that lacked a HârnMaster 3 or Song of Heroic Lands block now carry an empty one, so both systems create the item with its default values.

## 0.0.3

**Content and notes**

- Authors find the boiled-leather armor and its crafting notes under the name Courbuli.
- The generic characters' HârnMaster 3 actors carry their thirteen abilities and their movement where HârnMaster 3 reads them.
- Gear that matches a HârnMaster 3 catalogue item carries its HM3 statistics, so an HM3 world gets the catalogue's prices, weights, protection and weapon values.
- Authors find the Game-Icons the notes name shipped with the module, so they show in an HM3 world as well as a SoHL one.
- Authors find Mithral among the jewelry and the Falcastra polearm named Bill, and no longer find the Reksini whip or the Tabûri dagger, which are Hârn weapons that move to hl-harn.

**Characters**

- Over two thousand generic characters are added: guards, clergy, mages, nobles, guilded and unguilded folk, and serfs. Each has a HârnMaster 3 actor and a Song of Heroic Lands actor, in the new `actors-hm3` and `actors-sohl` packs.
- A Basic Folk character template is added.

**Skills**

- Nine deity skills are added for HârnMaster 3: Pyron, Venusia, Fabricus, Honoria, Necrion, Noctis, Terrena, Tempestor and Somniar.
- Seven school skills are added for HârnMaster 3: Fire, Water, Metal, Air, Earth, Psyche and Aether.

## 0.0.2

The module adds the 16 attributes and 77 skills of Song of Heroic Lands 0.8.12, with their folders.

The links in the craft skills to Song of Heroic Lands rule documents are plain text.

Items use the new Song of Heroic Lands icon names.

**Items**

- Eight generic mystical abilities are added: Alchemy, Astrology, Fate, Runecraft, Tarotry, Spirit, Summoning and Trance. Their addresses are `mysticalability-alch`, `mysticalability-astr`, `mysticalability-fate`, `mysticalability-runecft`, `mysticalability-tarot`, `mysticalability-sprt`, `mysticalability-summ` and `mysticalability-trnc`.
- A Mystical Abilities folder holds them.
- The Orelene gear note has the shortcode `orelene` in place of the leftover `mithral`, so its address is `miscgear-orelene`.

## 0.0.1

Icon files now build from the art v0.1.7 archive, which includes the vendored Game-Icons set.

The polearm icon now comes from the art archive instead of a local copy.

Scaffold the package: package config, the sohl and hm3 system declarations, item packs for each system, a journal pack, and a sample item.

The package holds the generic shared items: afflictions, armor, concoction ingredients, containers, miscellaneous gear, projectiles, weapons and trauma, each with its Song of Heroic Lands statistics.
