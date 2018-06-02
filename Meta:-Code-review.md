Wohoo! You made your Pull Request! 🎉 Awesome work so far. Here are some tips to make the reviewing process go as smooth as possible.

> This isn't required reading material. We don't mind giving you feedback on your PR. Please excuse us if we're blunt, it's hard to do code reviews nicely.

Our primary focus during a review is to catch any mistakes to prevent bugs, and to ensure your contributions can be maintained by someone else and do not break easily. While we may point out code style issues they will not prevent your PR from being merged unless they're significant or touching other parts of the project.

**It is important to us that the time between creating your PR and publishing the changes in production is minimal.** Please contact an admin in the WoWAnalyzer Discord if you think this is taking unnecessarily long. A first review taking a little over 24 hours is normal but it should never take a week for you to get a first response.

# Travis

When you make a PR, Travis will start to run eslint and tests on your code. It has to pass for us to be able to merge your PR. If it fails it will look like the image below, click the **Details** to read the log. You can usually scroll down to the parts that are red to find out what's wrong. It's often an `eslint` issue, which should also be shown in your local `npm start` window.

![image](https://user-images.githubusercontent.com/4565223/34355470-ca70acfa-ea35-11e7-8f75-a9e556834fd5.png)

# Code style

We have a couple of basic `eslint` checks running in Travis and the `npm start` window that checks for code issues that may indicate bugs, fixing these is required.

![image](https://user-images.githubusercontent.com/4565223/34355663-73f64860-ea37-11e7-9eb0-5a70dd560795.png)

We don't have a lot of other code style *requirements*; but we do have a standard and adherence is preferred. It's largely based around the [Airbnb JavaScript/React style guide](https://github.com/airbnb/javascript). You can check most of those rules by running `npm run lint:strict` locally in your console, but that will likely get you a ton of errors for code that's not yours (since we don't enforce this ruleset normally).

The TL;DR:
* Use 2 spaces for indentation
* [Use single quotes for strings](https://github.com/airbnb/javascript#strings--quotes), [except in JSX; use double quotes there](https://github.com/airbnb/javascript/tree/master/react#quotes)
* [Use template strings instead of concatenation](https://github.com/airbnb/javascript#es6-template-literals)
* Use [arrow functions instead of anonymous functions](https://github.com/airbnb/javascript#arrows--use-them)

## Guidelines

The following are a subset of common guidelines that may be looked at when reviewing code but usually won't block merging of your PR. We might still point them out so you might solve them in a follow up PR.

The guidelines are written in *do*s and *don't*s to be concise and clear, but most guidelines have exceptions if you have a good reason for doing something else (this often warrants a comment though).

### Functional guidelines

- Please **don't** show multiple statistic boxes from 1 module (analyzer).
- Please **don't** add tooltips that do not reveal any new information. This is to avoid having a tooltip on everything so that users do not stop reading them because they don't contain anything interesting most of the time.

### Technical guidelines

- Please **do** try to be consistent with other specs. If another spec solves the same problem you should seriously consider solving it the same way. If you think it should be solved differently, please discuss it.
- Please **don't** copy-paste easily sharable code (e.g. functions). Move them to `common` or `Parser/Core`.
- Please **don't** use [Hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation) or variants on this.
- Please **do** give *all* your variables a proper name.
- Please **don't** include the name of the class in a property name (no `car.carSpeed`, just `speed` would be enough).
- Please **don't** leave any dead code such as empty methods or commented out code.
- Please **don't** use `for()` if it can be done with `array.forEach` or `array.map`.
- Please **don't** use relative paths ("../../") for things in the shared codebase, e.g. the `common`, `Main`, `Parser/Core` folders.
- Please **do** use relative paths within your namespace, e.g. within your spec folder.
- Please **don't** keep `console.log`s enabled in your code.
- Please **don't** nest if-statements. Instead do a single if-statement per check and just return early.
- Please **do** use curly brackets for all blocks such as if-statements.
- Please **don't** use increment (`++`) or decrement (`--`). Instead use `+=1` or `-=1`.