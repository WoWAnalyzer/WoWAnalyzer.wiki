<!-- This page is going to cover terminology and utilities. -->

**Common Development:**
These are things that you'll run into frequently, and almost every spec will use.

- [`Analyzer`](#Analyzer)
- [`EventOrderNormalizer`](#EventOrderNormalizer)
- [`EventLinkNormalizer`](#EventLinkNormalizer)
- [`Channeling`](#Channeling)
- [Frontmatter](#Frontmatter)

**Common Debugging:**
These are things that are useful for figuring out problems in your analysis.

- [The Event View](#Events-View)
- [Debug Annotations](#Debug-Annotations)

**Rare:**
These things don't come up very often, and most people won't need to deal with them.

- [Custom `Normalizers`](#Custom-Normalizers)
- [Loading Extra Data](#Loading-Extra-Data)

# `Analyzer`

An `Analyzer` is an object that responds to events and produces some kind of analytical output. It is worth looking at a very simple example before going further. Let's look at an example Analyzer that just calculates the average number of targets hit by an AoE spell (Keg Smash) over the course of a fight.

```tsx
import Analyzer, { Options, SELECTED_PLAYER } from 'parser/core/Analyzer';
import Events, { CastEvent, DamageEvent } from 'parser/core/Events';
import talents from 'common/TALENTS/monk';

// 1 - all Analyzers extend this class, or one of its subclasses.
export default class KegSmash extends Analyzer {
  private totalCasts = 0;
  private totalHits = 0;

  constructor(options: Options) {
    // 2 - setting the `active` property controls whether the analyzer is shown
    this.active = this.selectedCombatant.hasTalent(talents.KEG_SMASH_BREWMASTER_TALENT);
    if (!this.active) {
      return;
    }

    // 3 - in order to receive events, we need to add event listeners
    this.addEventListener(Events.cast.spell(talents.KEG_SMASH_BREWMASTER_TALENT).by(SELECTED_PLAYER), this.recordCast);
    this.addEventListener(Events.damage.spell(talents.KEG_SMASH_BREWMASTER_TALENT).by(SELECTED_PLAYER), this.recordDamage);
  }

  // 4 - these event listeners can do (almost) anything. you will frequently need to track some state to handle complex log data.
  private recordCast(event: CastEvent) {
    this.totalCasts += 1;
  }

  private recordDamage(event: DamageEvent) {
   this.totalHits += 1;
  }

  // 5 - we can use the tracked data any way that we want. here, we're just going to calculate the average.
  get averageHitsPerCast() {
    if (this.totalCasts === 0) {
      return 0;
    }

    return this.totalHits / this.totalCasts;
  }

  // 6 - to show results on the Statistics page, we implement the `statistic` function
  statistic() {
    // ...but we're not going to do that in this document :)
  }
}
```

This breaks down the structure that most analyzers will have:

1. Start with a simple class that extends the `Analyzer` base class.
2. If you're working with an optional spell or item, you should check that the player has it here. We don't want to run analysis for every trinket and talent in the game when only a few can be selected!
3. Add any event listeners that you're going to need to do your analysis. Often, it won't be clear what you need until you get further in development. A good way to get started is by finding a similar spell and looking at how analysis for it is implemented.
4. Implement the bodies of the event listeners. These can start empty and get filled in later.
5. Do something with the analysis!

This leaves out (6), which is showing the analysis on the Statistics page. The best way to learn how to implement one of these is to look for other spells that are similar and seeing what they do. There is a lot of flexibility in what you can show---far more than we can cover here!

## Running the `Analyzer`

To run your `Analyzer`, add it to your spec's `CombatLogParser`:

```ts
// src/analysis/retail/monk/brewmaster/CombatLogParser.ts
// 1 - import your module
import KegSmash from './modules/spells/KegSmash';

// ...

export default class CombatLogParser {
  static specModules = {
    // ...
    // 2 - add it to the `specModules` object
    kegSmash: KegSmash,
  };
}
```

## Dependencies

It is also possible to have your analysis depend on another module. To do that, you set up a `dependencies` object. The required modules will be injected into your class when the analysis is being run. For example, if we wanted out `KegSmash` analyzer to depend on the output of the `StormstoutsLastKeg` analyzer, we would do:

```ts
// 1 - add the import
import StormstoutsLastKeg from 'analysis/retail/monk/brewmaster/modules/talents/StormstoutsLastKeg';

// 2 - define the dependencies
const deps = {
  stormstouts: StormstoutsLastKeg,
};

// 3 - extend `Analyzer.withDependencies`
export default class KegSmash extends Analyzer.withDependencies(deps) {
  myAnalysis() {
    // 4 - use the dependency on `this.deps`
    const value = this.deps.stormstouts.getSomeAnalysisResult();
  }

  // ...
}
```

## Where to Find Examples

There are a few specs that are maintained by core maintainers and (usually) track the best practices for new development.

- [Havoc & Vengeance Demon Hunter](https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/retail/demonhunter)
- [Brewmaster Monk](https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/retail/monk/brewmaster)
- [Restoration Druid](https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/retail/druid/restoration)
- [Feral Druid](https://github.com/WoWAnalyzer/WoWAnalyzer/tree/dragonflight/src/analysis/retail/druid/feral)

# `EventOrderNormalizer`

A common problem with analysis is that events might be logged in inconsistent orders: you might be dealing with a buff that is consumed by a cast, and sometimes the sequence is `removebuff` then `cast` and other times it is `cast` then `removebuff`. This can make analysis really annoying and tedious.

`EventOrderNormalizer` is a tool to put events in a consistent order so that the rest of your analysis is easier to do. Let's look at an example:

```ts
// BlindsideEventOrderNormalizer.ts
import EventOrderNormalizer, { EventOrder } from 'parser/core/EventOrderNormalizer';
import { Options } from 'parser/core/Analyzer';
import { EventType } from 'parser/core/Events';
import SPELLS from 'common/SPELLS/rogue';

// 1 - define your EventOrders
const EVENT_ORDERS: EventOrder[] = [
  {
    beforeEventId: SPELLS.MUTILATE_OFFHAND.id,
    beforeEventType: EventType.Cast,
    afterEventId: SPELLS.MUTILATE.id,
    afterEventType: EventType.Cast,
    bufferMs: 50,
  },
  {
    beforeEventId: SPELLS.MUTILATE.id,
    beforeEventType: EventType.Cast,
    afterEventId: SPELLS.BLINDSIDE_BUFF.id,
    afterEventType: EventType.ApplyBuff,
    bufferMs: 50,
    anyTarget: true,
    updateTimestamp: true,
  },
];

// 2 - extend EventOrderNormalizer
export default class BlindsideEventOrderNormalizer extends EventOrderNormalizer {
  constructor(options: Options) {
    // 3 - pass your EventOrders to the `super` call
    super(options, EVENT_ORDERS);
  }
}
```

To use `EventOrderNormalizer`:

1. Define a list of `EventOrder` objects that state which event you want to happen first (`beforeEventId` / `beforeEventType`) and which you want to happen second (`afterEventId` / `afterEventType`)
2. Define a class extending `EventOrderNormalizer`
3. Pass your `EventOrder`s to the call to `super`, along with the normalizer options.
4. Add your class to the spec's `CombatLogParser`

# `EventLinkNormalizer`

While working on analysis, it is very common to want to find all events that are *related* to something happening. You might have a spell cast, and want to find the healing events from it, the buff it applied, and maybe some damage it did.

`EventLinkNormalizer` provides a utility for defining those connections:

```ts
import talents from 'common/TALENTS/monk';
import { Options } from 'parser/core/Analyzer';
import EventLinkNormalizer, { EventLink } from 'parser/core/EventLinkNormalizer';
import { EventType } from 'parser/core/Events';

export const BOF_DAMAGE = 'bof-target';
// 1 - define `EventLink`s
const links: EventLink[] = [
  {
    linkRelation: BOF_DAMAGE,
    linkingEventType: EventType.Cast,
    linkingEventId: talents.BREATH_OF_FIRE_TALENT.id,
    referencedEventType: EventType.Damage,
    referencedEventId: talents.BREATH_OF_FIRE_TALENT.id,
    anyTarget: true,
    anySource: false,
    forwardBufferMs: 100,
  },
];

// 2 - extend `EventLinkNormalizer`
export default class BreathOfFireDebuffTargetNormalizer extends EventLinkNormalizer {
  constructor(options: Options) {
    // 3 - pass your `EventLink`s to the `super` call
    super(options, links);
  }
}
```
To use `EventLinkNormalizer`:

1. Define some `EventLink`s (see below for more details)
2. Define a class that extends `EventLinkNormalizer`
3. Pass your `EventLink`s to the `super` call, along with the normalizer options.
4. Add your class to the spec's `CombatLogParser`
5. Use the `GetRelatedEvents` function to retrieve events from the link.

## Using a Link - `GetRelatedEvents`

To use the link in an `Analyzer`, you can use the `GetRelatedEvents` helper function:

```ts
import { BOF_DAMAGE } from '../normalizers/BreathOfFireDebuffTargetNormalizer';
import { GetRelatedEvents } from 'parser/core/EventLinkNormalizer';

// ...

class MyAnalyzer extends Analyzer {
  private onBoFCast(event: CastEvent) {
    const damage = GetRelatedEvents(event, BOF_DAMAGE);
    // do something with the damage events
  }
}
```

## Defining `EventLink`s

While `EventOrder`s are conceptually simple, `EventLink`s are a bit more complex. Every link has two parts:

- One *linking* or *trigger* event, which defines the start of a link.
- One **or more** *referenced* or *related* event, which defines what gets connected to the *linking* event.

This means that `EventLink`s support *one-to-one* and *one-to-many* but not *many-to-many* relationships.

The `GetRelatedEvent` helper takes a *linking* event and retrieves all *related* events that have a specific `linkRelation`.

You can read the source for the `EventLink` type to see all of the options. Some common ones are:

- `anyTarget`: many AoE spells don't have a target. You need to set `anyTarget: true` to allow it to match an untargeted spell with a targeted damage event.
- `forwardBufferMs` / `backwardBufferMs`: how far in the future or the past to look for matches. If you don't know a good number, 50-100ms is a safe bet.
- `maximumLinks`: the maximum number of *referenced* events to attach to the *linking* event with this definition.
- `reverseLinkRelation`: defines a second relation ID that can be used to go backward (ex: if you link from a cast to damage, then this allows you to also go from the damage to the cast)

## Common Uses

- Finding all targets that are hit by an AoE ability (then you can count how many are hit, or sum the damage, etc)
- Connecting a DoT/HoT to the ability that applies it
- Connecting a proc to the ability that consumes it
- Connecting a proc to the ability that triggered it

# Channeling

While most spells can be simply defined in the `Abilities` module of your spec, *channeled* spells require special handling. These usually log in one of two ways:

- A buff on the player with damage/healing events triggered periodically
- A sequence of casts in rapid succession, with or without a buff
- An *empower* spell (like Evoker's Fire Breath) that logs `empowerstart` / `empowerend`

The core `Channeling` module contains helpers that will work for most common cases without needing to reach for a custom analyzer.

If you're adding support for a new channeled spell, this should be your first place to look.

# Frontmatter

"Frontmatter" is a catch-all term for the stuff that is shown first when you view a spec's analysis. There are two common types of frontmatter currently used in WoWA:

- The `Guide`
- The `Checklist`

If you are turning on a spec for the first time (or the first time in a while), you should probably start by using the `FoundationGuide` template to turn on the guide frontmatter (see below).

## The Guide

A `Guide` is a React component that takes `GuideProps` as its properties:

```tsx
import { GuideProps } from 'interface/Guide';
import type CombatLogParser from './CombatLogParser'; // IMPORTANT! This `import type` prevents import errors

export default function BrewmasterGuide({ modules, events, info }: GuideProps<typeof CombatLogParser>): JSX.Element {
  // ...
}
```

A guide is attached to the `CombatLogParser`:

```ts
import BrewmasterGuide from './Guide';

export default class CombatLogParser {
  // ...
  static guide = BrewmasterGuide;
}
```

and configured in the spec `CONFIG`:

```ts
const config: Config = {
  // ...
  guideDefault: true, // when true, make the Guide the default frontmatter
  guideOnly: false, // when true, don't show the option to view the Checklist
};
```

### The Foundation Guide

The foundation guide is a plug-and-play starter that runs off of the core ability/cooldown analyzers. To turn it on for a spec, just import it in the `CombatLogParser` and set it to be the `guide`:

```ts
import FoundationGuide from 'interface/guide/foundation/FoundationGuide';

export default class CombatLogParser {
  // ...
  static guide = FoundationGuide;
}
```

## The Checklist

In general, you don't need to do any setup for a Checklist. It's already set up for every spec.

A Checklist has two parts: 

1. the `Module` that collects information from the `Analyzers` for your spec, and
2. the `Component` that displays the collected information.

If the spec you're working on still has Checklist support, you can find these in the `Checklist` folder.

# Debugging Views

In the top-right corner of the About tab, there are two links: "View all events" and "View debug info".

<img src="./img/about-page-links.png" alt="A preview of the About page showing where the links are located" />

## Events View

<img src="./img/events-view.png" alt="The events view for a log, showing detailed event data." />

The Events view shows all events that were loaded for analysis. This view is mostly self-explanatory, but there are a couple of useful features to know:

- Clicking any event will dump the event to the JS Console, allowing you to inspect the exact details of the event.
- Searching respects quotes. Searching for `keg smash` finds everything with either `keg` or `smash` in the name, while searching for `"keg smash"` finds exactly Keg Smash. This can be combined: `"keg smash" "exploding keg"` finds everything for those two abilities.

## Debug Annotations

<img src="./img/debug-info-supported-spec.png" alt="The debug view for a supported spec, showing mostly green dots indicating supported spells and a few yellow dots indicating unknown spells." />

The debug annotations view shows all debug annotations from all loaded analyzers. The core `SpellUsable` analyzer produces annotations even if you don't add any yourself.

Each section corresponds to one analyzer, with each dot being a single event. An event can have multiple annotations, depending on your needs. The dots are arranged chronologically, with each row being one minute.

To add annotations to this view, use the `this.addDebugAnnotation` method within an `Analyzer`:

```ts
// ...
this.addDebugAnnotation(event, {
  color: '#666',
  summary: `Keg Smash damage did not gain BDB CDR due to gain ${formatDuration(event.timestamp - this.lastKsTriggerTimestamp, 2)} ago`,
});

// ...
this.addDebugAnnotation(event, {
  color: GoodColor,
  summary: `Reduced cooldown of brews by ${BONUS_CDR}ms (${cdr}ms actual, ${BONUS_CDR - cdr} wasted)`,
});
```

If you want to render complicated details, you can add a `details` property that supports JSX so that you can render tables, charts, etc.

# Rare Tools

These are tools that you usually won't need to interact with, but it is useful to know that they exist.

## Custom `Normalizer`s

Both `EventLinkNormalizer` and `EventOrderNormalizer` are what are called *normalizers:* they run before all `Analyzer`s and can modify the event list.

To implement a custom `Normalizer`, just extend the class and implement the `normalize` method:

```ts
export default class MyNormalizer extends Normalizer {
  normalize(events: AnyEvent[]): AnyEvent[] {
    // modify `events`
    return modifiedEvents;
  }
}
```

With the advent of `EventLinkNormalizer` and `EventOrderNormalizer`, custom normalizers are a solution for exceptionally odd spells like Cloudburst Totem or invisible resets like Kill Command.

## Loading Extra Data

The default setup for WoWA loads all events that involve the player being analyzed. However, sometimes you want to look for other events---either because those events are related to the player but aren't logged that way, or because it adds useful context.

The methods in `common/fetchWclApi` can be used for this, either in a guide (see: `useEffect` / `useState`) or in an analyzer. Some references are:

- The `PurifyingBrewProblems` guide section loads the threat table using `fetchWclTable` to get active tanking time
- The `TimeOfNeed` analyzer loads extra events to check Time of Need triggers from the Pres Evoker on other players.
