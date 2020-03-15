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

### the process (in Ruby)

```ruby
chunk = image.strip    # remove leading and trailing whitespace
pieces = chunk.split(WORD_SPACE)

if %w[I II III IV V].include? pieces.last
  level = pieces.pop
  name = pieces.join(" ")
else
  level = ""
  name = pieces.join(" ")
end
```