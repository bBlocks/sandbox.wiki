# Building efficient components for Web applications
![Front-end developer eveolution](https://github.com/bBlocks/sandbox/blob/master/ftEvolution.png)
Sometimes it feels like we go in circles...


I went on a journey to find the best tool for building reusable components for Web applications.


In the beginning I would like to talk about **efficiency**. As engineers we often being asked to find the best solution to a problem. In software engineering it usually means to generate **more value** in our products as **cheaply** as possible.
 
```javascript
efficiency = value / cost
```

When we develop a new feature for a Web application we can consider factors like.

| Values        | Costs             | 
| ---           |---                | 
| Accessibility | A lot to learn    | 
| Performance   | More to code      | 
| Usability     | Hard to debug     | 
| Security      | High maintenance  |
| Etc...        | Etc...            |

It shouldn’t **suck**. Seems obvious but it seems that we often forget what it means to be an engineer.

# Approach
Let's build something meaningful. The task is to build an application that can utilize several reusable components and represents something we commonly use. Like forms and tables with data. 
![Application Model ](https://github.com/bBlocks/sandbox/blob/master/model.png)

## Requirements
* Form component
  * Displays 3 fields with configurable values.
  * Has two actions to show data and to change data.
  * Calls the table component and passes fields values.
* Table component
  * Accepts parameters from the form component.
  * Calls an external API to get the data.
  * Displays received data in  tabular form.
* Cell component
  * Calls an external API to get text to display.
  * Uses attributes as parameters.
* Support all modern browsers and IE11 :)

## Fair play rules
* Solution should include at least 2 files app.js or app.html and index.html.
  * Not minified.
  * Use similar HTML structure. 
  * Use similar coding styles with comments.
* All solutions include common files:
  * minified bootstrap CSS. 
  * common.js with configurations, APIs and analytics.
  * style.css with base styles for metrics.
* Solution can use unlimited external libraries. 
  * External libraries can be minified.
* Don't use CDNs. All solution files should be served from the same place.
* Avoid table rendering optimizations. 
  * Display cells row by row, column by column. 
  * We don't want to repeat [JS framework benchmark](https://github.com/krausest/js-framework-benchmark)
  * And we can always use similar optimizations for every solution here.

Checkout a **[demo page](https://bblocks.github.io/sandbox/)** with solutions and tests.

# Results
I tested [native JS](http://vanilla-js.com/), [JQuery](http://jquery.com/), [X-Tag](https://x-tag.github.io/), [Polymer](https://www.polymer-project.org/), and [bBlocks](https://github.com/bBlocks/). My metrics include critical rendering path, display speed and change speed for 1500 items. I can run as many iterations as needed. Results are stored in the locale storage and you can see average values for each solution. It becomes very flexible this way. And you can try different browsers and modes.

## Chrome (no-cache mode).

![Results in Chrome (no-cache mode).](https://github.com/bBlocks/sandbox/blob/master/resultsChrome.png)

## IE11 (no-cache mode).

![Results in IE11 (no-cache mode).](https://github.com/bBlocks/sandbox/blob/master/resultsIE11.png)

## Chrome (with cache).

![Results in Chrome (with cache).](https://github.com/bBlocks/sandbox/blob/master/resultsChromeCache.png)

## Chrome (no-cache, Good 3G throttling mode).

![Results in Chrome (no-cache, Good 3G throttling mode).](https://github.com/bBlocks/sandbox/blob/master/resultsChrome3G.png)

## Solution code size 

|JS                   |jQuery               | Polymer               | X-Tag                 | bblocks               |
|---                  |---                  |---                    |---                    |---                    |
|index.html **2.14KB** |index.html **2.1KB** | index.html **2.23KB**  | index.html **2.13KB**  | index.html **2.3KB**  |
|app.js     **5.08KB** |app.js     **3.86KB** | app.html   **4.26KB**  | app.js **4.16KB**  | app.js   **3.75KB**  |

## Dependencies size (minified)
 
|JS                  | jQuery              | Polymer             | X-Tag                       | bblocks               |
|---                 |---                  |---                  |---                          |---                    |
|custom-event-polyfill.js **1.25KB**|jquery.slim.min.js **67.96KB**| webcomponents-lite.min.js **39.6KB**| x-tag-core.min.js **69.4KB**| component.min.js **4.07KB**  |
|                    |                      |polymer-micro.html **17.79KB**|                       | component.polyfills.min.js   **14.02KB**  |
||                            |                              |                       | dom.min.js   **0.58KB**  |

# Opinions

First of all I would like to say how thankful I am for express a great appreciation to creators of libraries we use everyday to build our Web applications.

## Native Javascript <img align="right" alt="Javascript" src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4621/javascript.png" width="100"/>


## jQuery <img align="right" alt="jQuery" src="https://avatars2.githubusercontent.com/u/70142?v=3&s=100" />

As expected.

## Polymer

## X-Tag <img align="right" alt="X-Tag" src="https://avatars-02.gitter.im/group/iv/3/57542d95c43b8c601977e24c?s=100"/>

## bBlocks <img align="right" alt="bBlocks" src="https://github.com/bBlocks/component/blob/master/block.png?raw=true" width="100"/>





