Azerite Traits are the replacement for artifact traits coming in BFA. While similar in many ways to the artifact traits of old, they function differently in a few key ways:

1. They are tied to specific items, so not every Monk, for example, will have access to the same trait. Make sure to take this into account in your recommendations.
2. Their effects are tied to item level. Where artifact traits provided a static effect regardless of relic ilvl, *azerite armor ilvl improves the effect of traits!* Note that the +5 ilvl obtained from the final trait in a piece *also* buffs the effect (so a base-310 piece with the final trait is equal to a 315 piece without it).
3. A user may have multiple instances of the trait, *each with a different rank*. This means that the `traitsBySpellId` field has a new format. Previously, it was `{spellId: rank}`. It is now `{spellId: [rank]}` (i.e. an object mapping ids to *lists* of ranks).

There are, broadly speaking, two classes of traits as far as implementation is concerned: *observable* and *unobservable* traits. **Observable traits** have effects that show up as events. [Filthy Transfusion](http://bfa.wowhead.com/spell=273835/filthy-transfusion) has its own damage and healing events, and is therefore observable. You don't need to do anything special to measure how effective these traits are.

The second set, **unobservable traits**, require slightly more effort. [Gemhide](http://bfa.wowhead.com/spell=268596/gemhide) is an example of this kind of trait, which provides armor and avoidance on a proc---but doesn't tell you how much in the event. For these, you need to know the *rank* (or ilvl) of the trait. The method for calculating the effects for these traits has been implemented as `calculateAzeriteEffects` in `common/stats`. This function returns a *list* of effect values for a particular spell at a given rank. Using `Gemhide` as an example, calculating the stats gained from the buff might look like:

```js
constructor() {
    if(!this.selectedCombatant.hasTrait(SPELLS.AZERITE_GEMHIDE)) {
        this.active = false;
        return;
    }

    const ranks = this.selectedCombatant.traitsBySpellId[SPELLS.AZERITE_GEMHIDE];
    for(const rank of ranks) {
        // assuming you `import { calculateAzeriteEffects } from 'common/stats';`
        const [armor, avoidance] = calculateAzeriteEffects(SPELLS.AZERITE_GEMHIDE, rank);
        this.avoidance += avoidance;
        this.armor += armor;
    }
}
```

Note that if an item has been empowered (aka the final trait granting +5 ilvls has been earned), the reported ranks of traits is already increased by 5. You don't need to do anything extra.

**tl;dr:**

 - If you want to implement a trait *and* it makes its own events with numbers, proceed as normal.
 - If you want to implement a trait *and* it doesn't make its own events or those events are missing numbers, use `calculateAzeriteEffects` from `common/stats` to calculate the size of each effect.