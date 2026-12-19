Modules: A piece of program that specifies which other pieces it relies on, and which other pieces it provides to another modules to use.

The central idea of this chapter is that good modular design isn't just about splitting code into files. It's about defining clear interfaces, controlling dependencies, and making modules easy to reuse and combine.

Modules:
- interfaces: what module expose to another modules.
- dependencies: other modules that the module relies on to work.
## ES modules
JavaScript originally didn't have built-in module system and Scripts shared the global scope.
if we have two files, and there load in the same environment as a regular script, there will share the global scope.

since ECMAScript 2015:
- Modules: Each module has its own scope.
- Encapsulation: internal implementation details can remain private while selected functionality is exposed. 

```js
//add.js
export function add(a, b){
	return a + b;
}

// app.js (main)
import { add } from './add.js'
console.log(add(2,4)) //output: 6

```

- A module can have multiple named exports, but only one default export.
```js
//add.js
export default function add(a, b){
	return a + b;
}

// app.js (main)
import add from './add.js' // you can name the exported module as you like
console.log(add(2,4)) //output: 6
```

- Importing all exports using `*`

module names are resolved differently depending on the environment:

| Environment | Module resolution            |
| ----------- | ---------------------------- |
| Browser     | Web addresses (URLs)         |
| Node.js     | Files and package resolution |

| Static import                           | Dynamic import                             |
| --------------------------------------- | ------------------------------------------ |
| `import { add } from "./calculator.js"` | `import("./calculator.js")`                |
| Resolved during module loading          | Can be triggered during execution          |
| Must be at module top level             | Can appear inside conditions and functions |
| No Promise returned                     | Returns a Promise                          |
## Packages
a package is a piece of code that can be distributed and installed.
A package may contain:
- One or more modules.
- Information about the other packages it depends on.
- Documentation explaining how to use it.
## CommonJS modules
Node.js used CommonJS from the beginning.
In commonJS modules we use: `exports` and `require()`

```js
//calculater.js
exports.add = function (a, b){
	return a + b;
}

//app.js
const calculater = require('./calculater.js')

console.log(calculater.add(2, 3)); // output: 5
```

What happens:
1. `exports.add` adds a property named `add` to the module's `exports` object.
2. `require("./calculator.js")` loads the module and returns its interface.
3. We store that returned interface in `calculator`.
4. We access the exported function through `calculator.add()`.

There are three important operations:
1. Wrapping: The loader wraps the module's code inside a function to create a private scope.
2. Execution: It passes `require` and `exports` to that function and executes it.
3. Caching: It stores the module's exports so that the same module doesn't need to be loaded multiple times.

```js
const calc1 = require('./calc.js')
const calc2 = require('./calc.js')

console.log(calc1 === calc2) //true
```
Both variables reference the same exports object 

## Building and Bundling
Building:
- The problem is that the environment running the code (such as a browser) might not understand the syntax being used.
- The solution is to compile or translate the code into JavaScript that the target environment can execute.
Bundling
- The problem: Too many JavaScript files can slow down loading a web application, network overhead.
- The solution is a Bundler: a bundler combines multiple JavaScript modules into one large file before publishing the application.

Minifiers reduce JavaScript file size by:
1. Removing comments and unnecessary whitespace.
2. Renaming bindings to shorter names.
3. Replacing code with shorter equivalent code.
## Module Design 
> There is no single correct way to organize a program.

Design principles:
1. Ease of use — Simple and predictable interfaces
2. Focused modules — Doing one thing well
3. Favor functions over unnecessary stateful objects
```js
// Stateful object approach
const reader = new INIReader();
reader.load(text);
const result = reader.getResults();

// Function approach
const result = parseINI(text);
```
4. Use familiar data structures when possible
5. When should you organize your modules?
