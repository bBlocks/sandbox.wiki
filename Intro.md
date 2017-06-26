# Building efficient components for Web applications
[Jump to repository](//github.com/bBlocks/sandbox/) / [Jump to demo](https://bblocks.github.io/sandbox/)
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

It shouldn’t **suck**. Seems obvious but we often forget what it means to be an engineer.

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

First of all I would like to say how thankful I am to creators of libraries we use everyday for our apps. Pioneers explore new ways of developing for Web. It often comes with extra costs. But at the same time I think our building blocks need to be as efficient as possible.

## Native Javascript <img align="right" alt="Javascript" src="https://s3-us-west-2.amazonaws.com/s.cdpn.io/4621/javascript.png" width="100"/>
* This could be a base to compare other solutions. 
* I didn't use any new Browser APIs like Custom Elements. 
* I used mutation observer to detect attribute changes for the cell component. 
* It showed the best performance with 1KB of extra dependencies.
* Controversially, this solutions was not fastest for me in IE11 :¯\_(ツ)_/¯.
* As expected, native Javascript requires more code to write which increases the costs. 
* But it will not increase learning curve.

## jQuery <img align="right" alt="jQuery" src="https://avatars2.githubusercontent.com/u/70142?v=3&s=100" />
* An old friend and a strong contender. 
* Slowest solution because of an overhead when using jquery methods instead of native.
* Stable, easy to learn, rich ecosystem.
* Latest slim version is relatively small in size 68KB. 
* Could be a winner if it is already a part of the app. Which could be true for [76%](https://w3techs.com/technologies/overview/javascript_library/all) of the Web. This way it doesn't bring extra costs.

## Polymer <img align="right" alt="Polymer" src="https://www.polymer-project.org/images/logos/p-logo.png" width="100"/>
* I used a [micro package](https://www.polymer-project.org/1.0/docs/devguide/experimental#polymer-micro) of Polymer v1.
* Speed wise it is getting closer to native Javascript. But heavier due to polyfills and library size.
* Polymer suggests to use all new APIs like Custom Elements, HTML Imports, Shadow DOM, Templates. Each has several caveats.
* It brings a lot of ambiguity when you use many unstable technologies. You end up paying higher costs by spending more time and including heavier polyfills and libraries.
* I was very excited when I started with Polymer a year ago but it brought me some headache.

## X-Tag <img align="right" alt="X-Tag" src="https://avatars-02.gitter.im/group/iv/3/57542d95c43b8c601977e24c?s=100"/>
* Smaller library built on top of Custom Elements API.
* Provides DOM helpers and APIs to define properties and observe attributes. Just what we need.
* Heavier than it could be mostly because of extra polyfills. 
* Showed a good result with better performance and smaller solution size compared to Polymer.

## bBlocks <img align="right" alt="bBlocks" src="https://github.com/bBlocks/component/blob/master/block.png?raw=true" width="100"/>
* This library is developed by me and I tried to include all [**good parts**](https://www.youtube.com/watch?v=hQVTIJBZook) of the Web.
* Lightweight. Only **4KB** minified. Extremely modular and flexible. Only 2 major APIs to create components and features that I can keep consistent forever.
* I was able to achieve better results with less to code and minimum to learn.
* It requires only several lightweight polyfills for IE11 and [the best Custom Elements polyfill](https://github.com/WebReflection/document-register-element). Only **14KB** in dependencies.
* It doesn't require transpiling and it could work with Classes or Prototypes.
* I created an optional module with DOM helpers. This shows how you can get closer to jQuery in lines of code.
* This example was created to show what I personally miss in existing tools.

# Agree or disagree all opinions are welcome! :v: 






