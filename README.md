<span class="bigTitle">Processing for Cats</span>
## A gentle introduction to coding through pictures, color, and motion <span class="right">![paw](images/paw-palette.svg)</span>
### *For cats who have never written a line of code, but have strong opinions about color*

"Processing" is the name of a whole family of tools built for exactly one purpose: letting artists, designers, and other visually-minded creatures write code that *draws things*, instead of code that manages spreadsheets. This tutorial uses **p5.js**, the JavaScript member of that family, which has one huge advantage for a page like this one: it runs directly in your browser, right here, with nothing to install. Every gray box below with a border around it is a real, live, running program &mdash; not a screenshot.

If you've never written a single line of code before, you're in exactly the right place. This page assumes nothing except that you can use a mouse and you appreciate a good visual pun.

Processing for Cats is released under the [CC0](https://creativecommons.org/publicdomain/zero/1.0/) license &mdash; do whatever you want with it.

*This is an unofficial, original tutorial written in the style of [JavaScript for Cats](https://github.com/max-mapper/javascript-for-cats) by [@maxogden](http://twitter.com/maxogden), and a companion to [HTML for Cats](https://github.com/lucanenni/html-for-cats) and [CSS for Cats](https://github.com/lucanenni/css-for-cats). Not a translation, not official &mdash; just more tribute, with more crayons.*

## Table of Contents

- [Don't be a scaredy cat](#scaredy-cat)
- [What even is "code"?](#what-is-code)
- [Meet your canvas](#canvas)
- [Shapes](#shapes)
- [Color](#color)
- [Variables](#variables)
- [setup() and draw()](#setup-draw)
- [Making things move](#motion)
- [Conditionals: bouncing off walls](#conditionals)
- [Mouse interaction](#interaction)
- [Loops](#loops)
- [Randomness](#randomness)
- [Functions](#functions)
- [Arrays, or: a whole clowder of them](#arrays)
- [Recommended reading](#recommended-reading)

## <a id="scaredy-cat" href="#scaredy-cat">#</a> Don't be a scaredy cat

Same deal as every other page in this series: nothing you do here can break anything, permanently or otherwise. The worst possible outcome of a coding mistake on this page is that a circle ends up the wrong color, or a shape flies off into the void and never comes back. Refresh the page and it's gone, like it never happened.

This matters more than usual for a page about *graphics*, because graphics code fails in extremely visible, often extremely funny ways. A misplaced minus sign won't crash your computer &mdash; it'll just make your circle fly upward into deep space instead of bouncing gently, and you'll immediately know something's off because you can *see* it. That instant feedback is exactly why Processing exists, and exactly why it's such a friendly way to learn to code in the first place. Programmers who work on invisible things (databases, servers, the software equivalent of plumbing) don't get this luxury. You do. Enjoy it.

## <a id="what-is-code" href="#what-is-code">#</a> What even is "code"?

Code is just a list of instructions, written in a language a computer can follow exactly, step by step, top to bottom. That's the whole secret. A recipe is code for a human cook. A knitting pattern is code for a pair of hands. This page is going to teach you a language called JavaScript, and specifically a *dialect* of it called p5.js that's built entirely around drawing.

The computer does not know what you *meant*. It only does exactly what you *typed*, which is either the most infuriating or the most delightful thing about programming, depending on the day. Type `ellipse(50, 50, 30, 30)` and you get a circle at position (50, 50) that's 30 pixels wide. Type `ellipse(50, 50, 300, 30)` &mdash; one digit different &mdash; and you get a long flat oval instead. The computer isn't being difficult. It's being exact, which is the one thing computers are extremely good at and cats are, contractually, not.

## <a id="canvas" href="#canvas">#</a> Meet your canvas

Every p5.js sketch starts by creating a **canvas** &mdash; a rectangular area to draw on, measured in pixels. You make one with `createCanvas(width, height)`:

```js
createCanvas(300, 200);
```

That gives you a drawing surface 300 pixels wide and 200 pixels tall. Here's the part that trips up literally everyone at first: **the coordinate system is upside down from what you learned in math class.** Position (0, 0) is the *top-left* corner, not the bottom-left. X still increases to the right, same as always, but Y increases *downward*, toward the bottom of the canvas. Think of it less like a graph and more like reading a page: you start at the top-left corner and count down and across from there.

```
(0,0) ────────────────► x increases
  │
  │     canvas
  │
  ▼
y increases
```

Every position and every shape from here on is described using this (x, y) pair. Get comfortable with it now &mdash; it'll save you a lot of "why is my circle at the bottom when I told it to go up" moments later.

## <a id="shapes" href="#shapes">#</a> Shapes

p5.js ships with a small set of basic shapes, each one a function you call with the numbers that describe it. An ellipse takes an x, a y, and a width and height:

```js
function setup() {
  createCanvas(300, 200);
}

function draw() {
  background(240);
  ellipse(150, 100, 80, 80);
  rect(20, 20, 60, 40);
  line(200, 20, 260, 60);
}
```

<div class="p5-demo" id="demo-shapes"></div>
<p class="p5-demo-caption">Live: an ellipse, a rectangle, and a line, drawn from that exact code.</p>

`ellipse(x, y, width, height)` draws an ellipse *centered* at (x, y). `rect(x, y, width, height)` draws a rectangle starting from its top-left *corner* at (x, y) &mdash; note the difference, it catches people constantly. `line(x1, y1, x2, y2)` connects two points. There's also `triangle()`, `point()`, and a handful of others, all following the same pattern: a function name, followed by the numbers that pin the shape down exactly where and how big you want it.

`background(240)` isn't a shape, but it behaves like one: it paints over the *entire* canvas with a flat gray, which is important, because without it every shape from every previous frame would just stay there forever. More on why that matters in a moment.

## <a id="color" href="#color">#</a> Color

By default everything is drawn in black on a white background, which is a look, but not usually the look you're going for. Two functions control it: `fill()` sets the color used to paint the *inside* of shapes, and `stroke()` sets the color of their *outline*. Both accept either one number (a shade of gray, 0 for black, 255 for white) or three numbers (red, green, blue, each from 0 to 255):

```js
function setup() {
  createCanvas(300, 200);
}

function draw() {
  background(20, 20, 40);
  noStroke();
  fill(255, 165, 0);
  ellipse(90, 100, 100, 100);
  fill(0, 200, 180);
  ellipse(210, 100, 100, 100);
}
```

<div class="p5-demo" id="demo-color"></div>
<p class="p5-demo-caption">Live: two ellipses, an orange one and a teal one, on a dark blue background.</p>

`noStroke()` turns the outline off entirely, which is usually what you want for flat, modern-looking shapes &mdash; without it, everything gets a default black border. There's also a fourth, optional number you can add to any color: transparency, from 0 (invisible) to 255 (fully solid). `fill(255, 165, 0, 100)` is the same orange as above, but see-through. You'll use that trick later.

## <a id="variables" href="#variables">#</a> Variables

A **variable** is a labeled box that holds a value, so you can refer to it by name instead of retyping the same number over and over &mdash; and, more importantly, so you can *change* what's inside the box later. You create one with `let`, followed by a name you make up, an `=`, and the value to store:

```js
let circleSize = 80;
let circleColor = 200;

ellipse(150, 100, circleSize, circleSize);
fill(circleColor);
```

The name is yours to choose (avoid spaces and starting with a number, but otherwise go wild). The point of a variable isn't really to save typing &mdash; it's that once something has a name, you can change the *one* place it's defined and have that change ripple everywhere it's used. That becomes essential the moment you want something to move, which is, conveniently, the very next section.

## <a id="setup-draw" href="#setup-draw">#</a> setup() and draw()

You may have noticed that every example so far has been wrapped in two functions called `setup()` and `draw()`. This is the heartbeat of every p5.js sketch, and it's worth understanding exactly what it does:

- **`setup()` runs exactly once**, right when the sketch starts. It's where you create your canvas and set up anything that only needs to happen a single time.
- **`draw()` runs over and over**, by default about 60 times *per second*, for as long as the sketch is alive. Every single one of those 60-times-a-second calls redraws the entire canvas from scratch.

That second point is the key to animation, and it's why `background()` shows up at the top of almost every `draw()` you'll ever write: without it, each frame would just pile new shapes on top of the last frame's shapes, 60 times a second, turning into an unreadable smear almost instantly. Clear the canvas, then redraw everything in its new position &mdash; 60 times a second, faster than your eye can catch the individual frames, which is the exact same trick a flipbook (or a cat's tail, mid-twitch) uses to fake smooth motion out of a series of still pictures.

```js
let x = 0;

function setup() {
  createCanvas(300, 150);
}

function draw() {
  background(240);
  x = (x + 2) % width;
  ellipse(x, 75, 40, 40);
}
```

<div class="p5-demo" id="demo-animate"></div>
<p class="p5-demo-caption">Live: a circle drifting rightward, forever.</p>

That `x = (x + 2) % width` line is doing two things. `x = x + 2` means "take whatever's currently in `x`, add 2 to it, and store that back in `x`" &mdash; each frame, the circle's position creeps 2 pixels further right. The `% width` part (called *modulo*) is a shortcut for "wrap back around to 0 the instant you'd go past `width`" &mdash; without it, the circle would just walk offscreen once and never come back, which is a perfectly valid but slightly less satisfying sketch.

## <a id="motion" href="#motion">#</a> Making things move

Now that you know `draw()` runs 60 times a second and variables can change between frames, "movement" is just: a variable that changes a tiny bit, every single frame. That's the entire trick, no matter how complicated the animation eventually gets. A ball falling is a `y` variable that increases a bit each frame. A pulsing circle is a `size` variable that goes up and down. A rotating shape is an angle variable that keeps climbing. Same idea, every time: change a number slightly, redraw, repeat 60 times a second.

## <a id="conditionals" href="#conditionals">#</a> Conditionals: bouncing off walls

The animation above wraps around the edge, but a more natural-looking motion is to *bounce* &mdash; and bouncing requires your sketch to make a decision. That's what an `if` statement is for: it runs a block of code only when some condition is true, and skips it otherwise.

```js
let x = 150;
let speed = 3;

function setup() {
  createCanvas(300, 150);
}

function draw() {
  background(240);
  x = x + speed;

  if (x > width || x < 0) {
    speed = speed * -1;
  }

  ellipse(x, 75, 40, 40);
}
```

<div class="p5-demo" id="demo-bounce"></div>
<p class="p5-demo-caption">Live: a circle bouncing between the left and right edges.</p>

Read that `if` line out loud: "if `x` is greater than the width, *or* `x` is less than 0, then...". The `||` symbol means "or". The moment the ball reaches either edge, `speed = speed * -1` flips its sign &mdash; a positive speed (moving right) becomes negative (moving left), and vice versa &mdash; and since `x` keeps changing by `speed` every frame, the ball starts heading the other way. There's also `&&`, meaning "and", for when *both* things need to be true at once. Cats, notably, respond to neither operator and will do what they want regardless of the conditions.

## <a id="interaction" href="#interaction">#</a> Mouse interaction

p5.js keeps two variables updated automatically, for free, at all times: `mouseX` and `mouseY`, the current position of the mouse cursor over the canvas. You don't set them yourself &mdash; just read them:

```js
function setup() {
  createCanvas(300, 200);
}

function draw() {
  background(240);
  fill(255, 100, 150);
  noStroke();
  ellipse(mouseX, mouseY, 50, 50);
}
```

<div class="p5-demo" id="demo-mouse"></div>
<p class="p5-demo-caption">Live: move your mouse over the box.</p>

For reacting to clicks rather than position, there's a special function called `mousePressed()` that p5.js automatically runs, once, every time you click &mdash; you never call it yourself, you just define what should happen inside it:

```js
let isOrange = true;

function setup() {
  createCanvas(300, 200);
}

function mousePressed() {
  isOrange = !isOrange;
}

function draw() {
  background(240);
  if (isOrange) {
    fill(255, 165, 0);
  } else {
    fill(0, 200, 180);
  }
  ellipse(150, 100, 100, 100);
}
```

<div class="p5-demo" id="demo-click"></div>
<p class="p5-demo-caption">Live: click the box to toggle the color.</p>

`isOrange` is a **boolean** &mdash; a variable that's only ever `true` or `false`, nothing else. The `!` symbol means "not", so `isOrange = !isOrange` reads as "isOrange becomes not-isOrange", which is a compact way of saying "flip it". `setup()`, `draw()`, and `mousePressed()` are all functions p5.js knows to look for and call automatically at the right moment &mdash; there are others (`mouseReleased()`, `keyPressed()`, and more) that all follow the same pattern.

## <a id="loops" href="#loops">#</a> Loops

Drawing one shape is easy. Drawing forty of them by copy-pasting `ellipse(...)` forty times, with forty slightly different numbers, is a special kind of tedium that programmers refuse to do on principle. A `for` loop repeats a block of code a set number of times, changing a counter each time through:

```js
function setup() {
  createCanvas(300, 200);
}

function draw() {
  background(240);
  noStroke();
  fill(120, 170, 220);

  for (let x = 20; x < width; x = x + 40) {
    for (let y = 20; y < height; y = y + 40) {
      ellipse(x, y, 25, 25);
    }
  }
}
```

<div class="p5-demo" id="demo-grid"></div>
<p class="p5-demo-caption">Live: a whole grid of dots, from eight lines of code.</p>

That `for (let x = 20; x < width; x = x + 40)` line packs three instructions into one: *start* `x` at 20, *keep going* as long as `x` is less than the canvas width, and *after each round*, add 40 to `x`. Put a second loop inside the first (a "nested" loop) and you get every combination of x and y &mdash; a grid, out of eight lines instead of forty separate ones. This is the actual point of loops: not just less typing, but a pattern that still works if you resize the canvas, change the spacing, or want 4 dots instead of 40 &mdash; you'd only ever need to change one number.

## <a id="randomness" href="#randomness">#</a> Randomness

`random()` returns a random decimal number, and it's one of the most-used functions in all of creative coding, because true randomness is what separates "computer-generated" from "hand-drawn and suspiciously precise". Called with no arguments it returns something between 0 and 1; called with one number, something between 0 and that number; called with two numbers, something between the two.

```js
function setup() {
  createCanvas(300, 200);
  background(240);
}

function draw() {
  noStroke();
  fill(255, 165, 0, 150);
  let x = random(width);
  let y = random(height);
  let size = random(5, 30);
  ellipse(x, y, size, size);
}
```

<div class="p5-demo" id="demo-random"></div>
<p class="p5-demo-caption">Live: random translucent dots, one new one per frame, forever.</p>

Notice `background(240)` moved into `setup()` this time, and it's *not* in `draw()` anymore. That means the canvas only gets cleared once, at the very start &mdash; every dot drawn after that just stays put, piling up frame after frame into a slowly-thickening speckle of paint. This is the same `draw()`-runs-60-times-a-second engine as every other sketch on this page; the only thing that changed is *what* gets redrawn versus what gets left alone. That one decision &mdash; clear every frame, or don't &mdash; is one of the most powerful creative choices available to you in Processing, and it costs nothing to try both ways and see which one you like better.

## <a id="functions" href="#functions">#</a> Functions

You've been *using* functions this whole time (`ellipse()`, `random()`, `fill()`), but you can also *write your own* &mdash; which matters the moment you want to draw the same complex thing more than once, at different positions or sizes, without retyping all the shapes that make it up every single time.

```js
function setup() {
  createCanvas(300, 200);
}

function draw() {
  background(240);
  drawCat(80, 110, 60);
  drawCat(210, 90, 40);
}

function drawCat(x, y, size) {
  noStroke();
  fill(90);
  triangle(x - size * 0.5, y - size * 0.3, x - size * 0.15, y - size * 0.9, x, y - size * 0.3);
  triangle(x + size * 0.5, y - size * 0.3, x + size * 0.15, y - size * 0.9, x, y - size * 0.3);
  fill(130);
  ellipse(x, y, size, size);
  fill(255);
  ellipse(x - size * 0.2, y - size * 0.05, size * 0.15, size * 0.15);
  ellipse(x + size * 0.2, y - size * 0.05, size * 0.15, size * 0.15);
  fill(20);
  ellipse(x - size * 0.2, y - size * 0.05, size * 0.06, size * 0.06);
  ellipse(x + size * 0.2, y - size * 0.05, size * 0.06, size * 0.06);
}
```

<div class="p5-demo" id="demo-function"></div>
<p class="p5-demo-caption">Live: one hand-written function, called twice, at two different sizes.</p>

`drawCat(x, y, size)` bundles up seven separate shapes &mdash; two ears, a head, two eyes, two pupils &mdash; into a single reusable unit. The `x`, `y`, and `size` inside the parentheses are **parameters**: placeholder names that get filled in with whatever values you pass when you *call* the function. `drawCat(80, 110, 60)` and `drawCat(210, 90, 40)` run the exact same seven lines of drawing code twice, but every position and measurement inside scales itself automatically based on those three numbers, because every single shape is written *relative to* `x`, `y`, and `size` instead of as fixed numbers. Change the function once, and every cat everywhere it's called gets the fix for free.

## <a id="arrays" href="#arrays">#</a> Arrays, or: a whole clowder of them

A group of cats is called a clowder, and if you want a whole clowder of *anything* &mdash; not just two, however many you feel like &mdash; you need an **array**: a single variable that holds a whole list of values instead of just one. Combined with everything else on this page (loops, functions, randomness), arrays are how you get from "one shape" to "a whole scene full of them", each one independent.

```js
let dots = [];

function setup() {
  createCanvas(300, 200);
  for (let i = 0; i < 12; i++) {
    dots.push({
      x: random(width),
      y: random(height),
      speed: random(1, 3)
    });
  }
}

function draw() {
  background(240);
  for (let i = 0; i < dots.length; i++) {
    let d = dots[i];
    d.x = d.x + d.speed;
    if (d.x > width) {
      d.x = 0;
    }
    noStroke();
    fill(120, 170, 220);
    ellipse(d.x, d.y, 14, 14);
  }
}
```

<div class="p5-demo" id="demo-array"></div>
<p class="p5-demo-caption">Live: twelve independent dots, each with its own speed and position.</p>

`let dots = []` creates an empty array. `dots.push({...})` adds one item to the end of it &mdash; here, each item is its own little bundle of `x`, `y`, and `speed` values, one per dot, all different, all set randomly in that first `for` loop inside `setup()`. Then `draw()` loops over the *entire array*, every single frame, updating and redrawing each dot based on its own personal speed &mdash; some drift lazily, some zip along, and every one of them is doing its own thing independently, from twenty-some lines of code total. This is the pattern behind nearly every particle system, flock, swarm, or crowd you'll ever see in generative art: one array, one loop, one function describing what a *single* item does, applied automatically to however many items you decide to put in the list.

## The End!

That's the whole toolkit: shapes, color, variables, the `setup()`/`draw()` heartbeat, motion, conditionals, mouse input, loops, randomness, functions, and arrays. Every generative art piece, every playful interactive sketch, every screen-saver-worthy pattern you've ever seen is built from some combination of exactly these ingredients &mdash; nothing more exotic than what's already on this page. The only thing left is to combine them in your own way.

Got a topic you wish this covered? Open an issue [on GitHub](https://github.com/lucanenni/processing-for-cats/issues).

### <a id="recommended-reading" href="#recommended-reading">#</a> Recommended reading

Processing for Cats skips a lot of detail that doesn't matter for getting started (cats have a well-documented attention span issue), but if you want to go deeper:

- [The p5.js reference](https://p5js.org/reference/) is the complete, official list of every function mentioned here and hundreds more.
- [The p5.js web editor](https://editor.p5js.org/) lets you write and run sketches instantly, right in your browser, with nothing to install &mdash; the natural next step after this page.
- [The Coding Train](https://thecodingtrain.com/) by Daniel Shiffman has hundreds of friendly, thorough video tutorials on exactly this material and far beyond it.
- [OpenProcessing](https://openprocessing.org/) is a huge public gallery of sketches, all with viewable, remixable source code.
- [Processing.org](https://processing.org/) is the original, Java-based sibling of p5.js, for when you outgrow the browser and want a full desktop environment.
- [JavaScript for Cats](https://github.com/max-mapper/javascript-for-cats) by [@maxogden](http://twitter.com/maxogden), for the general-purpose JavaScript that p5.js itself is built on top of.
- [CSS for Cats](https://github.com/lucanenni/css-for-cats) and [HTML for Cats](https://github.com/lucanenni/html-for-cats), if you want to give your sketches a proper home on a real web page.

<hr>

*Processing for Cats is an independent fan project, written for [@maxogden](http://twitter.com/maxogden)'s [JavaScript for Cats](https://github.com/max-mapper/javascript-for-cats) universe, with love and no official affiliation. Not affiliated with the Processing Foundation or the p5.js project either &mdash; just a big fan of both. Contributions and corrections are welcome on [GitHub](https://github.com/lucanenni/processing-for-cats).*

<script>
new p5(function(p) {
  p.setup = function() { p.createCanvas(300, 200); };
  p.draw = function() {
    p.background(240);
    p.ellipse(150, 100, 80, 80);
    p.rect(20, 20, 60, 40);
    p.line(200, 20, 260, 60);
  };
}, document.getElementById('demo-shapes'));

new p5(function(p) {
  p.setup = function() { p.createCanvas(300, 200); };
  p.draw = function() {
    p.background(20, 20, 40);
    p.noStroke();
    p.fill(255, 165, 0);
    p.ellipse(90, 100, 100, 100);
    p.fill(0, 200, 180);
    p.ellipse(210, 100, 100, 100);
  };
}, document.getElementById('demo-color'));

new p5(function(p) {
  let x = 0;
  p.setup = function() { p.createCanvas(300, 150); };
  p.draw = function() {
    p.background(240);
    x = (x + 2) % p.width;
    p.ellipse(x, 75, 40, 40);
  };
}, document.getElementById('demo-animate'));

new p5(function(p) {
  let x = 150;
  let speed = 3;
  p.setup = function() { p.createCanvas(300, 150); };
  p.draw = function() {
    p.background(240);
    x = x + speed;
    if (x > p.width || x < 0) {
      speed = speed * -1;
    }
    p.ellipse(x, 75, 40, 40);
  };
}, document.getElementById('demo-bounce'));

new p5(function(p) {
  p.setup = function() { p.createCanvas(300, 200); };
  p.draw = function() {
    p.background(240);
    p.fill(255, 100, 150);
    p.noStroke();
    p.ellipse(p.mouseX, p.mouseY, 50, 50);
  };
}, document.getElementById('demo-mouse'));

new p5(function(p) {
  let isOrange = true;
  p.setup = function() { p.createCanvas(300, 200); };
  p.mousePressed = function() { isOrange = !isOrange; };
  p.draw = function() {
    p.background(240);
    if (isOrange) {
      p.fill(255, 165, 0);
    } else {
      p.fill(0, 200, 180);
    }
    p.ellipse(150, 100, 100, 100);
  };
}, document.getElementById('demo-click'));

new p5(function(p) {
  p.setup = function() { p.createCanvas(300, 200); };
  p.draw = function() {
    p.background(240);
    p.noStroke();
    p.fill(120, 170, 220);
    for (let x = 20; x < p.width; x = x + 40) {
      for (let y = 20; y < p.height; y = y + 40) {
        p.ellipse(x, y, 25, 25);
      }
    }
  };
}, document.getElementById('demo-grid'));

new p5(function(p) {
  p.setup = function() {
    p.createCanvas(300, 200);
    p.background(240);
  };
  p.draw = function() {
    p.noStroke();
    p.fill(255, 165, 0, 150);
    let x = p.random(p.width);
    let y = p.random(p.height);
    let size = p.random(5, 30);
    p.ellipse(x, y, size, size);
  };
}, document.getElementById('demo-random'));

new p5(function(p) {
  function drawCat(x, y, size) {
    p.noStroke();
    p.fill(90);
    p.triangle(x - size * 0.5, y - size * 0.3, x - size * 0.15, y - size * 0.9, x, y - size * 0.3);
    p.triangle(x + size * 0.5, y - size * 0.3, x + size * 0.15, y - size * 0.9, x, y - size * 0.3);
    p.fill(130);
    p.ellipse(x, y, size, size);
    p.fill(255);
    p.ellipse(x - size * 0.2, y - size * 0.05, size * 0.15, size * 0.15);
    p.ellipse(x + size * 0.2, y - size * 0.05, size * 0.15, size * 0.15);
    p.fill(20);
    p.ellipse(x - size * 0.2, y - size * 0.05, size * 0.06, size * 0.06);
    p.ellipse(x + size * 0.2, y - size * 0.05, size * 0.06, size * 0.06);
  }
  p.setup = function() { p.createCanvas(300, 200); };
  p.draw = function() {
    p.background(240);
    drawCat(80, 110, 60);
    drawCat(210, 90, 40);
  };
}, document.getElementById('demo-function'));

new p5(function(p) {
  let dots = [];
  p.setup = function() {
    p.createCanvas(300, 200);
    for (let i = 0; i < 12; i++) {
      dots.push({
        x: p.random(p.width),
        y: p.random(p.height),
        speed: p.random(1, 3)
      });
    }
  };
  p.draw = function() {
    p.background(240);
    for (let i = 0; i < dots.length; i++) {
      let d = dots[i];
      d.x = d.x + d.speed;
      if (d.x > p.width) {
        d.x = 0;
      }
      p.noStroke();
      p.fill(120, 170, 220);
      p.ellipse(d.x, d.y, 14, 14);
    }
  };
}, document.getElementById('demo-array'));
</script>
