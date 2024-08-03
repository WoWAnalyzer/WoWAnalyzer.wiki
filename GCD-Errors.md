## Overview
`GlobalCooldown` errors occur when the `expectedDuration` is less than the time passed between the casting of 2 spells.

Error messages are available in the Debugging View, for example:<br />
![image](https://github.com/user-attachments/assets/2acd0e14-3ee9-4079-8964-9617d53b51f9)

## Resolutions
Investigate the reason for the issue by checking for haste buffs, GCD reductions, and spell modifiers (like talents or glyphs).

### Haste Percent
- [Resolution for Icy Veins][1]

### Conditional Spells
- [Resolution for Cold Snap][2]

### GCD Reduction
- [Resolution for Unholy Presence][3]
- [Resolution for Molten Core][4]

## Known Issues
### Classic WoW
- Wrath of Air Totem provides 5% spell haste but is not a visible buff on players in Blizzard's logs.

[1]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/the-war-within/src/analysis/classic/mage/shared/Haste.ts
[2]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/the-war-within/src/analysis/classic/mage/frost/modules/spells/ColdSnap.tsx
[3]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/the-war-within/src/analysis/classic/deathknight/shared/GlobalCooldown.ts
[4]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/the-war-within/src/analysis/classic/warlock/shared/GlobalCooldown.ts