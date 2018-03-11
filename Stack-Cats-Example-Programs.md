## General Guideline

* Be sure to leave a -1 at the bottom of the output stack.
  * If the last output happens to be zero, it will be treated as part of the infinite bottom (and ignored).
* `|` swaps only up to zero, be careful if some input or interim value can be zero.

## Cat Program

### [0 Bytes](https://tio.run/##Ky5JTM5OTiwp/g8EhgpGCsYKJgqmAA "Stack Cats – Try It Online")

<pre><code></code></pre>

## Reverse Input

### [7 Bytes](https://tio.run/##Ky5JTM5OTiwp/v@/Jtquxia25v9/QwUjBWMFEwVTAA "Stack Cats – Try It Online"), nonzero input

    |[>|<]|

* Move the -1 around in order to flip the stack excluding it.

### [7 bytes](https://tio.run/##Ky5JTM5OTiwp/v/fJlYxRDHa7v9/QwMFIwMFYwMFXRMDBYP/unkuAA "Stack Cats – Try It Online")

    <]!T![>

* Generate a -1 on top of the stack before flipping.

## Duplicate Single Input

### [17 bytes](https://tio.run/##Ky5JTM5OTiwp/v/fRsMuXtvKRlNLw85KO95G0@7/fyOT/7p5LgA "Stack Cats – Try It Online"), using the standard code structure

    <(>_+:<)*(>:+_<)>

### [5 bytes](https://tio.run/##Ky5JTM5OTiwp/v@/Rjteu@b/fyOT/7p5LgA "Stack Cats – Try It Online"), nonzero input

    |+_+|

* Clever use of `|`, which flips the two at the start and three at the end. Also looks like a robotic emoji.

## First Element

### [9 bytes](https://tio.run/##Ky5JTM5OTiwp/v8/2q4mOiK2xib2/39dQwMFIwMFXWOD/7p5LgA "Stack Cats – Try It Online"), nonzero input

    [>|[X]|<]

* Extract first and last(-1), then swap out the entire stack, then restore.

### [9 bytes](https://tio.run/##Ky5JTM5OTiwp/v/fStEqOiIWSP7/r2tooGBkoKBrbPBfN88FAA "Stack Cats – Try It Online")

    :!:[X]:!:

* Same as the original repo's one.

## Last Element

### [9 bytes](https://tio.run/##Ky5JTM5OTiwp/v@/JtouOiLWJrbm/39DAwUjAwVdY4P/unkuAA "Stack Cats – Try It Online"), nonzero input

    |[>[X]<]|

* Similar to First Element, but move two elements out of the reversed stack and restore them.

## `(A,B) => B-A`

### [11 bytes](https://tio.run/##Ky5JTM5OTiwp/v@/JtouPjoiNt4mtub/f0MDBSPT/7p5LgA "Stack Cats – Try It Online"), nonzero input & output

    |[>_[X]_<]|

* Outgolfs [the example](https://github.com/m-ender/stackcats/blob/master/examples/reversed-subtraction.sks) on the original repo.

## `(A,B) => A-B`

### [13 bytes](https://tio.run/##Ky5JTM5OTiwp/v@/JtquJj46Ija@xia25v9/QwMFI9P/unkuAA "Stack Cats – Try It Online"), nonzero input & output

    |[>|_[X]_|<]|

## `(A,B) => A+B`

### [13 bytes](https://tio.run/##Ky5JTM5OTiwp/v@/JtpONz46IjZe1ya25v9/QwMFI9P/unkuAA "Stack Cats – Try It Online"), nonzero input & output

    |[>-_[X]_-<]|