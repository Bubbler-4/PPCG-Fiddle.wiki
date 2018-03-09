[Stack Cats](https://github.com/m-ender/stackcats) is a reversible programming language by Martin Ender.

## Quick Reference

### Control Flow

* `(` Enter the loop if top > 0; `)` Exit the loop if top > 0
* `{` Remember top; `}` Exit the loop if the top is equal to remembered value

### Arithmetic

* `-` Negate the top; `!` Bitwise NOT of the top; `*` Top XOR 1
* `_` `b,a => b,b-a`; `^` `b,a => b,b^a`

### Stack Manipulation

* `:` `b,a => a,b`; `+` `c,b,a => a,b,c`
* `=` Swap the tops of two adjacent stacks
* `|` Reverse all values from the top to (excluding) first zero
* `T` If top is nonzero, reverse entire stack

### Movement and Tape Manipulation

* `<` Move tape head left once; `>` Move tape head right once
* `[` Move tape head (with the top) left once; `]` Move tape head (with the top) right once
* `I` Top > 0: `]-`, Top < 0: `[-`, Top == 0: no-op
* `/` Swap stack with the left and move to left; `\` Swap stack with the right and move to right
* `X` Swap two adjacent stacks

## [[Example Programs | Stack Cats/Example Programs]]