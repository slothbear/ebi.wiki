The core feature of ebi is recognizing the name and level from the captured image of a book's enchantments.

sample:
` Depth  Strider  III  `

The image consists of:
1. whitespace
1. name (including small whitespace between letters, larger whitespace between words, called `WORD_SPACE`)
1. a `WORD_SPACE` after the name
1. level (I through V)
1. whitespace

Some enchantments have no level (`Silk Touch`), and some contain only one word (`Lure III`).

### the process (in Ruby)

```ruby
enchantment = "    Depth  Strider  III  "
chunk = whole_line.strip                     # "Depth  Strider  III"
pieces = chunk.split(WORD_SPACE).            # ["Depth", "Strider", "III"]

if %w[I II III IV V].include? pieces.last
  level = pieces.pop                         # "III"
  name = pieces.join(" ")                    # "Depth Strider"
else
  level = ""
  name = pieces.join(" ")
end
```

While the Java code is more complex, it follows the same process. While examining an the image, the code must locate the columns that correspond to whitespace and text.

Someone mentioned that my variable naming and comments (none) were hard to follow. But... I do a lot of coding like this and I'm using my own "standard terms" so they make sense to me. That someone didn't have a suggestion for names... so instead I'll define my terms.

* **the whole thing**: a name appropriate to the domain
* **chunk**: a smaller part of the thing we're examining
* **piece**: a smaller part of a chunk

