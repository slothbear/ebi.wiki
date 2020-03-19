_a place for random notes that will likely end up on other pages or issues_

The image chunking and splitting use calls to getSubImage() which reference the original image – not new copies of the image. As long as there are no changes to the image, this works ok for now. Even with the debug colorColumn() function, I think it will be ok. For now. Be ware.

If separate image sources are needed, perhaps a Filter:
```
image = createImage(new FilteredImageSource(
                      image.getSource(),
                      new CropImageFilter(13, 13, 143, 163)));
```
via https://stackoverflow.com/questions/16655388/how-to-split-an-image-into-multiple-smaller-images

