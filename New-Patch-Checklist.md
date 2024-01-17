While WoWAnalyzer should (mostly) work without any updates for a new tier, there is a bit of house-keeping that should be done to fully support new content updates.

# Adding a Raid

- [ ] Add the raid object to [`game/raids`](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/game/raids/index.ts).
- [ ] Add the [overall raid object](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/game/raids/sanctumofdomination/index.ts). The splash image used here is the fall-back for any boss that is missing a splash.
- [ ] Add [boss modules](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/game/raids/sanctumofdomination/EyeOfTheJailer.ts). Note that phase specs are likely to be discontinued in favor of pulling phase data from logs.
- [ ] Add boss splash images (taken from the [announcement blog post](https://worldofwarcraft.com/en-us/news/23667538/sanctum-of-domination-raid-finder-wing-4-now-live)). These should *probably* be post-processed more than they had been previously to reduce size.
- [ ] Add boss icons. These can be taken from the [Mythic achievement](https://www.wowhead.com/achievement=15119/mythic-fatescribe-roh-kalo#) for each boss.
- [ ] Update the current raid on the Character parses page
- [ ] Update the k-values to [`parser/retail/armorMitigation`](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/parser/retail/armorMitigation.ts)

# Bumping the Patch Version

- [ ] Add patch to [`interface/report/PATCHES`](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/interface/report/PATCHES.ts)
- [ ] Add patch to [`parser/Config`](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/dragonflight/src/parser/Config.ts)
- [ ] Bump the game version in [`game/VERSIONS`](https://github.com/WoWAnalyzer/WoWAnalyzer/blob/shadowlands/src/game/VERSIONS.ts)
- [ ] Check with active contributors for each spec to see if a compatibility bump is okay.

New patch systems (e.g. domination shards) are too...special...to cover in this document.