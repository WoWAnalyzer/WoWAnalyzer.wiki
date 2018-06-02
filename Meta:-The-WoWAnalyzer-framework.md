We're using *EcmaScript 6* for code, this is a modern version of JavaScript. Code is transpiled from ES6 to JS with the `npm start` command whenever you make changes to anything, and the browser then automatically refreshes. This usually takes 1 to 3 seconds. If you want to know more about the DevOps for the front-end see the [Create React App readme](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/master/cra-README.md).

If you want to learn (modern) JavaScript these book series are recommended: https://github.com/getify/You-Dont-Know-JS

# Overview

The below image attempts to give you an overview of the app setup. If you're going to be working on a spec specific analysis you will only be working on the blue boxes shown in the image for that specific spec. Each module (any of the blue boxes except that CombatLogParser) is an isolated class, usually found in the "Modules" folder of a spec. Most modules have dependencies on other modules, most commonly `Combatants` which contains information about the selected player, such as equipped gear and talents.

![App overview](https://user-images.githubusercontent.com/4565223/36053657-c7234b58-0df2-11e8-8580-eb2ddce71fd0.png)

# Analyzers and Normalizers

At this time there are two types of modules: Analyzers and Normalizers.

# Normalizers

There are a lot of bugs in combat logs that make analysis harder. Normalizers, which are also known in the code as EventsNormalizers, are used to work around these issues. They receive the full events list prior to analysis and change its order, values or even fabricate new events to make it more consistent, less buggy and easier to analyze. You usually won't have to make your own normalizer and should always try to solve things without one first.

# Analyzers

Everything else is called an Analyzer, these modules analyze events to calculate a result.

A few analyzers also trigger custom events so are very similar to EventsNormalizer, this is usually not to fix issues in the combat log but to introduce new events that the combat log does not support (e.g. stat rating changes). This is also pretty advanced and I only mention this so you're not surprised when you run into code like this or fabricated events.

Most analyzers are completely isolated with no information going out except how to display the results. When you look at the results page you'll see a lot of boxes with information in them, almost every single one of them is a single Analyzer. Suggestions are special in that they're usually mixed all over the place, but it's pretty rare to find a suggestion without a box.

Analyzers can display their results in different sorts of formats: statistic (a box like healing/damage done), item (shows in the item list), suggestion (to show one or more suggestions), a tab (some output is too big for one box), or an "extra panel" which would be another panel underneath the items panel. Obviously the most common ones are statistics (aka statistic boxes), items and suggestions.

Not all analyzers even listen to events, like the [Rule of Law](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/a5087fbd21f86ea3cf5281ab33c2da0f09d9336e/src/Parser/Paladin/Holy/Modules/Talents/RuleOfLaw.js) analyzer which just asks another module for the buff uptime and shows that (that other module takes care of the event listening). Take a look at this module to get a good grasp of a regular analyzer.

A good example of a module that does use events for its analysis is the [Ilterendi](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/a5087fbd21f86ea3cf5281ab33c2da0f09d9336e/src/Parser/Paladin/Holy/Modules/Items/Ilterendi.js#L18) module for the Holy Paladin legendary [Ilterendi, Crown Jewel of Silvermoon](http://www.wowhead.com/item=137046/ilterendi-crown-jewel-of-silvermoon); it increases a player's healing done by 15% when the buff is active. The modules calculates the effective healing done by just this effect. Take a look at this module and notice how we're listening to heal events by the selected player through `on_byPlayer_heal`.

Adding a new analyzer can be as simple as finding a similar one and copying it into your spec folder. Modify it as required and enable it in your CombatLogParser. The CombatLogParser is like a *mission control center* that takes care of enabling modules and passing along events. Each spec has exactly one. For an example see the [Holy Paladin CombatLogParser](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/a5087fbd21f86ea3cf5281ab33c2da0f09d9336e/src/Parser/Paladin/Holy/CombatLogParser.js#L59). Most CombatLogParsers don't have more than just the `specModules` static property. This is a list of all modules you wish to load. Loading does not mean they're also active, a module decides for itself if it's active through its `active` property. If a module is active the `suggestions(when)`, `statistic()`, `item()` methods (and a few others) determine how they're rendered. If you look closely you'll notice that our previously mentioned RuleOfLaw and Ilterendi modules are in this list. This is what causes the Rule of Law statistic box to appear, and the Ilterendi contribution to be visible in the items panel.

That should cover the core basics of the project and should prepare you to dive in and make your own new Analyzer.

# Folder structure

The main folder structure of the project is as follows:

 - `/src` has all code for the front-end analysis
   - `/src/common` has a lot of utilities, you'll probably have to add to the `SPELLS` and `ITEMS` at some point if you're adding analyzers.
   - `/src/Main` has core layout/rendering stuff, you shouldn't need to enter this at all for analyzers.
   - `/src/Parser` this has all the combat log parsers and analyzers for all classes and specs.
     - `/src/Parser/Core` "Core" is the name for everything that's shared across most specs. This folder contains most of the shared JS classes and analyzers.
     - `src/Parser/Paladin` Paladin specific code is here.
     - `src/Parser/Paladin/Holy` Holy Paladin specific code is here, including Holy Paladin "CombatLogParser" which is like a mission control for modules (you enable/disable modules here).
   - `/src/tests` **deprecated**, the old test location. Please add new tests next to the file they're testing with the `*.test.js` naming convention.
   - `src/CHANGELOG.js` the changelog for core features (anything affecting all users).
 - `/server` has the code for the back-end (the DiscordBot is in another repo, click the organization to find it)