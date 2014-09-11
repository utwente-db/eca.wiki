Category blocks (pie, bar, word cloud)
--------------------------------------

The category blocks are all blocks that somehow operate over categories. This includes word clouds, bar charts, pie charts.


### set
  - `series` (optional): a string indicating the series to operate on, if left out operate on default series
  - `value`: A pair `[ category, value ]` that is inserted as a new category, or replaces the existing category

Adds the given category to the block and sets its value at the given value. If the category already exists its current value is overwritten by the given value.

### add
  - `series` (optional): a string indicating the series to operate on, if left out operate on default series
  - `value`: A pair `[ category, value ]` that is inserted as a new category, or the value is added to the existing category

Updates the block by adding the given value to the given categories current value. If the category does not exist, it is created at a value of `0` before the update is executed.

### del
  - `series` (optional): a string indicating the series to operate on, if left out operate on default series
  - `category`: a string indicating the category that is to be removed

Removes a category from the block. This is different from setting a category to `0`: visual elements related to the category will be completely removed.

### reset
  - `series` (optional): a string indiciating the series to operate on, if left out will reset all series

Resets the block to its original state.
