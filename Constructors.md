There are a few ways to create a `cube` variable:

## Creating a solved cube
First of all, to create a cube in the solved state you can use either
```js
var cube = var Cube ()
```
or 
```js
var cube = Cube.identity()
```
## Copy constructor

There is also a copy constructor implemented, which can be use with
```js
var copy = var Cube (cube)
```

## Creating a cube in a random state
```js
var cube = Cube.random()
```

## Creating a cube from a scramble
```js
var cube = Cube.scramble("M u2 M' y M2 U2 R2 U2 R2 U2")
```
Learn more information about the allowed scrambles [here](https://github.com/pedroteosousa/rubiks-cube/wiki/Applying-Moves#allowed-moves)

## Creating a cube from the `hash` function
```js
var hash = new Cube (cube.hash())
```

Learn more information about the hash function [here](https://github.com/pedroteosousa/rubiks-cube/wiki/Comparing-cubes#hash-function)