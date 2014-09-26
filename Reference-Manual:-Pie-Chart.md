**Constructor**: `piechart`

**Description**: Displays a pie chart with a slice for every category added to the block.

**Required files**: `lib/charts.js` (+ `lib/jquery-2.1.1.min.js`, `lib/jquery.flot.min.js`, `lib/jquery.flot.pie.js`), `lib/jquery.`

## Configuration

```javascript
{
    filter_function: function(cat, val, max) { return true },
    options: {
        series: {
            pie: {
                show: true
            }
        }
    }
}
```

`filter_function`: The filter function determines which categories to show based on the category itself, the value for the category and the maximum value over all categories. It must return a boolean, `true` indicates that the word should be shown, `false` indicates that the word is to be left out.

`options`: A Flot settings object for the pie chart plugin. See http://www.flotcharts.org/flot/examples/series-pie/ for details.

## Actions

### set
  - `value`: A pair `[ category, value ]` that is inserted as a new category, or replaces the existing category

Adds the given category to the block and sets its value at the given value. If the category already exists its current value is overwritten by the given value.

### add
  - `value`: A pair `[ category, value ]` that is inserted as a new category, or the value is added to the existing category

Updates the block by adding the given value to the given categories current value. If the category does not exist, it is created at a value of `0` before the update is executed.

### reset

Resets the block to its original state.