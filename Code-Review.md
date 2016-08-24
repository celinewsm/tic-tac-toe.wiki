# Tic-Tac-Toe Grading Rubric

## HTML
- [X] proper DOCTYPE, html, head, and body tags
- [X] good indentation
- [X] each id is only used once
- [X] classes are applied on elements
- [X] links to CSS file, doesn't use `style` attribute
- [X] links to JS file, doesn't embed JavaScript (**Nicely done** by placing the js at the end of the page!)

## CSS
- [X] good indentation
- [X] sensible id, class names
- [ ] no redundancy. Redundant styles are extracted as classes.
```
// your box ids are repetitive and you had to write more code. 
// Instead of writing like this,

.
.
.
#r1c1{
  border-right: solid black 2px;
  border-bottom: solid black 2px;
}

#r1c2{
  border-right: solid black 2px;
  border-bottom: solid black 2px;
  border-left: solid black 2px;
}

// make them into classes and apply them to each box div, like this,

.bdr-right { border-right: solid black 2px; }
.bdr-left { border-left: solid black 2px; }
.bdr-top { border-top: solid black 2px; }
.bdr-bot { border-bottom: solid black 2px; }

// in html 

<div class="box .bdr-right .bdr-left .bdr-bot" id="r1c1"></div>

// if you're only using your id for applying css, 
// you can also remove the id's. 
```

## JavaScript
- [X] no syntax errors
- [X] good indentation
- [X] good variable names
- [ ] minimal global variables
- [X] handles DOM loading without problems
- [ ] functions have good scope (variables aren't declared outside functions)
- [ ] functions use parameters
- [X] functions are used to reduce redundancy
```
// your definition of variables can be a lot better. 
// Its generally better to place functions in the local scope
// Only place functions in the global scope if it necessary
// instead of this

var selected;
function selectSymbol() {
    selected = this.getAttribute("id");
.
...

// you should declare like this 

function selectSymbol() {
    var selected = this.getAttribute('id');

// also if you pass in parameters to functions, 
// it becomes a lot easier to declare local scopes
// and pass around variables. Limiting the instantiation of 
// global variables. Try passing around arguments.

```

## Gameplay Requirements
- [X] clicking on a box sets X or O
- [X] alternating clicks switches between X and O
- [X] X and O boxes display as different colors
- [X] a cell is not replayable after it's marked
- [X] a reset button clears the board (does not refresh the page)

## Overall Design
- [X] one function handles click events for all boxes
- [ ] gather user input from `<input>` tags, not `prompt()`
- [X] display messages in HTML, not using `alert()`
```
// awesome use of css to replicate alert!
// you did not use input tags
```

## Bonus
- [X] displays current turn
- [X] able to detect wins
- [X] win detection uses a helpful parameterized function
- [ ] includes a simple AI

## Licensing
All content is licensed under a CC­BY­NC­SA 4.0 license.
All software code is licensed under GNU GPLv3. For commercial use or alternative licensing, please contact legal@ga.co.
