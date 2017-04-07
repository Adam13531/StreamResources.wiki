# FAQ (programming / misc. topics for now)
 - [What is the difference between let, var, and const? When should I use one over the other?](#what-is-the-difference-between-let-var-and-const-when-should-i-use-one-over-the-other)
 - [How did you learn React/Redux?](#how-did-you-learn-reactredux)
 - [How do I learn how to type faster?](#how-do-i-learn-how-to-type-faster)
 - [What are Promises in JavaScript?](#what-are-promises-in-javascript)
 - [What is code-splitting and why would you want it?](#what-is-code-splitting-and-why-would-you-want-it)

## What is the difference between let, var, and const? When should I use one over the other?
This blog post describes the differences: https://medium.com/javascript-scene/javascript-es6-var-let-or-const-ba58b8dcde75

## How did you learn React/Redux?
I learned by cobbling together some online resources back in 2015. I've uploaded my notes here ([React notes](http://bot.land/share_with_others/React.pdf), [Redux notes](http://bot.land/share_with_others/Redux.pdf)), but please read my [[Notes Disclaimer|Notes disclaimer]] first.

## How do I learn how to type faster?
If you're using a QWERTY keyboard layout, here are some suggestions:
 * Memorize [a finger-layout chart](https://www.google.com/search?q=qwerty+finger+chart). It's relatively intuitive, so it shouldn't take very long.
 * Practice typing by repeating all sentences where you make a mistake. Typos are obviously mistakes, but I also consider a mistake to be a key that you've pressed with the wrong finger. If you're just practicing in a text editor, it'll be very easy to spot your mistakes and figure out where you need to spend extra time because your text will look something like this:
   * This is a typign
   * This is a typing tset
   * This is a typing test[pressed the last 't' with the wrong finger]
   * This is a typing test.

At first, your WPM will probably drop drastically. Within a couple of days, you should start to notice an improvement, and after a couple of weeks, you should be typing faster than when you started.

## What are Promises in JavaScript?
Think of a promise in plain English: "I promise that I will let you know within ten minutes." It has these properties:
 * It's not instantaneous even though it may happen quickly.
 * It has obvious success/failure conditions:
   * Success: you get the piece of information that you requested within ten minutes.
   * Failure: ten minutes pass and you haven't gotten the information that you requested.

Promises in JavaScript are asynchronous, meaning they will not halt code in order to complete. I don't want to stop you from breathing/moving during the 10 minutes that I'm fetching information! To give a computer example: let's say you want your code to download a file from the Internet. It may take 1 millisecond, but it could also be laggy and take 10 whole seconds. Maybe the server is offline altogether and it will __never__ complete. You usually want a definite failure case for your Promises so that you don't have this uncertainty. In this case, a timeout will suffice. Also, as mentioned earlier, you want some form of asynchronous code (e.g. Promises) so that your code isn't sitting around waiting for the download to complete synchronously.

Here's the conversion of the plain English promise to a JavaScript Promise using the [Bluebird Promise library](http://bluebirdjs.com):

```
requestInformation()
    .timeout(600000)
    .then((information) => console.log(`Thanks for telling me about ${information}!`))
    .catch((error) => console.error(`You didn't get me the information because ${error.message}`));
```

## What is code-splitting and why would you want it?
I'll explain this in the context of JavaScript. People typically write their JavaScript in many files, e.g. User.js, Account.js, Group.js. Eventually, with enough files, your browser will start to make hundreds of requests just to fetch the code for your application. Webpack addresses this by bundling all of your code by default into a single file: bundle.js. This allows your browser to make only a single request to get the code for your application. However, you may not __need__ all of that code at the beginning of your application. For example, maybe your site has a login page before taking you to the rest of the application. If you only needed to load a smaller bundle of files (e.g. "login.js"), then users would be able to use your site sooner, and if they never finish logging in, then they won't have downloaded unnecessary files for the rest of the application (which they would never see).

Code-splitting is a happy medium between having a single large bundle and having hundreds of small files. You can combine your source files smartly into multiple bundles. As mentioned above, you may have login.js and rest_of_app.js, or you may have some other splitting that makes sense for your particular application. 