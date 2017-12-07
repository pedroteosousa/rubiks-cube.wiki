## hash function
The `hash` function is used to check if a cube is equal to another
```js
var cube1 = Cube.scramble("U2 M2 U2 M' U2 M2 U2 M'")
var cube2 = Cube.scramble("M S2 M' S2")

console.log(cube1.hash() == cube2.hash()) // true
```
It can also be use to create a copy of the current cube, as shown [here](https://github.com/pedroteosousa/rubiks-cube/wiki/Constructors#creating-a-cube-from-the-hash-function)

Note that the hash function does take into consideration the orientation of the cube:
```js
var cube1 = Cube.scramble("Uw")
var cube2 = Cube.scramble("D")

console.log(cube1.hash() == cube2.hash()) // false
```
Even tough after a rotation these cubes are the same, the hash function does take that rotation into consideration when comparing the cubes. For comparing if the cubes are the same without taking orientation into account, you can either use the `orient` function (shown [here](https://github.com/pedroteosousa/rubiks-cube/wiki/Applying-Moves#orient-function)) and then use `hash`, or use the `isSolved` function, shown next.

## isSolved function

The `isSolved` function is used to check if a cube is equal to the identity cube
```js
var cube = Cube.scramble("M S2 M' S2")
console.log(cube.isSolved()) // false

cube.scramble("U2 M2 U2 M' U2 M2 U2 M'")
console.log(cube.isSolved()) // true
```
Contrary to the `hash` function, the `isSolved` function does not take orientation into account:
```js
var cube = Cube.scramble("x")
console.log(cube.isSolved()) // true
```

## Complex uses of the compare functions
Both `hash` and `isSolved` functions can receive arguments to ignore a few pieces.

If no arguments are sent, it considers the permutation and orientation of all the pieces. It's first argument is used to check which pieces should be considered permutation-wise. It's second argument is used the same way, but orientation-wise.

Sending `undefined` in any of the two arguments causes all pieces for that particular criteria to be considered.
```javascript
// this algorithm flips two corners (UBL and UFL) in place
var cube = Cube.scramble("R U R' U R U2 R' L' U' L U' L' U2 L")
console.log(cube.isSolved()) // false

var options = {
    corners: [0, 3], // piece codes for UBL and UFL (check below for all piece codes)
    edges: [],
    centers: []
} // you could have just the 'corners' field here, but the others are included for reference

console.log(cube.isSolved(options, {})) // true
```
We need to send `{}` to the orientations options, otherwise, it would consider orientations of all pieces

Likewise, for the orientation:
```js
var cube1 = Cube.scramble('U')
var cube2 = Cube.scramble('D')
// the U and D moves do not affect the orientation of any piece 

console.log(cube1.hash() == cube2.hash()) // false
console.log(cube1.hash({}, undefined) == cube2.hash({}, undefined)) // true
```
This returns `true` because we are considering orientations of all pieces, but permutations of none.

The orientation reference of the pieces is the same Kociemba uses, shown [here](http://kociemba.org/pics/cubeoridef.gif).

A bit of information is lost while doing this, so the hash function can only be used in a constructor if it received no arguments (or both arguments `undefined`).

### Piece codes
These are the codes used in both `hash` and `isSolved` functions.

Note that the pieces all have the default cube orientation as reference, so, for example, if you rotate the cube with `y` and want to reference the 'new' `UBL` piece, you need the code for the `UFL` piece, which is the piece that moved to that position.

Corners:

| UBL | UBR | UFR | UFL | DFL | DFR | DBR | DBL |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|  0  |  1  |  2  |  3  |  4  |  5  |  6  |  7  |


Edges:

| UB | UR | UF | UL | LB | LF | RF | RB | DF | DR | DB | DL |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
|  0 |  1 |  2 |  3 |  4 |  5 |  6 |  7 |  8 |  9 | 10 | 11 |

Centers:

| U | L | F | R | B | D |
|:-:|:-:|:-:|:-:|:-:|:-:|
| 0 | 1 | 2 | 3 | 4 | 5 |