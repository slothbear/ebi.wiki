The core feature of ebi is recognizing the name and level from the captured image of a book's enchantments.

sample:
` Depth Strider III  `

The image consists of:
1. whitespace
1. name (including small whitespace between letters, larger whitespace between words, called `WORD_SPACE`)
1. a `WORD_SPACE` after the name
1. level (I through V)
1. whitespace

Some enchantments have no level (`Silk Touch`), and some contain only one word (`Lure III`).

### a Ruby representation of the process

chunk.trim!  # remove leading and trailing whitespace
 