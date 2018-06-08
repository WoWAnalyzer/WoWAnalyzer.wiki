# Contributing

## Introduction

<img align="right" src="http://i.imgur.com/k8NZMmV.gif">

Hey, welcome! Thank you for considering contributing. Amazing people like you make the open source community great! 😊

There are various ways you can contribute, not just by writing code. We are thrilled to receive any type of contribution include the following:

* **Spreading the word**: blogging, tweeting, making videos, creating tutorials or talking about WoWAnalyzer in any other way. We'd love to see what people say about the project, so please drop us a link on Discord!
* **Community**: be a part of the WoWAnalyzer community by participating on the WoWAnalyzer Discord.
* **QA**: file bug reports, investigate issues, find behavior of spells in-game, suggest solutions, ... Even if you can't write code, commenting on them, showing that you care about a given issue matters. It helps us triage them.
* **Code**: take a look at the open issues, or add something you think is missing. Improve the analysis of your favorite spec, or add a site-wide feature.
* **User experience**: point out weak points, suggest improvements.
* **Design**: suggest a new layout, or (re)design aN UI feature.
* **Money**: we welcome financial contributions on [Patreon](https://www.patreon.com/wowanalyzer) to go toward servers, (development) tooling and to be distributed later or [BountySource](https://www.bountysource.com/teams/wowanalyzer/issues?tracker_ids=53672835) to put a bounty on specific features that you'd like to see (anyone who implements it gets the bounty).

If you have any questions the WoWAnalyzer Discord is the place to ask: https://wowanalyzer.com/discord

## Your First Contribution

Working on your first Pull Request? You can learn how from this *free* series, [How to Contribute to an Open Source Project on GitHub](https://egghead.io/series/how-to-contribute-to-an-open-source-project-on-github).

## Contributing code

### Setting up a local environment

Installation instructions can be found [here](wiki/Meta:-Setting-up-a-local-environment). It's a one-time thing and pretty quick.

### About the programming language

If you're new to ES6, React or JSX, the [About the programming language](wiki/Meta:-About-the-programming-language) is a good introduction.

### The WoWAnalyzer framework

If you want to read more documentation you can learn more about our framework on the [The WoWAnalyzer framework](wiki/Meta:-The-WoWAnalyzer-framework) page. Alternatively you can go through the existing source with "find in files" and learn by examples, or talk to us on Discord for shortcuts to what you want to do.

### Spec specific work

You don't need to to do anything special to add something for a spec. The real issue preventing specs from being developed is that in order to add a spec, you need to have the following 3 properties:
1. Know the spec well enough to actually create something useful
2. Know how to program well enough to implement the analysis
3. Have the time and motivation to actually do it

We have worked hard to provide you with many tools to make step 2 as easy as possible. Things such as calculating the downtime (Always Be Casting) and Cast Efficiency have been worked out so that it's a matter of only a few lines of configuration code to get them to work, but more advanced analysis such as the gains from a spec's specific mastery usually require custom code. But you don't worry about that yet; start small.

If you're looking for something to add to your spec you can check the issue list or check if your spec needs anything of the following:
* Add something that can not be analyzed yet that people are interested in (e.g. the value of your mastery)
* Add suggestions for common issues
    * Look at what other people look for when analyzing logs, and copy that analysis into the analyzer with appropriate suggestions
* Tune suggestion thresholds to give better advice (on-going)
* Add modules for trait performance
* Configure the cooldown tracker
* Fix issues with the GCD and cooldowns for the timeline (see your browser's console)

The most useful things to do are to add information that isn't yet easily available and to fine-tune the suggestions so that they give the best possible recommendations to people.

# Editing

Make a feature branch `git checkout -b my-new-feature`. Start small. Try changing something to see things change (your browser should refresh automatically after automatically recompiling). If you verified everything is working, you're ready to go to the real stuff.

Looking into the Holy Paladin implementation is a great way to find out how to do things. This spec is usually the most up-to-date with the best practices in this project.

How to develop parts of the app is further explained in the following files:
- [a-new-spec.md](wiki/Meta:-OLD:-A-new-spec): Information on how to create a spec.
- [a-new-module.md](wiki/Meta:-Making-a-module): Information on how to create a module.

Continue reading below for more general contribution information.

# Sharing your changes

When you are done with your changes you need to [commit your work](http://dont-be-afraid-to-commit.readthedocs.io/en/latest/git/commandlinegit.html). When you're finished, push your changes to your fork, then open the GitHub page for your fork and it should show a button to *Create pull request*, this is often the easiest way to make a pull request. Explain why what you did matters and why you did what you did (although if you have to explain why you did what you did then you should probably include that as comments in your code). Your PR will be reviewed to find potential issues.

<p align="center">
   <img src="https://media.giphy.com/media/l1J3vV5lCmv8qx16M/giphy.gif">
</p>

Don't forget to update the changelog, but only include changes that users might notice.

We work on this project on a voluntary basis with busy schedules. Some days we have a lot of time available to work on it, other days we are very limited. This can lead to slower PR review times, so please bear with us. Our goal is to respond to small PRs within 24 hours, and anything else within 48 hours. Larger or more complex PRs may take longer to be reviewed as we wish to be just as thorough. We strife to never leave an action required on our end for more than 7 days. If you haven't heard anything by then, feel free to ping us as you deem appropriate.

If you're curious what GitHub name links to who on Discord see the [CONTRIBUTORS](/WoWAnalyzer/WoWAnalyzer/blob/master/src/CONTRIBUTORS.js) file.

<table align="center">
  <tr>
    <td align="center" width="100"><img src="https://cdn1.iconfinder.com/data/icons/CrystalClear/48x48/apps/important.png" alt="Important"></td>
    <td>Please make small Pull Requests. One pull request per feature is preferred, which generally means 1 module per PR. Larger PRs may take a longer time to be reviewed and merged.</td>
  </tr>
</table>

# Code review

Our code review guidelines can be found [here](wiki/Meta:-Code-review). TL;DR: Fix errors in the `npm start` window, make sure your code is maintainable and doesn't have anything that could result in a bug or incorrect results.
