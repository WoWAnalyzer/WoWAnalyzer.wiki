Most *required* style is enforced by ESLint.

**TLDR: Just fix the ESLint warnings and you're good.**

If you want a really comprehensive style guide, see the [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript). Our version is a mild variance of that with the aim to reduce the learning curve and interruptions, but the Airbnb style guide is a bit more comprehensive.

# Recommended

*While these rules are not required, anyone may come in and reformat your code to adhere to this style.*

- Constant naming. See: https://github.com/airbnb/javascript#naming--uppercase
- Import grouping (one newline between top level groups):
  1. Libraries
  2. Absolute imports (no newlines between subgroups)
     1. common
     2. Parser
     3. Main
  3. Relative imports