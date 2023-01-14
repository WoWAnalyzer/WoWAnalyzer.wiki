 <img align="right" src="https://user-images.githubusercontent.com/65823478/212443050-2116a1ef-6357-4cb0-aa98-2d273cebd987.png" width="250px" />

## Overview

WoWAnalyzer provides support for Classic WotLK to the extent the information is available in Blizzard's logs.

WoWAnalyzer relies on volunteer contributors to add and maintain specs. If you or someone you know is interested in contributing, see the information below.

## Setup

Follow the instructions in this [repo's README][1] to clone and install the repo.

## Class Spells

Before adding a spec, make sure the [class spells][2] are added and up to date in repo. For example:

```tsx
/**
 * All WotLK Hunter spells (including talent spells) go here.
 * You need to do this manually by opening a WCL report and clicking
 * the icons of spells to open the relevant Wowhead page. Here, you
 * can get the icon name by clicking the icon, copy the name of the
 * spell, and the ID is in the URL. You can access these entries like
 * other entries in the spells files by importing `common/SPELLS/classic`
 * and using the assigned property on the SPELLS object.
 * Please try to avoid abbreviating properties.
 */

import { spellIndexableList } from '../Spell';

const spells = spellIndexableList({
  // --------
  // SHARED
  // --------
  HUNTERS_MARK: {
    id: 53338,
    name: "Hunter's Mark",
    icon: 'ability_hunter_snipershot',
    lowRanks: [14325, 14324, 14323, 1130],
  },
  // ---------
  // TALENTS
  // ---------
  BESTIAL_WRATH: {
    id: 19574,
    name: 'Bestial Wrath',
    icon: 'ability_druid_ferociousbite',
  },
});

export default spells;
```

## Specs

Classic WotLK doesn't have "traditional" specs like Retail so Classic specs are named after the talent tree with the most point allocation.

### Add a Spec

This repo has [template specs][3] for Classic. To add a spec:

- Copy the appropriate spec type folder to the [class folder][4] you are adding.
- Rename the folder to the spec name.
- Go through each file in the template folder and make updates as indicated.
- Add spells to the `Abilities.ts` file.

#### EXAMPLE

Adding the `Fire Mage` spec:

- Copy the [caster][5] folder to the [mage][6] folder.
- Rename the folder to `fire`.
- Update the template files:

`src\analysis\classic\mage\fire\CONFIG.tsx`
```tsx
exampleReport: '/report/<UPDATE_THIS>',

spec: SPECS.CLASSIC_MAGE_FIRE, // UPDATE THIS

// Update ClassicCasterSpec -> Example: ClassicFireMage
import('./CombatLogParser' /* webpackChunkName: "ClassicCasterSpec" */).then(
```

`src\analysis\classic\mage\fire\modules\checklist\Component.tsx`
```tsx
{/* UPDATE THE SPELLS BELOW */}
<SpellLink id={SPELLS.FIRE_BLAST} /> or <SpellLink id={SPELLS.ICE_LANCE} />.

{/* UPDATE THE ABILITIES BELOW */}
<AbilityRequirement spell={SPELLS.ICY_VEINS.id} />
```

`src\analysis\classic\mage\fire\modules\features\AlwaysBeCasting.tsx`
```tsx
{/* UPDATE THE SPELLS BELOW */}
<SpellLink id={SPELLS.FIRE_BLAST} /> or <SpellLink id={SPELLS.ICE_LANCE} />.
```

- Add spells to the `Abilities.ts` file:

`src\analysis\classic\mage\fire\modules\features\AlwaysBeCasting.tsx`
```tsx
class Abilities extends CoreAbilities {
  spellbook() {
    return [
      // SPELLS ADDED HERE ARE DISPLAYED ON THE STATISTICS TAB
      // LIST ALL SPELLS THAT COULD BE CAST DURING COMBAT BY THIS SPEC
      // Rotational
      {
        spell: [SPELLS.FIREBALL.id, ...SPELLS.FIREBALL.lowRanks],
        category: SPELL_CATEGORY.ROTATIONAL,
        gcd: { base: 1500 },
      },
      // Rotational AOE

      // Cooldowns
      {
        spell: [SPELLS.ICY_VEINS.id],
        category: SPELL_CATEGORY.COOLDOWNS,
        gcd: { base: 1500 },
        cooldown: 180,
      },
      // Defensive

      // Other spells (not apart of the normal rotation)

      // Utility

      // Pet Related

      // Consumable
    ];
  }
}
```

[1]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/README.md
[2]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/common/SPELLS/classic
[3]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic/_templates
[4]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic
[5]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic/_templates/caster
[6]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic/mage