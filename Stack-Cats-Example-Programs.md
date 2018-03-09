## Cat Program

### [0 Bytes](https://tio.run/##Ky5JTM5OTiwp/g8EhgpGCsYKJgqmAA "Stack Cats – Try It Online")

<pre><code></code></pre>

## Reverse Input

### [7 Bytes](https://tio.run/##Ky5JTM5OTiwp/v@/Jtquxia25v9/QwUjBWMFEwVTAA "Stack Cats – Try It Online")

    |[>|<]|

* Move the -1 around in order to flip the stack excluding it.

## Duplicate Single Input

### [17 bytes](https://tio.run/##Ky5JTM5OTiwp/v/fRsMuXtvKRlNLw85KO95G0@7/fyOT/7p5LgA "Stack Cats – Try It Online"), using the standard code structure

    <(>_+:<)*(>:+_<)>

### [7 bytes](https://tio.run/##Ky5JTM5OTiwp/v/fJjZeOz7a7v9/I5P/unkuAA "Stack Cats – Try It Online")

    <]_+_[>

* Swap away the -1.

## First Element

### [3 bytes](https://tio.run/##Ky5JTM5OTiwp/v8/OiL2/39DAwUjAwVdY4P/unkuAA "Stack Cats – Try It Online")

    [X]

* Swap away the entire stack.
* [`IXI` also works.](https://tio.run/##Ky5JTM5OTiwp/v/fM8Lz/39DAwUjAwVdY4P/unkuAA "Stack Cats – Try It Online")

## Last Element

### [9 bytes](https://tio.run/##Ky5JTM5OTiwp/v@/JtouOiLWJrbm/39DAwUjAwVdY4P/unkuAA "Stack Cats – Try It Online")

    |[>[X]<]|

* Similar to First Element, but move two elements out of the reversed stack and restore them.