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

## Golfing in Stack Cats

### Brute force

* Commonly used for simple tasks without needing to use a loop.

### Use of standard `<(...)*(...)>` or similar, in order to ignore half of the program

### Efficient use of code space? (Aiming for [Stack Cats Open Bounty](https://codegolf.meta.stackexchange.com/a/14846/78410))

* Create a routine that does something meaningful on an empty stack, both *normally* and *reversed*, probably with the center of `<X>`.
  * Best suited for `kolmogorov-complexity` challenges (without input), but not sure for the others (definitely harder, if not tad impossible to work out by hand).
  * Maybe we can catalog such command sequences for future reference.
  * Possible Targets, no input (in increasing complexity)
    * [1 to 10](https://codegolf.stackexchange.com/questions/86075/print-numbers-from-1-to-10)
      * [28 + 4 (-nm)](https://tio.run/##hZLBasMwDIbve4q/tzagkITQQwg57bjTdgwmZMXQ0MYusVmhpc/eSZCsS4o3YWOBvs9Yws63u8Ou9e5@p3WxamRRQ42qrmXR0KpQN1VuiIsIRZ2qF4DFUBmJAlWSUDplmTgIaXWGkcxA2ZTloyMaPWl1jpHMf5wc24fDsbQE3U5omsxYQFVzVvHDuZU6WnDA9Vf@rnvdf@oByZJCWcxvM0giPuI4frqRg6c/Yw2lf9AyFPWgZdKCwkQBGrjxfrP2hPO@O2oYdA7Gelz0YEMOVCkd2i@NY@v@YXnga37DhvBx6E7we41BO89fzfSv3w "Stack Cats – Try It Online") with "discard the other half" strategy
    * [10-by-10 Stars](https://codegolf.stackexchange.com/questions/88653/print-a-10-by-10-grid-of-asterisks)
    * [Exponential-ish Sequence](https://codegolf.stackexchange.com/questions/151905/exponential-ish-number-sequence)
    * [Any Digital Permutation](https://codegolf.stackexchange.com/questions/146005/any-digital-permutation)
    * [Output Programming Language Name](https://codegolf.stackexchange.com/questions/107964/output-programming-language-name)
      * No valid Stack Cats command in "Stack Cats" :P
    * [Alnum and Underscore](https://codegolf.stackexchange.com/questions/85666/print-all-alphanumeric-characters-plus-underscore)
    * [Diagonal Alphabet](https://codegolf.stackexchange.com/questions/125117/diagonal-alphabet)
    * [Tabula Recta](https://codegolf.stackexchange.com/questions/86986/print-a-tabula-recta)
    * [Kolmogorov Shifter](https://codegolf.stackexchange.com/questions/155731/kolmogorov-shifter)
    * [Hello, World!](https://codegolf.stackexchange.com/questions/55422/hello-world)
    * [All Your Base Are Belong To Us](https://codegolf.stackexchange.com/questions/19171/all-your-base-are-belong-to-us-restricted)
      * Base score -50, extra -10 if `T` is not used.
    * [Fizz Buzz](https://codegolf.stackexchange.com/questions/58615/1-2-fizz-4-buzz)
    * [HTML Colors](https://codegolf.stackexchange.com/questions/102781/output-the-html-colors)
    * [24- and 12-hour](https://codegolf.stackexchange.com/questions/80974/24-and-12-hour-times)
    * [Alphabet Staircase](https://codegolf.stackexchange.com/questions/153161/confusing-alphabet-staircase)
    * [L-phabet](https://codegolf.stackexchange.com/questions/87064/print-output-the-l-phabet)
    * [Hare Krishna](https://codegolf.stackexchange.com/questions/117842/hare-krishna-hare-krishna-krishna-krishna-hare-hare)
    * [Benzene Icon](https://codegolf.stackexchange.com/questions/128104/draw-hyperneutrinos-benzene-hegaxon-icon-in-ascii)
    * [Happy Birthday](https://codegolf.stackexchange.com/questions/39752/sing-happy-birthday-to-your-favourite-programming-language)
  * Possible targets, simple input
    * [1 to n](https://codegolf.stackexchange.com/questions/78448/count-up-folks)
      * [18 + 4 (-nl)](https://tio.run/##RY7BCoMwDIbvfYp400KL7ti5nrYX2HYrRZx0rDirzDIG4rN3qbIZaNPm//Ino6@btqn9GAJNpZZTKSqWCD0rmskAMRQrwGlS/d7MsUKTlPMMLq0dNgGhlGi5/jQoh4dqMkX9bDrT3cwLclKKjYCcYuKcoz9LtjKO@AtCb/xyYxUcGs/R@PSxHuwdfD@AHdFeyXVc/zaQQ@3BP0xUSRbxK2IHKPZgsG9ZPewCc8/jFw "Stack Cats – Try It Online") with "discard the other half" strategy
    * [Th...what?](https://codegolf.stackexchange.com/questions/50331/thorough-though-thoreau-threw-troll-throws-through-tough-troughs)
    * [Opposite of Digital Root](https://codegolf.stackexchange.com/questions/123258/opposite-of-the-digital-root)
    * [Chessboard, Black or White?](https://codegolf.stackexchange.com/questions/73297/output-all-the-white-or-black-squares-of-a-chessboard)
    * [Double Knot](https://codegolf.stackexchange.com/questions/50484/ascii-art-of-the-day-1-double-knot)
* Utilize various conditionals `T`, `I`, `|`
  * Especially `|` which can produce arbitrarily large set of results based on the position of zero?