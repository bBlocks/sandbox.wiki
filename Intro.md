# Building efficient components for Web applications
Sometimes it feels like we go in circles. Can new libraries be more efficient? I went on a journey to find an answer.
 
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

My approach is simple. Build something meaningful. The task is to build an application that can utilize several reusable components and represents something we commonly use. Like forms and tables with data. 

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

## Fair play rules
* Solution should include at least 2 files app.js or app.html and index.html.
  * Not minified.
  * Use similar HTML structure. 
  * Use same coding styles with comments.
* All solutions include common files:
  * minified bootstrap CSS. 
  * common.js with configurations, APIs and analytics.
  * style.css with base styles for metrics.
* Solution can use unlimited external libraries. 
  * Should be minified.
* Avoid table rendering optimizations. 
  * Display cells row by row, column by column. 
  * We don't want to duplicate [JS framework benchmark](https://github.com/krausest/js-framework-benchmark)
  * And we can use similar optimizations for every solution here.






