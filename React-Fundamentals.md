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