## Overview
`GlobalCooldown` errors occur when the `expectedDuration` is < the time passed between the casting of 2 spells.

An error message will display in the browser console, for example:<br />
![image](https://github.com/WoWAnalyzer/WoWAnalyzer/assets/65823478/a12874fe-fe56-4c31-a875-27667c0f28d7)

## Resolutions
Investigate the reason for the issue by checking for haste buffs, GCD reductions, and spell modifiers.

### Haste Percent
- [Resolution for Icy Veins][1]

### Conditional Spells
- [Resolution for Cold Snap][2]

### GCD Reduction
- [Resolution for Unholy Presence][3]
- [Resolution for Molten Core][4]

## Known Issues

- Wrath of Air Totem provides 5% spell haste but is not a visible buff on players in Blizzard's logs.

[1]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/analysis/classic/mage/shared/Haste.ts
[2]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/analysis/classic/mage/shared/ColdSnap.tsx
[3]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/analysis/classic/deathknight/shared/GlobalCooldown.ts
[4]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/analysis/classic/warlock/shared/GlobalCooldown.ts