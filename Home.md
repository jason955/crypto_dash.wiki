# Welcome to the crypto_dash wiki!

Place for me to keep good react notes


## Cool Code:

Map function example:
```
  if (data !== undefined && data.length !== 0) {
      data.map((item, index) =>
        evs[index] = {title:item.title, date:new Date(item.date)}
      )
    }
```
Props two function calls on click:   
`onClick={(e) => {click(); handleClick(e)}}`


JSX: We keep track of the "boop" state with a state hook, isBooped.

`const [isBooped, setIsBooped] = React.useState(false);`   

## Notes:

ReactJs defines the following synthetic events for mouse events:   

onClick onContextMenu onDoubleClick onDrag onDragEnd onDragEnter onDragExit   
onDragLeave onDragOver onDragStart onDrop onMouseDown onMouseEnter onMouseLeave   
onMouseMove onMouseOut onMouseOver onMouseUp   

Import syntax:   
Here are the docs for import.

`import React from 'react'`
The above is a default import. Default imports are exported with export default .... There can be only a single default export.

`import { Component } from 'react'`
But this is a member import (named import). Member imports are exported with export .... There can be many member exports.

You can import both by using this syntax:

`import React, { Component } from 'react';`
In JavaScript the default and named imports are split, so you can't import a named import like it was the default. The following, sets the name Component to the default export of the 'react' package (which is not going to be the same as React.Component:

`import Component from 'react';`


## Links:   
https://reactjs.org/docs/faq-styling.html   
https://codeburst.io/4-four-ways-to-style-react-components-ac6f323da822   
https://upmostly.com/tutorials/react-onhover-event-handling-with-examples   
https://reactjs.org/docs/handling-events.html
https://www.w3schools.com/howto/howto_css_modals.asp   
https://www.codespot.org/css-hover-effects/   
https://www.joshwcomeau.com/react/boop/#introduction   