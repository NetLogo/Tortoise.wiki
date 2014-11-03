## Introduction
The goal of this page is to assess performance and/or functionality differences between Mobile Safari (especially iPad mobile Safari) and desktop browsers.
Testing for this report used the following tools:
* The iOS simulator with iPad2 / iOS 7 and Safari iOS developer tools
* Safari Version 7.1 on Apple OS X 10.9.5 with developer tools
* Google Chrome 38.0.2125.111 for Mac with developer tools

Testing across three different browsers gives us different information about how the program is running and what sort of things might cause performance problems.

I have done a [simple array benchmark](http://jsperf.com/array-push-vs-unshift-vs-direct-assignment/2) across all three browsers with the following results (more is better):

```
| measured operation               | Chrome     | Safari     | Mobile Safari |
|----------------------------------|------------|------------|---------------|
| push                             | 28,223,021 | 18,914,461 |     6,382,836 |
| unshift                          |  1,577,820 |  2,362,080 |     1,311,721 |
| direct array assignment          | 21,249,285 | 18,308,792 |     6,066,533 |
| fixed array assignment           | 24,768,013 | 18,462,508 |     5,544,585 |
| direct array assignment w/length | 33,556,145 | 17,067,435 |     5,955,050 |
```

Array operations are relatively common in Tortoise code, and show that we should expect desktop chrome to be *at least* 4-5 times faster than Mobile Safari. 

## Delayed Javascript optimization
Tortoise Javascript has not been optimized for performance.
In the process of profiling there are a few areas of code which *could* be tuned to make the "Trout" simulation faster, but there is no guarantee that the optimizations would be beneficial to all models.
For example, the tested trout model had an operation where each member of a turtleset counted the members of that turtleset.
While this process ends up being expensive for this model, optimizing it would likely make other primitives (such as `hatch` and `die`) slower.

## The Event Loop
Tortoise runs by installing a timer and periodically calling the update method `goForever()`.
This method does the meat of calculating world changes and updating the view.

In Chrome, we find that the `goForever()` method which runs the main event loops runs in 100-150ms.
There are memory leaks present, but the GC times are fast enough to allow the simulation to run smoothly.
We can't look at memory leaks in Safari or Mobile Safari, but it is likely that those browsers are also leaking memory.

In Safari, the `goForever()` method takes at least 350ms. 
This precludes the possibility of smooth animation, since at there are on average less than 3 view updates per second.

In the iOS Simulator, the `goForever()` method takes about 3s.
Even without the simulation running (go turned off), this method takes about 100ms to run.
This leads to an incredibly slow and unresponsive experience for users, who may have to wait 3s for a click or touch event to be processed.

One can get substantially better performance in iOS (from a view update standpoint) by decreasing the speed at which the model is run.
This leads to about one view update every 2 seconds.
While we would prefer to have many view updates per second, this at least increases the feeling of responsiveness.

The event loop should be re-examined in greater depth after the authoring changes have been merged.
Authoring changes the event loop and may end up making it more performant.
