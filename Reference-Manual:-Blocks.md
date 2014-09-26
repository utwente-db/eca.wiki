Blocks are the elements used to built the dashboard user interface. See the [[Creating visualisations|User manual: Creating visualizations]] manual for details on how to use these blocks. Here we only provide a very short overview.

**Block instantiation**: Instantiation blocks through the javascript `block` function which takes a single jQuery selector, DOM element or jQuery object as argument. Call the blocks constructor function on the returned block object. Example of constructing a [[Rolling chart|Reference Manual: Rolling Chart]]:
```javascript
block('#selector').rolling_chart();
```
**Block configuration**: Blocks are configured by passing a `config` argument to the block constructor. The config argument must be an object. Example of passing configuration to a block constructor:
```javascript
block('#selector').rolling_chart({
  memory: 20
});
```
**Block actions**: Blocks can receive emissions from the rules invoking certain actions on the block. To connect an emission name to a block, use the `events.connect` function. The `events.connect` function takes an event name as first argument, and a jQuery selector, DOM element or jQuery object as second argument. Example:
```javascript
events.connect('eventname', '#selector');
```

### Block reference
There is a reference page for each block. On the page, you will find the constructor name, the configuration options and their default values (listed in a code block under the 'Configuration' header), the list of actions the block supports, and optional notes.

The following blocks are available (each with their constructor name):
  - Textual display
    - [[Log|Reference Manual: Log]] (`log`)
    - [[Tweet list|Reference Manual: Tweet List]] (`tweets`)
  - Category visualisation
    - [[Word cloud|Reference Manual: Word Cloud]] (`wordcloud`)
    - [[Pie chart|Reference Manual: Pie Chart]] (`piechart`)
    - [[Bar chart|Reference Manual: Bar Chart]] (`barchart`)
  - Other visualisation
    - [[X-Y chart|Reference Manual: X-Y Chart]] (`linechart`)
    - [[Rolling chart| Reference Manual: Rolling Chart]] (`rolling_chart`)
  - Interaction
    - [[Form|Reference Manual: Form]] (`form`)




***

Everything below this ^ line is old

Actions
=======

Block actions have been divided into groups. The groups correspond to 
  - [Category blocks](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Category-blocks): pie chart, bar chart, word cloud,
  - [Log and Tweet list](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Log-Tweetlist),
  - [Rolling chart](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Rolling-Chart), and 
  - [Normal x-y chart](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Normal-X-Y-Chart).

Actions are always emitted as follows:

    emit('event', {
        'action': action_name,
        'argument0': value0,
        'argument1': value1
    })

We denote actions by their `action_name`. Optional arguments are annotated with (optional). It is possible to emit to a block without giving an `'action'` field. If you do, the default action is used: usually this will generate a warning on the development console of the browser.