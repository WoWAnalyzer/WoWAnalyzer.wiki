 <img align="right" src="https://user-images.githubusercontent.com/65823478/212443050-2116a1ef-6357-4cb0-aa98-2d273cebd987.png" width="250px" />

## Overview

WoWAnalyzer provides support for Classic WotLK to the extent the information is available in Blizzard's logs.

WoWAnalyzer relies on volunteer contributors to add and maintain specs. If you or someone you know is interested in contributing, see the information below.

## Setup

Follow the instructions in this [repo's README][1] to clone and install the repo.

## Class Spells

Before adding a spec, make sure the [class spells][2] are added and up to date. To create a new class file, copy an existing file and follow the instructions in the file to update it.

## Specs

Classic WotLK doesn't have "traditional" specs like Retail so Classic specs are named after the talent tree with the most point allocation.

### Add

This repo has Checklist [template specs][3] for Classic. To add a spec:

- Copy the appropriate [template spec folder][3] to the [class folder][4] you are adding.
- Rename the folder to the spec name.
- Go through each file in the template folder and make updates as indicated.
- Add spells to `Abilities.ts`.
- Add the new spec to `src\parser\index.ts`.

[**Spec Example ->**](Spec-Example)

### Update

After the initial spec is added, it may need adjusting. To improve a spec:

#### Check for browser console errors

Add missing spells to `Abilities.ts`<br />
![image](https://github.com/WoWAnalyzer/WoWAnalyzer/assets/65823478/b0fff2d2-b5e6-49df-9ee4-cc90bacc5296)

Investigate GCD errors<br />
![image](https://github.com/WoWAnalyzer/WoWAnalyzer/assets/65823478/a12874fe-fe56-4c31-a875-27667c0f28d7)

[**More info on GCD Errors ->**](GCD-Errors)

## Guides

For general information on the "Guide" format. See the comments section of the [Guide Module][5].

[**More info on Guides ->**](Guides)


[1]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/README.md
[2]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/common/SPELLS/classic
[3]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic/_templates
[4]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic
[5]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/interface/guide/index.tsx