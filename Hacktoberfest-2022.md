<img align="right" src="https://user-images.githubusercontent.com/4909458/192050780-c9dd1a2f-e929-443c-8995-d06e270354f4.png" width="250px" />
Welcome! If you're reading this, you're probably here for the 2022 Hacktoberfest event! WoWAnalyzer has participated in Hacktoberfest for the past several years, and this year we've got a particular focus for the event with Dragonflight on the horizon: migrating Shadowlands spec support to Dragonflight. There are a few ways that you can contribute to that

# Migrating an Existing Spec

If you already know TypeScript/React, then the place to start would be to [get set up for development](https://github.com/WoWAnalyzer/WoWAnalyzer/wiki#contributing-code) and then to dive headfirst into [enabling your spec](https://github.com/WoWAnalyzer/WoWAnalyzer/wiki/Enabling-a-Spec-for-Dragonflight) for Dragonflight.

This is a relatively large task, and it is okay to split the work up into multiple PRs. (If it is all in one, it will likely have 1,000-2,000 lines of changes!) 

Once the spec has been enabled on [the beta site](https://dragonflight.wowanalyzer.com/), you can begin working on adding new analysis. You can check out [this doc](https://github.com/WoWAnalyzer/WoWAnalyzer/wiki/The-WoWAnalyzer-framework) for details about the overall structure of analysis.

# Adding to a Supported Spec

If you are interested in helping with a spec that is already supported, you should check who the current maintainer is on [the beta site](https://dragonflight.wowanalyzer.com/) and contact them on [Discord](https://wowanalyzer.com/discord) to see what they're working on and what they could use help with.

# Working on a Shadowlands Spec

Shadowlands support is currently in maintenance mode, so we're avoiding adding new analysis or features to it. If you want to fix a bug, you can submit a pull request against the `shadowlands` branch. Before doing so, *please ask about the change on Discord!* We are heavily focused on Dragonflight at this time, so Shadowlands PRs are very low priority for maintainers.