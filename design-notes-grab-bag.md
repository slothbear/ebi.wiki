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

### algorithm overlap error

The current image recognition algorithm is based on the width of
the enchantment name and the number of pixels in the name. So far,
the width has only varied by one, while most names have the same
width at all times. Pixel count varies by up to 33 so far.

To be recognized as a known enchantment (from the Spell Chest),
a new enchantment's width *and* pixelCount must be in the known
ranges.

An Overlap Error happens when two enchantments have the same name
width *and* overlaping min/max pixel counts. When that happens, the
enchantment is named for the first spell found in the chest
(via indexOf()). So far I've only seen this with one pair of
Enchantments, Power and Punch.

> Power : spell [101, 648-654] ID486
> Punch : spell [101, 633-645] ID488

A new Punch enchantment was found with 458 pixels. Since that matched
the pixel range of Punch, the enchantment was named as Power in error.

Since the range-matching is a feature (to reduce the number of times
the user must respond to prompts), this failure will always happen
silently. I'll work on adding a 3rd factor of identification if I can
find one – but that's only needed for enchantments with potential
overlap.

But ... several of the other existing ranges are quite close. Eventually
the 3rd factor should be used for all identification.

Ideas?

* Number of pixels in a subset of the image, from somewhere in the
middle? or random spots? or # of pixels in the middle line? Any of
those methods are also likely to be ranges, also could overlap.
* Figure out why the names have different numbers of pixels and
normalize the names. Then the whole range method could be dumped.
* Or use a different (smaller?) window size. The names would be smaller
with perhaps less variation?
* Learn some advanced image recognition algorithms.
* Try machine learning again. I tried Apple's CreateML app, but
couldn't get it to recognize anything.

For now, the html table has been rearranged to make visual scans
as easy as possible. The CSV can be read by a spreadsheet like Numbers
which can categorize for easier scanning. Though the CSV doesn't include
images.
