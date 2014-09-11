Normal X,Y chart
----------------

The normal x,y chart is the basic chart used by Flot. It plots a sequence of [x,y] pairs on a field. Configuration can be used to switch between stepped and smooth lines and bars.

It supports multiple series if the configuration includes those. The default series is the first defined series.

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
