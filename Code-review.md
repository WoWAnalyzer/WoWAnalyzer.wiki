Wohoo! You made your Pull Request! 🎉 Awesome work so far. Here are some tips to make the reviewing process go as smooth as possible.

Our primary focus during reviews will be on if something is incomplete, wrong or inaccurate, may be broken or may get broken in the future. While we may point out code style issues they will not prevent your PR from being merged unless they're significant or touching other parts of the project.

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
