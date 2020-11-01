We use a modern version of JavaScript (JS) called **EcmaScript 6** (ES6). This has a lot of neat new features. We also use a very popular library called [**React**](https://reactjs.org) for rendering things in the browser, the main thing you'll see because of this is **JSX** throughout the codebase. This is *XML-like code* directly in JavaScript. The final thing worth mentioning is that we have our own framework in place to make analysis as easy as possible.

Trying to get familiar with all of this at once might be overwhelming, but you don’t need to know the finer details of how all of this works to get started (it will help for more advanced contributions though). 

If you look at our existing code (and are already familiar with JS) you’ll get familiar with ES6 really quick, nothing really changed, we just have more tools at our disposal. The "weirdest" new thing is perhaps "template literals"; instead of `'Your damage: ' + totalDamageDone` you would write `` `Your damage: ${totalDamageDone}` ``.

React and JSX are used extensively throughout the app and is fairly complex to learn, but unless you want to rewrite things like report selection, player selection and the results page, you don’t need to know a lot about it. The gist is that this:
```jsx
      <StatisticBox
        icon={<SpellIcon id={SPELLS.AURA_OF_MERCY_TALENT.id} />}
        value={`${formatNumber(this.hps)} HPS`}
        label="Healing done"
      />
```
Renders a statistic box like this:

![image](https://user-images.githubusercontent.com/4565223/34463567-51882456-ee60-11e7-8659-3c40fe744ab4.png)

* The box is rendered by the `StatisticBox` *component*, it takes properties to configure how it should be rendered;
* The icon is rendered by the `SpellIcon` *component* to which we passed the [Aura of Mercy](http://www.wowhead.com/spell=183415/aura-of-mercy) spell id that we have defined in one of the `SPELLS` objects. The `SpellIcon` component takes care of finding the correct icon for the spell, showing the image and making it clickable.
* The value is a template literal like we showed earlier, with a formatter to make the number human readable.
* The label is a plain string.

There are more complex posibilities with JSX but you won't need that often. If you want to learn more you can always ask in Discord (or see the links below).

The final part of the project is our own framework. We have written a lot of classes and components to try and make analysis as easy as possible. More about this in the next chapter.

More info about modern JS: https://github.com/getify/You-Dont-Know-JS
More info about React: https://reactjs.org
