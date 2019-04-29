### 5 Problems
* Undescriptive Markup
   * GMAIL, TWITTER, Stackoverflow.
   * div soup.
##### Semantic Web - Helps convey the meaning of the content.Generic div-tag contain no meaning.
* Style Conflicts
   * Avoiding style conflicts requires highly specific CSS selectors.
   * Use of !important to force styles.
   * No guarantee another style won't conflict.
* No Native Template
   * No native means to import HTML and use the template.
   * Need to use <script type="text/html">
   * Third party libraries.
   * These approaches don't use native DOM and could cause cross-site scripting issues.
   * Also store HTML in hidden DOM elements and manually extract it.
   * Additionally use iframe's to get separate scope and styling.
* No bundling
   * Hard to bundle -> CSS, JS and HTML together.
   * Order must be inserted.
   * All dependencies must be referenced.
* No standard
   * Various vendors, libraries have their specific means to develop and solve issues.
   * jquery, bootstrap, extJs, Angular, etc.
   * Highly selective -> selectors.

### Webcomponents -> Powerful standards-based solution.