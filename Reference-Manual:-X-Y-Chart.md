**Constructor**: `linechart`

**Description**: A simple line chart plotting pairs of x,y values.

**Required files**: `lib/charts.js` (+ `lib/jquery.flot.min.js`)

## Configuration

```javascript
{
    series: {
        'default': { }
    },
    options: { }
}
```

`series`: An object with one `key: settings` pair per series in the chart. This object is necessary to declare the series you want to be available. The settings for each key are flot series settings. More detail can be found in the Flot API docs: https://github.com/flot/flot/blob/master/API.md

`options`: A flot settings object for this plot. More details to be found at https://github.com/flot/flot/blob/master/API.md.

## Actions

### set
  - `series` (optional): a string indicating the series to operate on, if left out operates on default series
  - `values`: a list of the form `[ [x0, y0], [x1, y1], ... ]` or `[ y0, y1, ...]`

Replaces the current values of the given series (or the default series) with the values given in the `values` field. If the values in the list are given as scalars instead of pairs, the automatic numberings scheme as described with the `add` action is applied.

### add
  - `series` (optional): a string indicating the series to operate on, if left out operates on default series
  - `value`: a pair of the form `[ x0, y0 ]` or a value `y0`

Adds the value to this block, taking into account the given series. If the value is given as a pair, it is added to the series verbatim. If it is given as a value, it is assigned an `x` value by incrementing the `x` value of the previous point by 1. If there is no previous point, the value `0` is assigned.

### reset
  - `series` (optional): a string indicating the series to operate on, if left out operates on default series

Resets the block to its original state. Only resets the given series if a series name is given.

The form block has no actions.
