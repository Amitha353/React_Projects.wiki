### React
* Open-source javascript library to create rich user interfaces that run on users web browsers.
* Focus is on "rendering" and "event-handling".
* Rendering - conversion of data that describes the state of the user interface into document object model objects that browser uses to produce user interface that user can interact with. (state data -> DOM).
* Rendering is common in view engines like - Handlebars or ASP .NET raise.
* Event-handling - lets programmer detect when a user interacts with their program to specify how the program should respond.
* Influence from functional programming - modeling components as functions, programming by transforming values, and separating the calculations of UI changes from the application of those changes.
* One-way data flow - enforces symmetry between the UI model and the rendered user interface.
* Virtual DOM - Javascript object model that react uses to calculate user interface changes. React can free the programmer from tracking individual UI changes and be fast.
* Vanilla JS for templating.
* Declarative -  React application is a set of components, each of which declaratively defines a mapping between some states and the desired user interface. The interface is only changed by changing the state.
* Composable components - React components are self-contained units of functionality. They publish a simple interface that define their inputs as  properties and their outputs as callbacks. By implementing interfaces, React components can be freely nested within each other.

### React environment
* Required to use React with the build system.
* The build system process many JavaScript files written with modern JavaScript such as ES2016 and React's JSX syntax and convert them into a format that could be loaded into browsers.
* "create-react-app" defacto standard - it is a quality build system, but the application of bootstraps is extremely simple, lacking the functionality necessary for real-world applications like "state management" and "routing". Therefore, require to add more libraries on top.

### Setting Environment
* npm install -g create-react-app
* create-react-app click-counter
* cd click-counter -> npm start

### Advantages
* A React application is a tree of React components.
* A React component is a function that converts a model object into a piece of user interface.
* Speed, due to separation of tracking UI changing and logic.
* Simple model for server-side rendering.

### Disadvantage
* Library - limited in scope.
* Productivity - simple & correct.
* Complex tooling - build process - js -> JSX, packaging into scripts that works with browsers.

### Architecture
* A React application is a composed set of components. Each component has the design as shown below.
* Props / State -> Render  -> DOM
* Inputs to a component are props and states. The difference between the two is that state can change.
* Flow of data - is all in one direction. From the model via render function to the document object model.
* Props and States represent the "model".
* The DOM is a result of rendering the model.
* Changing the model results in changing the DOM. For the same input model the DOM is the same.
* Once the DOM is rendered, it can generate events which feedback into the component state and trigger another render cycle.
* Props/State ->  Render  -> DOM -> (events) - State
* React maintains it's own document obstruction. A component's render function updates the fake document object model known as the Virtual DOM which is extremely fast. React framework compares it's fake document object model to the current state of the real document object model and update the real document object model in the most efficient way possible.

### React vs Angular
#### React
* Renders UI and handles events.
* Uses Javascript for view logic.
* Javascript/Typescript
#### Angular
* A complete UI framework.
* Custom "template expression" syntax - *, [],(), {{}}, $.
* Typescript

### Components
* A react application or widget is built from a set of components.
* Every react application has a single root component. The root component contains other components that in turn contain more components all organized into a tree.
* Each component corresponds to an element in the DOM. The component is responsible for rendering the content of the element and handling any events that occur within it.
* Components can be nested within one another - "Composing Components" - leads to reusability.
* Nested components lead to nested DOM nodes.
* The outer component owns the inner component.

### Defining components
`function Hello(props) {`
   `return <h1>Hello at {props.now}</h1>`
`}`
* simple react definition.
* function returns JSX, special syntax.
* React needs to compile JSX to Javascript.
### Rendering a Components
`import ReactDOM from 'react-dom';`
`import React from 'react';`

`function Hello(props) {`
   `return <h1>Hello at {props.now}</h1>`
`}`

`ReactDOM.render(<Hello now={new Date().toISOString()} />, document.getElementById('root'));`
* The first argument to render is the JSX expression.
* The second argument to render function is a DOM element.
* The react component will be inserted into this DOM element.
* Result : `Hello at 2019-04-24T01:42:55:859z`

### Props
* JSX can represent two types of elements.
* React elements can represent DOM tags like div - written in lowercase, attributes passed on these elements are set on rendered DOM nodes.

`<div id="mydiv"></div>`
* User-defined elements must have an identifier starting with uppercase, attributes are set as a single object.
`<Sum a={4} b={2}/>`
`function Sum(props) {`
 `return <h1>`
      `{props.a} + {props.b} = {props.a + props.b}`
 `</h1>`
`}`
`ReactDOM.render(<Sum a={4} b={2}/>, document.getElementById('root'));`

### Class Components
* React Components have two ways to representation.
1. function - shown above
2. class

`class Sum extends React.Component {`
   `render() {`
      `return <h1>`
         `{props.a} + {props.b} = {props.a + props.b}`
      `</h1>;`
  `}`
`}`
`ReactDOM.render(<Sum a={4} b={2} />, document.getElementById('root'));`

### Component Lifecycle
* React class components enable to override lifecycle methods if required to perform operations at particular times in a component's lifecycle.
#### Mounting
1. constructor
2. componentWillMount
3. render
4. componentDidMount

#### Updating
1. componentWillReceiveProps
2. shouldComponentUpdate
3. componentWillUpdate
4. render
5. componentDidUpdate

### States
* It's an alternative way for components to hold data. Alternative component data container.
* Props are values passed in from components parents.
* State is local, mutable data that can be created and modified within the component.
* With state is to be used then component must be in a "class" format.
* Need to use the setState function to update the state value rather than directly updating the value.

### setState
* The setState method merges the new state with the old state.
* All of the previous state remains unless overwritten.
* It changes the state of the component and also causes the component to be re-rendered.
* For performance reasons setState calls are batched. There is no guarantee  that the state change will occur immediately.

`prev State = {a:1, b:2} `
`next State = {b:3, c:4}`
`current state = {a:1, b:3, c:4}`

### Prop Validation
* React components can validation the props being passed by defining "PropTypes" object.
* PropTypes specifies the allowed value for each key. (run-time validation).
* Runtime validation
`import PropTypes from 'prop-types';`

`function Sum(props) {`
   `return <h1>`
     `{props.a} + {props.b} = {props.a + props.b}`
    `</h1>`
`}`

`Sum.propTypes = {`
`a: PropTypes.number.isRequired,`
`b: PropTypes.number.isRequired,`
`}`
`ReactDOM.render(<Sum a={4} b={2}/>, document.getElementById('root'));`

* Typescript and Flow - superior for associating types with the data.

### Testing Components
* Jest - testing framework.

`describe("When setting up testing", () => {`
   `it("should fail", () => {`
       `expect(1 + 1).toBe(3);`
  `})`
`})`

`* npm test`
`* install enzyme `
`(npm i --save-dev enzyme enzyme-adapter-react-16)`

### JSX
* It is an external domain specific language optimised for generating XML-like documents.
* It supports xml-like syntax in Javascript.
* The JSX transformer preprocesses the JSx and converts each element into its javascript function call. 
* Each JSX react element is converted into a call to react.

#### JSX
`<Sum a={4} b={3} />`
#### JavaScript
`React.createElement(`
 `Sum,`
 `{a:4, b:3},`
 `null`
`)`
* 1st element -> react components
* 2nd argument -> props collected as objects.
* 3rd element -> children of the react component.

#### JSX
`<h1>`
  `<Sum a={4} b={3} />`
`</h1>`
#### JavaScript
`React.createElement(`
 `'h1',`
  `null,`
  `React.createElement(`
   `Sum,`
   `{a:4, b:3},`
   `null  )`
`)`

### Props in JSX
* JSX attributes become component props
`<Hello now={new Date().toISOString()} />`
* Hello -> React component
* now -> JSX attribute
* {new Date().toISOString()} -> JSX attribute expression.

`<Hello now="Literal supplied to attributes" />`

### Unescaping Content
`function DangerContainer(props) {`
 `return <p dangerouslySetInnerHTML={{__html:props.dangerous}} />;`
`}`

`ReactDOM.render(<DangerContainer dangerous="<strong>HELLO</strong>" />, document.getElementById('root')`
`);`

### Child Expressions and Elements
`function Sum({a,b}) {`
  `return <h1>{a} + {b} = {a + b}</h1>;`
`}`

`function ConditionalDisplay(props) {`
  `return (<div>`
      `{props.isVisible ? props.children : null}`
  `</div>);`
`}`
`ConditionalDisplay.propTypes  = {`
  `isVisible: PropTypes.bool.isRequired`
`};`

`const state = {`
  `showSum: true`
`};`

`function render() {`
  `ReactDOM.render(<ConditionalDisplay isVisible={state.showSum}>`
                  `<h1>A <span>Sum</span></h1>`
                    `<Sum a={4} b={2} />`
                  `</ConditionalDisplay>,`
    `document.getElementById('root')`
  `);`
`};`

`setInterval(()=> {`
  `state.showSum = !state.showSum;`
  `render();  `
`}, 2000);`

### Events
* React provides a normalized event abstract called SyntheticEvents.
* Dom events are the events that receive a react SyntheticEvents objects.

#### preventDefault
* Stop the browser from doing what it would normally do.
`<input type="checkbox" \nonClick={(e) => { e.preventDefault(); }}/>`

### Component Events
* Domain events
* Higher abstraction compared to browser events
* Call a function prop
* Data is sent out of the component

### Ref
* It is a way of accessing the underlying DOM elements that are wrapped by React components so that they can be modified imperatively.
* It breaks reacts declarative rendering power.
* 4 APIs
  * findDOMNode
  * getDOMNode
  * callbackRef
  * createRef()
* Refs are used commonly in the class constructors of react components.
* In the render method, the ref prop is associated with a DOM element.
* Use the element is the various lifecycle hooks.

### Model-view-intent Architecture
* Client side architecture design.
* It has three components
  * Model - object that completely describes the state of the user interface.
  * View - function that transforms the model into the user interface. Model is input to the view function and user interface is the output of the view function.
  * Intent - User interface produces intent when user interacts with the UI.
* It is a finite state machine.

### State Container
* Component that holds the model and controls updating to the model.
* Redux - quality state container.