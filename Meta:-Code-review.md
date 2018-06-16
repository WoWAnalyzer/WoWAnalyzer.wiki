Wohoo! You made your Pull Request! 🎉 Awesome work so far. Here are some tips to make the reviewing process go as smooth as possible.

> This isn't required reading material. We don't mind giving you feedback on your PR. Please excuse us if we're blunt, it's hard to do code reviews nicely.

Our primary focus during a review is to catch any mistakes to prevent bugs, and to ensure your contributions can be maintained by someone else and do not break easily. While we may point out code style issues they will not prevent your PR from being merged unless they're significant or touching other parts of the project.

**It is important to us that the time between creating your PR and publishing the changes in production is minimal.** Please contact an admin in the WoWAnalyzer Discord if you think this is taking unnecessarily long. A first review taking a little over 24 hours is normal but it should never take a week for you to get a first response.

# Travis

When you make a PR, Travis will start to run eslint and tests on your code. It has to pass for us to be able to merge your PR. If it fails it will look like the image below, click the **Details** to read the log. You can usually scroll down to the parts that are red to find out what's wrong. It's often an `eslint` issue, which should also be shown in your local `npm start` window.

![image](https://user-images.githubusercontent.com/4565223/34355470-ca70acfa-ea35-11e7-8f75-a9e556834fd5.png)

# Code style

See [Meta: Code Style](wiki/Meta:-Style-guide).