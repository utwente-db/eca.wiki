**Constructor**: `rolling_chart`

**Description**: The rolling chart creates a line chart to which points can be added. It keeps a configurable backlog of old points, effectively rolling over the last N points. This block uses [Flot](http://www.flotcharts.org/) as its backend.

**Required files**: `lib/charts.js` (+ `lib/jquery.flot.min.js`)

## Configuration

```javascript
{
    memory: 100,
    series: {...},
    chart: {...}
}
```

`memory`: The amount of points to remember.

`series`: an object describing the different series. Each series itself is a flot series configuration, with the `data` field used as the initial values. Defaults to `{'default': {data:[]} }`.

`chart`: an object giving the chart configuration for flot. Defaults to `{xaxis:{show:false}}`.

## Actions

### add
  - `values`: a dictionary of the form `{ 'series0': value0, 'series1': value1, ... }` to update

Each series of the block is updated with the given value. Any series that is left out will not be updated for this interval, and will instead be shown as a break in the graph. It is allowed to send updates with series not in the graph, these will simply be ignored.

### reset
Resets this block to its initial values.