Rolling Chart
-------------

The rolling chart is a special case of chart. It supports series, but all series must be updated in a single action.

### add
  - `values`: a dictionary of the form `{ 'series0': value0, 'series1': value1, ... }` to update

Each series of the block is updated with the given value. Any series that is left out will not be updated for this interval, and will instead be shown as a break in the graph.

### reset
Resets this block to its initial values.
