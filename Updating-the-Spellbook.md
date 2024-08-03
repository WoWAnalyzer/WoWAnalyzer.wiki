## Overview
A lot of the analysis in WoWAnalyzer is built off of tracking the cooldowns of spells and abilities. The log does not communicate information about cooldowns, so we have to track that ourselves.

To do that, every spec has a **Spellbook** in the `Abilities` module that defines every spell known by a player of the spec.

Your first goal for supporting a spec should be getting the spellbook to a good state. To check this, you can use [[the debug view|Core-Tools-Everyone-Should-Know]].

An unsupported spec looks like this:

<img src="./img/debug-info-unsupported-spec.png" alt="An unsupported spec shows mostly yellow dots, indicating that no spells are known." />

Each yellow dot indicates a spell that isn't known to WoWA, while red dots indicate spells that *are* known but were cast when we thought they were on cooldown.

A fully supported spec looks like this:

<img src="./img/debug-info-supported-spec.png" alt="A supported spec shows mostly green dots and few or no yellow / red dots." />

Almost every cast is green. The few remaining yellow dots are items with on-use effects that haven't been added yet. Red dots should be rare.

# The Basics

Every spec has an `Abilities` module that looks something like this:

```ts
class Abilities extends CoreAbilities {
  spellbook(): SpellbookAbility[] {
    const combatant = this.selectedCombatant;
    return [
      // ... spells! ...
    ];
  }
}
```

This contains the definition for every spell that you *could* know as part of your class, spec, and talent build. (For items that have on-use effects, [see here](#On-Use-Items)).

## Example: Keg Smash

Keg Smash is a spell that every Brewmaster Monk knows. It is the first thing you learn when choosing the spec. The definition for it looks like this:

```ts
{
  spell: talents.KEG_SMASH_TALENT.id,
  category: SPELL_CATEGORY.ROTATIONAL,
  cooldown: (haste) => 8 / (1 + haste),
  charges: combatant.hasTalent(talents.STORMSTOUTS_LAST_KEG_TALENT) ? 2 : 1,
  damageSpellIds: [talents.KEG_SMASH_TALENT.id],
  gcd: {
    static: 1000,
  },
  range: 15,
}
```

This defines a spell that is rotational, has a hasted cooldown of 8 seconds or less, and has 1-2 charges depending on your talent build. This is a Brewmaster Monk ability, so the GCD is a static 1 second. This spell is *always known* by a Brewmaster Monk.

The extra `damageSpellIds` property is used to detect pre-combat casts (where you see the damage of the cast, but not the cast itself).

The `range` property is used by some analysis to check if the player could cast it or not, depending on how far away they are from a boss.

## Example: Mana Tea

Mana Tea is an talent for Mistweaver. While almost everyone plays it, it *is* technically optional. It is also a channeled spell, which adds some extra work to support it.

The definition for Mana Tea looks like this:

```ts
{
  spell: SPELLS.MANA_TEA_CAST.id,
  category: SPELL_CATEGORY.ROTATIONAL,
  enabled: combatant.hasTalent(TALENTS_MONK.MANA_TEA_TALENT),
  gcd: {
    base: 1500,
  },
}
```

This defines a spell that is *conditional* (the `enabled` property is only true if you have the Mana Tea talent), has no cooldown, and has a hasted GCD that starts at 1.5 seconds.

Mana Tea is also a *channeled spell*, so there is an extra bit of setup needed. In the core `Channeling` module, there is an entra for Mana Tea:

```ts
buffChannelSpec(SPELLS.MANA_TEA_CAST.id)
```

which tells the WoWA core that this is a channel that logs as a buff. This information is used to track downtime.

# Classic WoW

While Retail WoW has access to the `hasTalent` helper to check if a player knows a talent, there is no such helper for Classic WoW. The reason for this is that **Classic WoW does not log information about selected talents!** The only info we get is how many points are spent in each tree.

This means that Classic specs will generally enable every ability that you *could* know, even if we can't be certain that you have it talented.

# On Use Items

Items that grant on-use effects should not be added to your spec's spellbook. Instead, we use an `Analyzer` for that. For example: the legendary Fyr'alath has an on-use ability *Rage of Fyr'alath*. The Analyzer for the item adds it to the spellbook if you have it equipped:

```ts
const deps = {
  abilities: Abilities,
};
export default class Fyralath extends Analyzer.withDependencies(deps) {
  constructor(options: Options) {
    super(options);
    this.active = this.selectedCombatant.hasMainHand(ITEMS.FYRALATH.id);
    if (this.active) {
      // v-- this line!
      this.deps.abilities.add({
        spell: SPELLS.RAGE_OF_FYRALATH_1.id,
        category: SPELL_CATEGORY.COOLDOWNS,
        cooldown: 120,
        castEfficiency: {
          suggestion: true,
          recommendedEfficiency: 0.9,
        },
        gcd: {
          base: 1500,
        },
        damageSpellIds: [SPELLS.RAGE_OF_FYRALATH_DAMAGE_1.id, SPELLS.RAGE_OF_FYRALATH_DAMAGE_2.id],
      });
    }
  }
}
```

Trinkets, expansion features, special weapons, and anything else that adds a spell like this should use an `Analyzer` to conditionally add it to the spellbook so that it works for any spec that equips the item.
