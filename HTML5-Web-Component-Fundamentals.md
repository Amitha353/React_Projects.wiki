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

#### Extending Custom Elements is also possible.
* XFooProto can be extended by XFooExtended
  `var XFooProto = Object.create(HTMLElement.prototype);`
  `document.registerElement('x-foo');`
  `document.body.appendChild(new XFooProto());`

  `var XFooExtended = document.registerElement('x-foo=extended', {`
    `prototype: XFooProto,`
   `extends: 'x-foo'`
  `});`

#### Four Ways To Instantiate Custom Elements
1. Markup
    `<pluralsight-comment>`
2.  new operator
     `var comment = new PluralsightComment();`
##### Here we need to use the createElement method to instantiate the element and append it to the DOM.
3.  createElement
     `var comment = document.createElement('pluralsight-comment);`
##### Require to append it to the DOM separately.
4. innerHTML
   `el.innerHTML = <pluralsight-comment />`
##### Need to utilize the innerHTML method to add the custom element to the page.
###### Web Component 4 (Instantiate Custom Elements)

### Three Ways to Instantiate Extended Custom Elements
1. Declare in markup
`<button is="super-button">`
   * superButton is extending the button native HTML element.
   * Is a relationship.
2. Javascript
   `var button = document.createElement('button','super-button');`
   * 1st parameter - 'button' -> element want to extend.
   * 2nd Parameter - 'super-button' -> extension to apply to the base HTML element.
3. New Operator
   `document.body.appendChild(new SuperButton());`
##### Web component 5 -> Instantiate Extended Custom Element 
* Can create custom element.
* As well as extend native HTML element.
* Means to make custom elements act and feel fully native.

#### Lifecycle Callback Methods
* 4 methods.
* These methods provide hooks that allow injecting behavior, performance cleanup, or initializing the element through the lifecycle.
* Optional
* These custom elements allow the custom element to feel native.
   * `createdCallback` -> Instance is created
   * `attachedCallback` -> Instance inserted into DOM.
   * `detachedCallback` -> Instance removed from DOM.
   * `attributeChangedCallback` -> Attributes are added, removed , or updated.   
###### Web component-6 (callback methods)

#### Namespacing Approaches
* dashes
* Prefix tag names with unique namespaces to avoid naming conflicts.
- `Company Name`, `Brand Name`, `Application Name`, `GitHub Username`;

### Module 4
#### Shadow DOM Fundamentals
* Helps solve:
  1. Accidentally styling others parts of the page.
  2. Avoid other people accidentally styling our component.
  3. Hide our markup from accidental manipulation.

#### Two DOM(Document Object Model)
1. Light DOM:
 * Developer tools -> elements tab -> elements.
2.  Shadow DOM:
  * The DOM that hides away complexity.
3. Logical DOM:
  * Umbrella term -> Light DOM and Shadow DOM together.

#### Shadow DOM is Already Used Today
 `<input type="range">`
    `<video controls width="250"></video>`
 `<input type="date" />`
* All these elements utilize Shadow DOM to hide their complex markup and styling.
###### Web component 7 (Native HTML Elements)

#### Shadow DOM Hacks
* Shadow DOM encapsulates DOM Subtrees and styles.(Thus far most HTML pages have had a single tree of DOM elements, all connected to a shared root, HTML tag).
* Shadow DOM gives the power to define DOM Subtrees, little pieces of DOM that can't be traversed through traditional selectors
1. iframes
  * iframes are commonly used to assure separate scope and style.
  * Google's map and YouTube video.
   `<iframe>`
  * It is a popular hack to get Shadow DOM like behavior without actually having support for Shadow DOM.
  * iframe is designed to embed another full document within the current HTML document.
  * Here the parent DOM and iframe's documents are separate and in order to access the iframe's DOM to access the values looking required. (iframe is clunky to read.)
  * On the otherhand web components offer an elegant way to expose a clean API for accessing values of custom elements.
  * Shadow DOM is like an iframe but more user-friendly.
  * iframe are undescriptive.(Imagine creating a page using a set of five iframes each contains one component. Each component would need a separate URL to host the iframe's content).
  * Iframe -> excessive encapsulation. No clean API.
  * Clunky to read.
 * Undescriptive.
 * Excesssive encapsulation.
 * No clean API.
2. Canvas
  `<canvas>`
  * The canvas tag allows to create rich interactions via a vector-based API. 
  * Items rendered in a canvas tag are hindered by low accessibility.
  * Search Engine Optimization (SEO) issues.
  * Can't easily compile.
  * Can't extend existing elements. 
  * Canvas was created as a drawing application.

#### Create a Shadow DOM
* Simple 3 step process
   1. Select shadow host
    (Shadow host is an element in the Light DOM that will wrap the shadow-root.)
   2. Create a shadow root.
   3. Add elements.
       * innerHTML (accepts a string of markup and appends it to the DOM);
       * appendChild (appends a element to a given parent). 
##### Web component- 8 (Shadow DOM)

#### Shadow DOM concepts
* Shadow DOM Host
 * It is an element in the Light DOM that is hosting our Shadow DOM.
  `<html>`
    `<head>...</head>`
    `<body>`
       `<div id="shadow-host">`
          `#shadow-root`
              `<h1>Hello World from Shadow DOM!</h1>`
       `<div>`
    `</body>`
  `</html>`

* Shadow Boundary
   - Ordinary CSS selectors inside shadow root only match/style the Shadow DOM.
   - Styles in the Shadow DOM don't cross-over the Shadow Boundary. There are a few exceptions.
   - The shadow boundary exists in the shadow-root.
   - The shadow Boundary is a concept no actual manifestation of the Shadow Boundary. Boundary between the Light DOM and the Shadow DOM.
   - Barrier that separates the light DOM from the Shadow DOM.
   - Encapsulated DOM Subtree.
   - Keeps styles in main document from styling the Shadow DOM and vice-versa.

### Benefits of Shadow Boundary Benefits
* Simpler Selectors
* Simpler Markup
* Enhanced Readability
* Avoids Accidental Styling
 `<style>`
  `#employees ul.developer { color.red }`
 `</style>`
 `<style>`
   `body { color: red }`
 `</style>`

#### ShadowRoot DOM Methods
* Elements in the shadow DOM are encapsulated.
* Hence normal DOM methods won't find any elements that are in the Shadow DOM. Can use the innerHTML property to access the content.
  * `getElementById()`
  * `getElementsByClassName()`
  * `getElementsByTagName()`
  * `getElementsByTagNameNS()`
  * `querySelector()`
  * `querySelectorAll()`

##### Web component -9 (ShadowRoot DOM Methods)

#### JavaScript Encapsulated within the Shadow DOM
* DOM elements are encapsulated and can't be traversed and manipulated by traditional APIs.
* Javascript within Shadow DOM is not encapsulated. The Shadow DOM javascript will be attached to the window element.
* The markup inside the ShadowDOM is protected from manipulation via Javascript in the Light DOM, just because the Shadow DOM Subtree can't be traversed via traditional selectors.

##### Web Component - 10 (Shadow DOM Javascript is not encapsulated)

#### Shadow DOM Insertion Points
* `<content>` -> creates an insertion point in the shadow DOM. 
* `<content>` tag - a way to create a declarative API for Shadow DOM - since the selector looks for images that are in the Light DOM of the shadow.
   `<content select="img">`  - inserts images
  * If more than one selector matches given piece of content in the shadow host. Then the first one to match wins.
  * `<content>` -> empty content tag - insert anything not already inserted.

##### Web Component - 11 (Shadow DOM Insertion Points with <content>)

#### Insertion Points vs Distributed Nodes
* These are related but separate concepts.
* `<content>` creates an insertion point. Elements from the Light DOM can be distributed alongside the shadow DOM.
* Elements inserted at this insertion point are called 'distributed nodes'. These elements are merely displayed at the insertion point and are not actually inserted into the Shadow DOM. 
* Distributed nodes are merely displayed at the insertion point. They are not actually inserted into the shadow DOM.
* The Distributed Node remains part of the Light DOM.
* Can't traverse into distributed nodes.
  `<content></content> ` 
(Any content that is distributed here can't be traversed (with traditional APIs at least)).

##### Web Component - 12 (Traversing Distributed Nodes)

#### Supported <content> Selectors
* Type selector - `<content select="p"></content>`
* Class selector - `<content select=".target"></content>`
* Attribute selector - `<content select="input type=[text]"></content>`
* ID selector - `<content select="#target"></content>`
* Negation pseudo-class - `<content select=":not(.ugly)"></content>`
* Universal selector - `<content></content>`

##### Web Components 13 (Content Selectors)

#### Shadow Insertion Points
* As custom elements get more complicated, it can be constraining to utilize a single Shadow Root.
* `<shadow>` is similar to <content>, but <shadow> is also used for hosting other shadow trees.
* `<shadow>` allows to declare Shadow DOM insertion points within the Shadow DOM.

##### Web Component 14 (Shadow Insertion Points with <shadow>)

### Import
* Use the link tag
 `<link rel="import" href="stuffToImport.html>`
 `<link rel="import" href="http://othersite.com/import.html">`