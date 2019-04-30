### 5 Problems
1. Undescriptive Markup
   * GMAIL, TWITTER, Stackoverflow.
   * div soup.
##### Semantic Web - Helps convey the meaning of the content.Generic div-tag contain no meaning.
2. Style Conflicts
   * Avoiding style conflicts requires highly specific CSS selectors.
   * Use of !important to force styles.
   * No guarantee another style won't conflict.
3. No Native Template
   * No native means to import HTML and use the template.
   * Need to use <script type="text/html">
   * Third party libraries.
   * These approaches don't use native DOM and could cause cross-site scripting issues.
   * Also store HTML in hidden DOM elements and manually extract it.
   * Additionally use iframe's to get separate scope and styling.
4. No bundling
   * Hard to bundle -> CSS, JS and HTML together.
   * Order must be inserted.
   * All dependencies must be referenced.
5. No standard
   * Various vendors, libraries have their specific means to develop and solve issues.
   * jquery, bootstrap, extJs, Angular, etc.
   * Highly selective -> selectors.

### Webcomponents -> Powerful standards-based solution.

### A Path to Standard components
* 1995 - Javascript -  Brendan Eich
* Browsers were inconsistent and JS was ignored.
* 2006 - JQuery - John Resig - Made working with DOM easier by providing abstractions over APIs. Interact with DOM elements.
* 2008 - JQuery UI, ExtJS - library - higher level reusable components - tabs, accordions, dialogs, etc. Add JS file to their page enjoy the rich components.
* 2011 - Kendo UI, Bootstrap - componentized CSS, powerful grids, sorting, pagination etc.
* Angular - Directives - powerful re-usable features.
* Ember, KnockoutJS.
* Today - Webcomponents
  - Powerful, standard-based solution
  - empower us with the existing solutions.

### Web Components:
* They are built using 4 new technologies:
    1. Templates
    2. Custom Elements
    3. Shadow DOM
    4. HTML 5 Imports
1. Templates  -> Inert, reusable markup
2. Custom Elements -> Define our own elements.
3. Shadow DOM -> Encapsulate markup & styling.
4. HTML 5 Imports -> Bundle HTML, JS,& CSS.

### http://jonrimmer.github.io/are-we-componentized-yet
#### Web components are the foundation and Polymer is the abstraction to the foundation.
* Analogous -> Javascript and jQuery.
  - Javascript is the foundation and jQuery is the abstraction over the foundation.
  - WebComponents -> foundation and polymer is the abstraction.

### Benefits of Web Components:
1. Descriptive Markup. 
`<bill-app> <bill-header> <bill-body> <bill-nav> <bill-avatar>`
2. Needn't start from 0.
3. Easily replaced and upgraded.
4. Fewer integration mistakes.
5. Clearer interface / API.

## Template
* Thus far there have been 2 non-standardized approaches to Templates.
#### 1. HTML in script Tags.
`<script type="text/custom-name-here">`
* Nothing inside the tag runs or renders.
* It is not a part of the browser DOM.
* This approach stores the template as a string and uses the innerHTML for copying the template.
* This could lead to Cross-Site Scripting. An adversary can run their JS on your page, parsing arbitrary markup via innerHTML and utlizing templates.

#### Template Characteristics
1. Inert -> Does nothing until cloned - No content within it will be rendered until cloned.
2. Content of the template tag are hidden from Selectors
      `<template>`
         `<p id="p"></p>`
      `</template>`
  `document.getElementById('p')`; //null\n   
- Need to use the content property to access the element inside. useful design. avoids accidental selection and modifications of tags. 
3. Flexible Placement
* The template tag can be place anywhere.
  - `<head>`
  `- <body>`
  `- <frameset> `
  `- table`, etc
Be consistent.

#### Template Activation:
* 3 Step process:
1. Get a reference to the template.
 `var template = document.querySelector('#mytemplate');`
 `document.getElementById('#mytemplate');`
 `document.getElementByTagName('#mytemplate')`
2.  Use the import clone method to create a clone of the template's content.
 `var clone = document.importNode(template.content, true);`

* The template.content contains all the content, tag and is passed through the import node method.
* The second parameter -> Boolean. True -> perform a deepcopy, copy the descendents.
3. Add the content to the page as desired.
`document.body.appendChild(clone);`
* The expression syntax used in angular can be used here to. {{expression}}, While referring to elements/id/tags it easy to manipulate the data.

#### Nested Templates
* Must manually clone both the parent and child templates.
* Here the body and the header template must be individually cloned in order to activate the respective template.
`<template id = "header">`
   `<div>Header</div>`
   `<template id="body">`
         `<div>Body</div>`
   `</template>`
`</template>`

### Custom Elements
* Most websites today -> have deeply nested div tags.
* Semantic web -> helps convey the meaning of the content.

#### Advantages of descriptive markup:
* Conveys additional meaning
* Improves SEO (Search Engine Optimization). Search engines pay attention to heading -> provide an overview of the content.
* Enhances accessibility -> screen readers.
* speeds development and reduces the amount of markup and styling needed for desired outlook.
* Aids maintenance. Easier to read and navigate.
* Tags like <span> & <div> -> generic tags , but not standard, difficult to read and maintain.
`<google-map latitude="37.77493" longitude="-122.41942"></google-map>\n<google-map-directions startaddress="San Francisco" endaddress="Mountain View"></google-map-directions>`

#### Custom Elements:
1. Define custom HTML elements. Name must have a dash (-).
`<my-component>, <billing-form>`
2. Extending existing elements
* The elements can be extending using 'is'
* A simple text tag can be converted into search.
`<input type="text">`
`<input type="text" is="search">`

#### Registering Elements
* 3 step process
1. Need to define a prototype for the custom element
    * Created callback function. A shadow root is created for the element and utilize the desired template to populate the shadow root.
    * While creating custom elements, parameter passed -> 'HTMLElement.prototype'.  Since custom elements are derived from HTMLElement.prototype.
   * Exception. When using a native HTML element. Instead of HTMLElement.prototype -> replace it with the native HTML being extended.
 `var SlickTabs = Object.create(HTM LElement.prototype);`
 `var buttonTab = Object.Create(HTMLButtonElement,prototype);`

2. Register the new element via registerElement
`document.registerElement('slick-tabs');`

3. Use it! (Add to DOM or place tag on the page)
`document.body.appendChild(new SlickTabs());`
or use it on the HTML page
`<slick-tabs></slick-tabs>`