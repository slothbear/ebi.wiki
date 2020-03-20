Visit a chest in Minecraft, looking for an enchanted book you need.

![chest with guard dog](images/chest.png)

The chest is full of books. I think the book I want is in there somewhere, or was it another chest?

Hey, it is full of books. I think the one I want is in there somewhere, or was it another chest?
<img src="images/large_chest.png"
alt="Large Chest filled with enchanted books" width="256">
<img src="images/large_chest.png" alt="another full chest" width="240">
<img src="images/large_chest.png" alt="another full chest" width="224">
<img src="images/large_chest.png" alt="another full chest" width="208">
<img src="images/large_chest.png" alt="another full chest" width="192">
<img src="images/large_chest.png" alt="another full chest" width="176">
<img src="images/large_chest.png" alt="another full chest" width="160">

You can hover over each book to see which enchantments it contains. Just do that for each of the 54 books in this chest, and all the other chests that contain 54 books each. And hope that while hovering over each book, you don't accidentally miss the one book you need. (This book contains five enchantments, starting with **Frost Walker II**.)

![enchanted book contents](images/book_popup.png)

Ebi works by automatically hovering over each book and capturing the list of enchantments. How? First the list is chopped up so we can work with one enchantment at a time.

![single enchantment name, Luck of the Sea III](images/LOTSIII.png)

That single line is further divided into the enchantment name (e.g. **Luck of the Sea**) and the enchantment level (e.g. **III**). Magic is used to convert the name and level into text. (see technical overview)

After collecting the information from all 54 books in the chest, the names and levels (along with other useful stuff) are written to a comma-separated value file (CSV). The CSV can be read by any spreadsheet program, making it easy to locate the particular enchantment you seek.
