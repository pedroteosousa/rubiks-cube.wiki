## Allowed Moves
The package currently allows `U`, `Uw`, `u`, `D`, `Dw`, `d`, `F`, `Fw`, `f`, `B`, `Bw`, `b`, `R`, `Rw`, `r`, `L`, `Lw`, `l`, `M`, `E`, `S`, `x`, `y`, `z` and all corresponding prime moves using `'` after. You can also use numbers to indicate the number of times this move (or sequence of moves) should be done, like `U2` or `(M' u)5`
.

Note that you can also use `'` with sequences of moves, like `(u B)'` and even mix both `'` and numbers to get stuff like `U2'3'''5'` (don't know why you would do that, but you can).

### Commutators and Conjugates
There is also support for the standard commutators and conjugates notation:
- For commutators, we have: `[A,B] = A B A' B'`
- For conjugates, we have: `[A:B] = A B A'`

Where `A` and `B` can be either single moves or sequences of moves

## Making moves to a cube

### Scramble function
The simplest way to apply a scramble to a cube is using the scramble function, which can be used as both a class function (as shown [here](https://github.com/pedroteosousa/rubiks-cube/wiki/Constructors#creating-a-cube-from-a-scramble)) or as a member function, for example:

```js
var cube = Cube.identity()
cube.scramble("[R : [L D' L' , U']]") // = R L D' L' U' L D L' U R'
```

### Multiply function
The multiply function is a faster option when you want to apply a long algorithm relatively frequently
```js
var Yperm = Cube.scramble("F R U' R' U' R U R' F' R U R' U' R' F R F'")
var cube = Cube.identity()

cube.multiply(Yperm)
```
This is the same as applying the Y perm directly to `cube`, but it is much faster.

The multiply function also can take a second argument, which is the number of times it should multiply the cubes. It uses fast exponentiation for that, so you can do some nifty stuff, like:
```js
cube.multiply(Yperm, Number.MAX_SAFE_INTEGER)
```
This is the same as as doing the Y perm `9007199254740991` times, and runs in less than half a second.

### Orient function
The orient function rotates the cube to put it in the original orientation, for example
```js
var cube = Cube.scramble("Uw").orient()
```
This is the same as doing `D`

### Inverse function
The inverse function generates the inverse of a cube, that is, the cube that when multiplied by it, gives the identity.
```js
var cube = Cube.random()
var inverse = cube.inverse()

cube.multiply(inverse)

console.log(cube.isSolved()) // true
```
Learn more about the `isSolved` function [here](https://github.com/pedroteosousa/rubiks-cube/wiki/Comparing-cubes#issolved-function)

The inverse function inside the `Scramble` class can also be used to get the inverse of a scramble.
```js
var scramble = "R M' x Lw2"
var inverse = Cube.Scramble.inverse(scramble) // Lw2' x' M R'
```