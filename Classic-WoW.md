## Overview

WoWAnalyzer provides support for Classic WoW to the extent the information is available in Blizzard's logs.

We rely on volunteer contributors to add and maintain specs. If you or someone you know is interested in contributing, see the information below.

## Setup

Follow the instructions in this [repo's README][1] to clone and install the repo.

## Class Spells

Before adding or updating a spec, make sure the [class spells][2] are up to date. To create a new class file, copy an existing file and follow the instructions in the file to update it.

**NEW FEATURE** - Use the [Abilities Generator](https://github.com/WoWAnalyzer/WoWAnalyzer/wiki/Abilities-Generator-(WIP)) in place of manually updating all the spells.

## Specs

Classic WoW has "traditional" specs like Retail (as of Cataclysm).  
As of MoP, the talents are accessible in the Classic logs using `hasClassicTalent`

### Add

This repo has Guide [template specs][3] for Classic. To add a spec:

- Copy the appropriate [template spec folder][3] to the [class folder][4] you are adding.
- Rename the folder to the spec name.
- Go through each file in the template folder and make updates as indicated.
- Add spells to `Abilities.ts` (if manually entering spells).
- Add the new spec to `src\parser\index.ts`.

### Update

After the initial spec is added, update it so the Core Analysis works by using the [Debugging View][5].

- Add missing spells to `Abilities.ts` (if manually entering spells)
- Investigate Cooldown and GCD errors

[**More info on GCD Errors ->**](GCD-Errors)

## Guides

Guides are the new standard for Classic WoW going forward. Use the Foundation Guide templates when adding or updating a spec. For general information on the "Guide" format, see the comments section of the [Guide Module][6].


[1]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/the-war-within/README.md
[2]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/the-war-within/src/common/SPELLS/classic
[3]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/the-war-within/src/analysis/classic/_templates
[4]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/the-war-within/src/analysis/classic
[5]: https://github.com/WoWAnalyzer/WoWAnalyzer/wiki/Core-Tools-Everyone-Should-Know#debugging-views
[6]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/the-war-within/src/interface/guide/index.tsx