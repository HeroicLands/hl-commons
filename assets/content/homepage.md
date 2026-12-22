---
shortcode: root
type: homepage
---

HeroicLands Common Items is a Foundry VTT module that holds the items every
setting and game system shares: gear, afflictions and conditions. A setting that
needs a longsword takes it from here and does not depend on a game system or on
another setting.

## One note per item

Each item is one note. The note carries the item's text and one block of
statistics for each game system, so a longsword has a `sohl:` block and an
`hm3:` block in the same file.

## One pack per system

The module ships an item pack for each system and one journal pack.

| Pack           | Type         | System               |
| -------------- | ------------ | -------------------- |
| Items (`hm3`)  | Item         | HârnMaster 3         |
| Items (`sohl`) | Item         | Song of Heroic Lands |
| Journals       | JournalEntry | Any                  |

A world loads the item pack that matches its system.
