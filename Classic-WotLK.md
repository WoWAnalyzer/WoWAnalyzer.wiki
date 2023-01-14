 <img align="right" src="https://user-images.githubusercontent.com/65823478/212443050-2116a1ef-6357-4cb0-aa98-2d273cebd987.png" width="250px" />

## Overview

WoWAnalyzer provides support for Classic WotLK to the extent the information is available in Blizzard's logs.

WoWAnalyzer relies on volunteer contributors to add and maintain specs. If you or someone you know is interested in contributing, see the information below.

## Setup

Follow the instructions in this [repo's README][1] to clone and install the repo.

## Class Spells

Before adding a spec, make sure the [class spells][2] are added and up to date in repo. To create a new class file, copy an existing file and follow the instructions in the file to update it.

## Specs

Classic WotLK doesn't have "traditional" specs like Retail so Classic specs are named after the talent tree with the most point allocation.

### Add a Spec

This repo has [template specs][3] for Classic. To add a spec:

- Copy the appropriate [template spec folder][3] to the [class folder][4] you are adding.
- Rename the folder to the spec name.
- Go through each file in the template folder and make updates as indicated.
- Add spells to `Abilities.ts`.
- Add the new spec to `src\parser\index.ts`.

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

- Add the new spec to `src\parser\index.ts`:

`src\parser\index.ts`
```tsx
import ClassicMageFire from 'analysis/classic/mage/fire';

const configs: Config[] = [
...
  ClassicMageFire,
...
];
```

[1]: https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/README.md
[2]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/common/SPELLS/classic
[3]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic/_templates
[4]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic
[5]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic/_templates/caster
[6]: https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/classic/mage