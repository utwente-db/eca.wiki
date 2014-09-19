The following blocks are supported:
  - [Log](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Log-Tweetlist)
  - [Tweet list](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Log-Tweetlist)
  - [Word cloud](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Category-blocks)
  - Charts:
    - [Rolling chart](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Rolling-Chart)
    - [Pie chart](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Category-blocks)
    - [Bar chart](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Category-blocks) (bar per category)
    - [Normal x-y chart](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Normal-X-Y-Chart) (this is a group of charts)
  - [Form](https://github.com/utwente-db/eca/wiki/Reference-Manual:-Form)

Other blocks on the roadmap for future implementation:
  - Map
  - Form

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