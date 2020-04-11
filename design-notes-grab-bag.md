_a place for random notes that will likely end up on other pages or issues_

### getSubImage()

The image chunking and splitting use calls to getSubImage() which reference the original image – not new copies of the image. As long as there are no changes to the image, this works ok for now. Even with the debug colorColumn() function, I think it will be ok. For now. Be ware.

If separate image sources are needed, perhaps a Filter:
```
image = createImage(new FilteredImageSource(
                      image.getSource(),
                      new CropImageFilter(13, 13, 143, 163)));
```
via https://stackoverflow.com/questions/16655388/how-to-split-an-image-into-multiple-smaller-images

### spell vs. enchantment

An *enchantment* is one specific enchantment with fixed attributes
(name, level, nameWidth, namePixels). The enchantment lives inside
an enchanted book. For our purposes, the enchanted book lives at
a specific row and column within a specific chest.

A *spell* represents a range of characteristics which can be combined
into a given enchantment, all bearing the same enchantment name. It
is like slightly differing recipes, all of which make the same
thing we'd call lentil soup.

The Unbreaking enchantment name can be from 188 to 189
pixels wide. The name can contain from 1290 to 1311 pixels, depending
on font variations and screen weirdness. Any enchantment with
width and pixels in the range can be described by the Unbreaking
spell which contains those ranges.
