During the transition from one expansion to the next, many specs are disabled due to large changes to their spell list that cause compilation errors. The first step to working on the spec is getting it enabled.

# Part 1: Enabling the Spec

1. Remove the `exclude` lines for your spec & class from [`tsconfig.json`](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/midnight/tsconfig.json)
2. Remove the `files` line for your spec from [`tsconfig.json`](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/midnight/tsconfig.json)
3. Remove the exclusion from `eslint.config.ts` (if present)
3. Uncomment the `CHANGELOG` import in your spec's `CONFIG` file and update the `changelog` key to use it.
4. Uncomment the `parser` key in your spec's `CONFIG` file.

For example, the `CONFIG` file will start looking like this:

```tsx
// import CHANGELOG from './CHANGELOG';

export default {
  // ...
  // changelog: CHANGELOG,
  // The CombatLogParser class for your spec.
  // parser: () =>
  //   import('./CombatLogParser' /* webpackChunkName: "UnholyDeathKnight" */).then(
  //     (exports) => exports.default,
  //   ),
  // ...
};
```

After updating, it should look like this:

```tsx
import CHANGELOG from './CHANGELOG';

export default {
  // ...
  changelog: CHANGELOG,
  // The CombatLogParser class for your spec.
  parser: () =>
    import('./CombatLogParser' /* webpackChunkName: "UnholyDeathKnight" */).then(
      (exports) => exports.default,
    ),
  // ...
};
```

This will cause your local copy of WoWA to begin to parse and run code for the spec. However, it is likely to throw many, many errors about missing or invalid talent `import`s. These `import`s either need to be fixed (if the spell still exists and functions the same) or deleted (if the spell is no longer in the game, or now does something different).

You can get a list of errors using `pnpm run typecheck` in the terminal.

# Part 2: Cleaning Up the Old Stuff

If you load the site locally (typically http://localhost:3000/), your spec may fail to load.

Before getting in too deep, it should be made clear that **deleting things is perfectly okay!** Old legendary that isn't brought forward? **Delete.** Spell that got changes in the new expansion? **Delete.** Analysis that only exists for an old rotation? **Delete.** Just can't deal with 300 errors from that one giant analyzer right now? **Delete.** We use `git` for a reason. Anything that you delete can be retrieved---and if you're not sure how to do that, you can always ask for help in the Discord!

Using `pnpm run typecheck` to check all of the project files for type errors is usually a good first step here. The most common problem when enabling a disabled spec is referencing a talent that has been removed, which will usually be caught by the type checker.

You're typically going to need to handle two different kinds of changes:

## Handling Spells that are now Talents

If a spell used to be baseline, but is now a talent you'll need to replace uses of the old spell with uses of the new spell. For example, Brewmaster's Purifying Brew became a talent, but used to be baseline. [The change for the core `PurifyingBrew` module looks like this.](https://github.com/WoWAnalyzer/WoWAnalyzer/commit/b6f7418b0bd2f52d75e8e067beb0952d19238a50#diff-062247ec921c279497b4230ce809ad21d5d3001c8159ee97b3aacb946a091c52)

Typically, the process for fixing an analyzer that uses what is are now talents is:

1. Add an `import TALENTS from 'common/TALENTS/<className>';` line
2. Replace uses of `SPELLS.MY_SPELL` with `TALENTS.MY_SPELL_TALENT` (or `TALENTS.MY_SPELL_SPEC_TALENT`).
3. If the talent is optional, you may also want to modify the `constructor` to set `this.active = false` when the talent is missing. For example:
```tsx
class MySpell extends Analyzer {
  constructor(options: Options) {
    this.active = this.selectedCombatant.hasTalent(TALENTS.MY_SPELL_TALENT);
  }

  // ... more code here ...
}
```

(Not every talent is optional for a max level player---the Brewmaster tree requires taking Keg Smash, and it is virtually impossible to skip Purifying Brew).

## Handling old Tier Sets / Items / Effects that are now Talents

This is very similar to the previous, except that the old `SPELLS` entry will still exist. However, *in almost all cases the spell information has changed!* This means that the old `SPELLS` entry is wrong, so you still want to replace it with the new talent.

1. Remove the old `SPELLS` entry for the effect
1. Add an `import talents from 'common/TALENTS/<className>';` line
2. Replace uses of `SPELLS.MY_SPELL` with `talents.MY_SPELL_TALENT` (or `talents.MY_SPELL_SPEC_TALENT`).
3. Replace uses of `hasTierSet`, `hasLegendary`, `hasConduit`, and `conduitRankBySpellID` with `hasTalent` / `getTalentRank`.

## Handling Talents, Tier Sets, Legendaries, Conduits, etc that have been removed

1. Delete the file.

Enjoy this process :)

# Part 3: Re-Enabling Tests

If your spec has tests (search for files ending in `.test.js` or `.test.ts`), then you should go and turn them back on. Very similarly to other changes:

- If the test covers functionality that is dead, gone, or no longer relevant *just delete it!*
- If the test is going to be too hard to port to the new expansion (such as requiring new raid logs to test against), you can delete it.
- If the test covers something useful, make an effort to port it---but porting old tests is not that important since the classes are changing so much. Don't get stuck on tests!

Tests that are not ported will eventually be deleted as part of normal maintenance.

# Getting Your Changes Online

Once you've eliminated all of the errors, we **strongly** recommend that you stop, commit your changes to a branch on your fork, and submit a pull request! These PRs are likely to be large and it makes them take *much* longer to review if they have new functionality added instead of just reviving the old stuff.
