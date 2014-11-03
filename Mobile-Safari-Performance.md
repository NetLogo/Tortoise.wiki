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

## State of the project and javascript optimization

## The event loop and optimistic assumptions

## Conclusion