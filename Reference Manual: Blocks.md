The following blocks are supported:
  - Log
  - Tweet list
  - Word cloud
  - Charts:
    - rolling_chart
    - pie_chart
    - bar_chart (bar per category)
    - normal x,y (this is a group of charts)

Other blocks on the roadmap for future implementation:
  - Map
  - Form

Actions
=======

Block actions have been divided into groups. The groups correspond to 
  - [Category blocks](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Category-blocks): pie chart, bar chart, word cloud,
  - Log and Tweet list,
  - Rolling chart, and 
  - Normal x-y charts.

Actions are always emitted as follows:

    emit('event', {
        'action': action_name,
        'argument0': value0,
        'argument1': value1
    })

We denote actions by their `action_name`. Optional arguments are annotated with (optional). It is possible to emit to a block without giving an `'action'` field. If you do, the default action is used: usually this will generate a warning on the development console of the browser.