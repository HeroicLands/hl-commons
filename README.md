# HeroicLands Common Items

HeroicLands Common Items is a Foundry VTT module and a content package. It holds the items that every setting and every game system shares: gear, afflictions and conditions. A setting that needs a longsword takes it from this package. It does not have to depend on a game system or on another setting.

## Names

| What                | Name                     |
| ------------------- | ------------------------ |
| Repository          | `HeroicLands/hl-commons` |
| `package.json` name | `hl-commons`             |
| Content package     | `commons`                |
| Foundry module id   | `hl-commons`             |
| Description         | HeroicLands Common Items |

The content package name uses letters and digits only, because addresses join their parts with hyphens.

## One note per item

Each item is one note under `assets/content/`. The note carries the item's text and one block of statistics for each game system. Today the blocks are `sohl:` for Song of Heroic Lands and `hm3:` for HârnMaster 3. Blocks for other systems are added to the same note later. There are no per-system overlay modules.

## Addresses

An address names one compiled thing. It has four parts joined by hyphens: `commons-<system>-<type>-<shortcode>`.

- `commons-none-<type>-<shortcode>` is the text of the item. It is the page the website and the PDF publish, and it is the JournalEntry in the journal pack. Example: `commons-none-weapongear-broadsword`.
- `commons-<system>-<type>-<shortcode>` is the Foundry item for that system. Examples: `commons-sohl-weapongear-broadsword` and `commons-hm3-weapongear-broadsword`.

The segment `none` means published prose. Any other system segment points to the Foundry item with that system's statistics.

## Game systems

This package depends on no game system. It declares the systems it knows in `package-build.config.yaml`, under `systems:` and `relationships.systems`, each with a `compatibility` version:

| System | Version | Manifest                                                                                                                     |
| ------ | ------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `sohl` | 0.8.12  | [Song of Heroic Lands](https://github.com/HeroicLands/Song-of-Heroic-Lands-FoundryVTT/releases/download/v0.8.12/system.json) |
| `hm3`  | 1.6.5   | [HârnMaster 3](https://github.com/HeroicLands/HarnMaster-3-FoundryVTT/releases/download/v1.6.5/system.json)                  |

The module has no `requiresSystem`. A world loads the item pack that matches its system.

## Packs

| Pack          | Type         | System               |
| ------------- | ------------ | -------------------- |
| `items-sohl`  | Item         | Song of Heroic Lands |
| `items-hm3`   | Item         | HârnMaster 3         |
| `actors-sohl` | Actor        | Song of Heroic Lands |
| `actors-hm3`  | Actor        | HârnMaster 3         |
| `journals`    | JournalEntry | Any                  |

## Building

Run `npm ci`, then `npm run build`. The [contributing guide](CONTRIBUTING.md) lists every script.

## License

Prose is licensed CC-BY-SA-4.0. Tooling is licensed GPL-3.0-or-later. No copyrighted third-party content goes into a statistics block. The icons that the notes name from the Game-Icons project (<https://game-icons.net>) are not covered by these licences. Each is under the terms of its contributor, CC BY 3.0 (<https://creativecommons.org/licenses/by/3.0/>) unless marked CC0, and each is a recoloured, resized copy of the original. [LICENSE.md](LICENSE.md) has a separate Game-Icons section that names the contributors and their terms.
