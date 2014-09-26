**Constructor**: `barchart`

**Description**: Displays a bar chart with a bar for each category. The barchart has limited support for multiple series.

**Required files**: `lib/charts.js` (+ `lib/jquery-2.1.1.min.js`, `lib/jquery.flot.min.js`, `lib/jquery.flot.categories.min.js`), `lib/jquery.`

## Configuration

```javascript
{
    filter_function: function(cat, val, max) { return true },
    series: {
        'default': {
            label: "default",
            bars: {
                show: true,
                barWidth: 0.6,
                align: "center"
            }
        }
    },
    options: {
        xaxis: {
            mode: "categories",
            tickLength: 0
        }
    }
}
```

`filter_function`: The filter function determines which categories to show based on the category itself, the value for the category and the maximum value over all categories. It must return a boolean, `true` indicates that the word should be shown, `false` indicates that the word is to be left out.

`series`: An object with one `key: settings` pair per series in the bar chart. This object is necessary to declare the series you want to be available. The settings for each key are flot series settings. More detail can be found in the Flot API docs: https://github.com/flot/flot/blob/master/API.md

`options`: A flot settings object for this plot. Note that the keys seen in the default value are necessary to get the chart into 'categories' mode for the [category plugin](http://www.flotcharts.org/flot/examples/categories/). If you want to do a more advanced configuration, make sure that you keep those keys.

## Actions

### set
  - `series` (optional): a string indicating the series to operate on, if left out operate on default series
  - `value`: A pair `[ category, value ]` that is inserted as a new category, or replaces the existing category

Adds the given category to the block and sets its value at the given value. If the category already exists its current value is overwritten by the given value.

### add
  - `series` (optional): a string indicating the series to operate on, if left out operate on default series
  - `value`: A pair `[ category, value ]` that is inserted as a new category, or the value is added to the existing category

Updates the block by adding the given value to the given categories current value. If the category does not exist, it is created at a value of `0` before the update is executed.

### reset

Resets the block to its original state.

