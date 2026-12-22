# Security Policy

## Reporting a vulnerability

Report suspected vulnerabilities privately via the "Report a vulnerability"
button on this repo's Security tab (Security → Advisories). Please do not
open a public issue for security problems.

I'll acknowledge the report, develop a fix in a private advisory, and credit
you on publication if you'd like.

## Supported versions

The latest released version receives security fixes; older versions do not.

## Scope

This repository ships a Foundry VTT content module: compendium packs of items
and journals. There is no application code, so the relevant concerns are
content-borne: text rendered into other users' clients (item names and
descriptions, journal prose).

The module ships items for two game systems, and a weakness in either system
that this content merely exercises belongs in that system's advisories, not
here:

- [Song of Heroic Lands](https://github.com/HeroicLands/Song-of-Heroic-Lands-FoundryVTT/security/advisories/new)
- [HarnMaster 3](https://github.com/HeroicLands/HarnMaster-3-FoundryVTT/security/advisories/new)

**Licence problems are not security problems.** Third-party art or text shipped
in a pack is a public `bug`, filed normally, not an advisory.
