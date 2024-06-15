# Contributing

## Introduction

<img align="right" src="http://i.imgur.com/k8NZMmV.gif">

If you have any questions the WoWAnalyzer Discord is the place to ask: https://wowanalyzer.com/discord

## Getting Started

Contributing to WoWA involves writing or editing code for the project. If you've never coded before, don't let that stop you! We have several long-time contributors that got their start coding on WoWA!

### Setting up a local environment

Your first step is going to be setting up a local development environment.

Detailed information can be found [[here|https://github.com/WoWAnalyzer/WoWAnalyzer/blob/the-war-within/README.md]]. It's a one-time thing and pretty quick.

If you've never coded in JS/TS before and aren't sure what editor to use, [VS Code](https://code.visualstudio.com/) is easy to set up and works well.

### Getting Started

The first thing to do is to make sure that your spec is enabled. If you can't load analysis for it, it is probably disabled. [[Follow these instructions|Enabling-a-Disabled-Spec]] to enable a spec.

After that, you'll want to [[Update the Spellbook|Updating-the-Spellbook]] for your spec to make sure that all the core analysis works.

Then you can start adding custom analysis and new features. You should take a look at the [[core tools|Core-Tools-Everyone-Should-Know]] to help make that happen.

# Editing

We recommend that you work on a *feature branch* off of the main branch (which is named after the latest Retail expansion). Your `git` tool should be able to create this. 

Start small. Try changing something to see things change (your browser should refresh automatically after automatically recompiling). If you verified everything is working, you're ready to go to the real stuff.

There are a few specs that are very consistently actively maintained:

- Brewmaster / Mistweaver Monk
- Havoc / Vengeance Demon Hunter
- Restoration / Feral Druid
- Beast Mastery Hunter

These all have years of development behind them, so they have a lot of features that can be examples for other spec analysis. They also cover many different play patterns:

- Brewmaster has lots of cooldown reduction effects as part of its core kit
- Resto and Mistweaver have lots of HoT effects to track, as well as healing "ramps" to evaluate
- Feral Druid has a mix of DoTs and builder/spender play
- Havoc focuses on maximizing debuff and cooldown windows, as well as general uptime
- BM Hunter is an uptime spec with many cooldown reset procs (not all of which can be tracked, unfortunately) 

And don't forget: **ask questions!** Posting in `#development` in Discord is a good way to get pointers and examples.

# Sharing your changes

When you are done with your changes, [commit your work](http://dont-be-afraid-to-commit.readthedocs.io/en/latest/git/commandlinegit.html) and then push your changes to your fork. To create a pull request, open the GitHub page for your fork and it be updated to show a button *Create pull request. Explain what you did, why you did it, and why it matters (although if you have to explain why you did what you did then you should probably include that as comments in your code). Your PR will be reviewed to find potential issues.

<p align="center">
   <img src="https://media.giphy.com/media/l1J3vV5lCmv8qx16M/giphy.gif">
</p>

Remember to update the changelog if the changes made will be noticed by users. 

We work on this project on a voluntary basis with busy schedules. Some days we have a lot of time available to work on it, other days we are very limited. This can lead to slower PR review times, so please bear with us. Our goal is to respond to small PRs within 24 hours, and anything else within 48 hours. Large or complex PRs may take longer to be reviewed as we wish to be thorough. We strive to never leave an action required on our end for more than 7 days. If you haven't heard anything by then, feel free to ping us as you deem appropriate.

If you're curious what GitHub name links to who on Discord see the [CONTRIBUTORS](/WoWAnalyzer/WoWAnalyzer/blob/the-war-within/src/CONTRIBUTORS.ts) file.

<table align="center">
  <tr>
    <td align="center" width="100"><img src="https://cdn1.iconfinder.com/data/icons/CrystalClear/48x48/apps/important.png" alt="Important"></td>
    <td>Please make small Pull Requests. One pull request per feature is preferred, which generally means 1 module per PR. Larger PRs may take a longer time to be reviewed and merged.</td>
  </tr>
</table>
