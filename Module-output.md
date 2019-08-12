Modules can have one or more of the following types out output:

## Suggestions

Using the `suggestions(when)` method you can add one or more suggestions. Suggestions are displayed on the overview tab below the checklist. These suggestions are triggered based on the configured thresholds.

See this page for more information on suggestions: https://github.com/WoWAnalyzer/WoWAnalyzer/wiki/Meta:-Suggestions

<details><summary>Example code</summary>
  get uptimeSuggestionThresholds() {
    return {
      actual: this.uptime,
      isLessThan: {
        minor: 0.25,
        average: 0.2,
        major: 0.1,
      },
      style: 'percentage',
    };
  }
  suggestions(when) {
    when(this.uptimeSuggestionThresholds).addSuggestion((suggest, actual, recommended) => {
      return suggest(
        <Trans>
          Your <SpellLink id={SPELLS.RULE_OF_LAW_TALENT.id} /> uptime can be improved. Try keeping at least 1 charge on cooldown; you should (almost) never be at max charges.
        </Trans>
      )
        .icon(SPELLS.RULE_OF_LAW_TALENT.icon)
        .actual(<Trans>{formatPercentage(actual)}% uptime</Trans>)
        .recommended(<Trans>&gt;${formatPercentage(recommended)}% is recommended</Trans>);
    });
  }
</details>

## Statistic

Statistics are viewable on the statistics tabs. They come in various different sizes and layouts. Look at existing modules for examples.

See this page for more on statistic boxes: https://github.com/WoWAnalyzer/WoWAnalyzer/wiki/Statistic-boxes

