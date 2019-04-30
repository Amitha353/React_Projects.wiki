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