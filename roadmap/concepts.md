# Required Concepts

## HTML

### Core HTML Structure

* HTML document structure

  * `<!DOCTYPE html>`
  * `<html>`, `<head>`, `<body>`
* Metadata

  * `<meta charset>`
  * `<meta viewport>`
* Linking external files

  * `<link rel="stylesheet">`
  * `<script src="...">`

### Common HTML Elements

* `<div>`
* `<section>`
* `<header>`, `<footer>`
* `<main>`, `<aside>`
* `<span>`
* `<h1>`-`<h6>`
* `<p>`
* `<strong>`, `<em>`
* `<ul>`, `<ol>`, `<li>`
* `<img>`
* `<button>`
* `<input>`
* `<form>`

### Attributes

* `id`
* `class`
* `data-*` attributes (important for chess squares)
* `src`, `alt`
* `type`, `value`
* `disabled`

+ Know the difference between global attributes, event attributes, and tag specific attributes.

---

## CSS

### CSS Basics

* CSS syntax
* Selectors

  * Element selectors
  * Class selectors
  * ID selectors
  * Attribute selectors
  * Descendant selectors
* Properties
* Cascade and specificity
* Inheritance

### Box Model

* Content, padding, border, margin
* `box-sizing`
* Width and height

### Layout Systems (Critical)

#### Flexbox (mandatory)

* `display: flex`
* `flex-direction`
* `justify-content`
* `align-items`
* `gap`
* Flex containers vs flex items

#### Grid (mandatory for chessboard)

* `display: grid`
* `grid-template-columns`
* `grid-template-rows`
* `repeat()`
* `gap`

### Positioning

* `position: static`
* `relative`
* `absolute`
* `fixed`
* `sticky`
* `z-index`

### Styling

* Colors (`rgb`, `hex`, `hsl`)
* Fonts (`font-family`, `font-size`, `font-weight`)
* Backgrounds (`background-color`, `background-image`)
* Borders and shadows
* Transitions and animations

### Responsive Design

* Media queries
* Mobile-first design
* Responsive units (`px`, `%`, `rem`, `vh`, `vw`)

### UI States

* `:hover`, `:active`, `:focus`
* Conditional classes (via JavaScript)
* Highlighting squares and pieces

### CSS Architecture

* Naming conventions (BEM or simple conventions)
* Reusable classes
* Separation of concerns

---

## JavaScript

### Variables

* `let`, `const`
* Scope (global, block, function)

### Data Types

* String
* Number
* Boolean
* Null
* Undefined
* Object
* Array

### Operators

* Arithmetic operators
* Comparison operators
* Logical operators
* Assignment operators

### Control Flow

* `if`, `else`, `else if`
* `switch`
* Loops:

  * `for`
  * `while`
  * `for...of`
  * `for...in`

### Functions

* Function declarations
* Function expressions
* Arrow functions
* Parameters and return values

### Arrays

* `push`, `pop`, `shift`, `unshift`
* `map`, `filter`, `forEach`, `find`

### Objects

* Key-value pairs
* Nested objects
* Object methods

### Data Structures for Chess

* Board representation (2D array or object)
* Piece representation
* Game state representation

### Selecting Elements

* `document.getElementById`
* `document.querySelector`
* `document.querySelectorAll`

### Modifying Elements

* `innerHTML`
* `textContent`
* `classList.add/remove/toggle`
* `style`

### Creating and Removing Elements

* `document.createElement`
* `appendChild`
* `removeChild`

### Event Types

* `click`
* `mousedown`, `mouseup`
* `dragstart`, `dragend` (optional)
* `keydown`

### Event Handling

* `addEventListener`
* Event object
* Event bubbling and delegation

### State Management (Core Concept)

Understand:

* What “state” means
* UI state vs game state
* Single source of truth
* Updating UI based on state changes

Examples:

* Selected piece
* Current player
* Board position
* Game status

### JavaScript Modules

* `export` and `import`
* Splitting code into files

### Asynchronous Concepts

* Callbacks
* Promises
* `async` / `await`

### APIs

* `fetch()` for HTTP requests
* JSON parsing (`JSON.stringify`, `JSON.parse`)

### WebSockets

* Connecting to a socket server
* Sending messages
* Receiving messages
* Handling events

Example concepts:

* `socket.on`
* `socket.emit`
* Connection states

### Integration with Backend

* REST APIs
* Endpoints
* HTTP methods (`GET`, `POST`)
* Request and response
* Error handling

### Error Handling and Debugging

* `console.log`
* `console.error`
* Try/catch
* Browser DevTools
* Reading error messages

---
