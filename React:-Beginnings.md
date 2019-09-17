React is like the marriage of Javascript and DOM, after divorcing HTML. With React, the webpage is divided into components that are like modularized webpages of their own. Each of these modules contains its own CSS, HTML, and JS. A simple hello world page in react might look like this:

```
import React from "react";
import ReactDOM from "react-dom";

const message = 'Hello World!';
const element = <h1>{message}</h1>;

ReactDOM.render(
  element,
  document.getElementGetByID('root')
);
```
The largest draw is being able to move away from working around HTML and using Javascript to manipulate the DOM. In the example above, element is HTML using the variable message. With JSX, expressions can be put inside {} - this means functions, variables.