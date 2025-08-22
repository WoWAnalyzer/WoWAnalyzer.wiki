This is a WIP tool.

The tool has two parts:

1. a *spell list* generator, which produces a file with `Spell` objects for a spec (plus extra data about GCDs, cooldowns, etc).
2. an `Abilities` builder, which consumes the object to implement an `Abilities` class

## Generating a Spell List

Use the pnpm script `spell-lists:create` to generate a spell list:

```bash
pnpm run spell-lists:create <game-branch> <class-name> <spec-name>
```

For example:
```bash
pnpm run spell-lists:create classic DeathKnight Unholy
```

### Updating Spell Lists

If spell data extraction changes or we bump the game version, all spell lists can be regenerated with:

```bash
pnpm run spell-lists:update
```

### The Generated Data

The data that is generated satisfies the `Spell` interface, with extra properties added:

```ts
const spells = {
  // ...
  SPINNING_CRANE_KICK: {
    id: 101546,
    type: 'baseline',
    iconID: 606543,
    passive: false,
    name: 'Spinning Crane Kick',
    gcd: {
      duration: 1000,
      hasted: false,
    },
    channel: {
      duration: 2250,
      hasted: true,
      buffIsLogged: true,
      triggeredSpells: [
        {
          spell: 107270,
          period: 750,
          hasted: true,
        },
      ],
    },
    icon: 'ability_monk_cranekick_new.jpg',
  },
  // ...
};
```

You can use this with existing methods that require `Spell` parameters just like the `SPELLS` or `TALENTS` imports:

```tsx
import SpellLink from 'interface/SpellLink';
import spells from './spell-list_DeathKnight_Unholy.classic';

// ...
return <SpellLink spell={spells.DEATH_AND_DECAY} />;
```

note that these are only part of the common `SPELLS` object (and retrievable with `maybeGetSpell`) if you use the Abilities generator as well (see below), but you can use this snippet to merge it manually if you don't want to use the Abilities generator yet:

```tsx
import { registerSpell } from 'common/SPELLS/classic';

for (const spell of Object.values(spells)) {
  registerSpell(spell.id, spell.name, spell.icon);
}
```

## The Abilities Generator

The `Abilities` generator uses the extra data about GCDs and cooldowns to set up the `Abilities` object. Note that CDR is *still manual* and probably always will be because most CDR effects are not in the game files (they are server-side). Additionally, not all spell data is supported yet (even if `wow-dbc` produces it, like `channel`s).

### Basic Usage

This snippet shows the usage for classic Brewmasters:

```tsx
import genAbilities from 'parser/core/modules/genAbilities';
import spells from './spell-list_Monk_Brewmaster.classic';

export const Abilities = genAbilities({
  allSpells: Object.values(spells),
  rotational: [
    spells.BLACKOUT_KICK,
    spells.TIGER_PALM,
    spells.KEG_SMASH,
    spells.CHI_WAVE_TALENT,
    spells.BREATH_OF_FIRE,
    spells.SPINNING_CRANE_KICK,
    spells.RUSHING_JADE_WIND_TALENT,
    spells.EXPEL_HARM,
  ],
  defensives: [spells.FORTIFYING_BREW, spells.DIFFUSE_MAGIC_TALENT, spells.DAMPEN_HARM_TALENT],
  cooldowns: [spells.INVOKE_XUEN_THE_WHITE_TIGER_TALENT],
  omit: [spells.JAB],
});
```

The `allSpells` field is required and provides the list of known spells. The remaining fields specify `SPELL_TYPE` values like `SPELL_TYPE.ROTATIONAL`, `SPELL_TYPE.DEFENSIVE`, and `SPELL_TYPE.COOLDOWN`.

### Overrides

Sometimes the spell data is misleading or not usable directly from generation. There are two ways to handle this (assuming you don't want to muck around in `wow-dbc` itself and try to fix it, if it is even fixable):

1. Use `omit` to leave the spell out of the list and handle it yourself in an analyzer.
   - Use this strategy for anything that is using `this.deps.abilities.add(...)`, such as `ExecuteHelper` implementations.
   - You can also use this strategy for spells that have other conditions, like Jab for Monks (which depends on the weapon they have equipped)
2. Use `overrides` to modify / overwrite generated spell properties. 

Here is an example from Windwalker Monk to handle the T14 tier set reducing the cooldown:

```tsx
export const Abilities = genAbilities({
  // ...
    overrides: {
    [spells.FISTS_OF_FURY.id]: (combatant, generated) => {
      if (!generated) {
        throw new Error(); // type checker can't tell that we're guaranteed to have this spell in the list
      }

      const hofTierSetCount = combatant.tierPieces.filter((item) =>
        MSV_HOF_TOES_TIER_ITEM_IDS.includes(item.id),
      ).length;
      if (hofTierSetCount >= 2) {
        return {
          ...generated,
          cooldown: 20,
        };
      } else {
        return generated;
      }
    },
  },
});
```

The `overrides` object has spell ID keys and function values (always). The function receives two params: the value of `selectedCombatant`, and the generated `SpellbookAbility` (not the raw spell data).

## Notes / Known TODOs

- [x] MoP talents are marked as disabled if the talent isn't present in the `combatantinfo` event
- [ ] charge/cooldown-changing effects aren't processed yet (even if statically known, like the Warrior talent that gives Charge 2 charges)