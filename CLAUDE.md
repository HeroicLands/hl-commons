# hl-commons

HeroicLands Common Items: a content package for the items every setting and
game system shares (gear, afflictions, conditions). The organization's
`CLAUDE.md` rules apply here.

- Content package `commons`, Foundry module id `hl-commons`.
- The package depends on no game system. It declares `sohl` and `hm3` under
  `systems:` and `relationships.systems` in `package-build.config.yaml`, and
  builds one item pack per system plus one journal pack.
- One note describes one item, with a `sohl:` block and an `hm3:` block. Blocks
  for other systems join the same note.
- `commons-none-<type>-<shortcode>` is the item's text (website, PDF,
  JournalEntry). `commons-<system>-<type>-<shortcode>` is the Foundry item for
  that system.
- No copyrighted third-party content goes into a statistics block.
- Run scripts through `package-build`; format with `npm run format`.
