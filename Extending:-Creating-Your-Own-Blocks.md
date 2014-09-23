Creating your own Blocks
========================

The `block` function is a javascript function defined by ECA to help you build a dashboard quickly. If you want, you can extend it with additional block types. Block definition is done in JavaScript, for which [good resources](http://www.w3schools.com/js/) and [excellent resources](https://developer.mozilla.org/en-US/docs/Web/JavaScript) are available. Knowing your way around [jQuery](http://jquery.com/) is very useful, we use it as a base library of functionality.

This page explains the definition of a block based on a sample block: the `shout` block. This block displays a large text to the user in a specified color. Both the text and the color can be changed through actions.

Anatomy of a Block
------------------
The code fragments in this section are taken from [demos/shout.js](https://github.com/utwente-db/eca/blob/master/demos/shout.js). We go through the file top to bottom to explain the different parts of the block definition and their role.

```javascript
(function($, block) {
```
Variables in javascript are scoped per function. To make sure we do not pollute the global namespace with our variables, we place the definition inside a function that is immediately called.

```javascript
block.fn.shout = function(config) {
```
Each block has a constructor function, this is the function defined for the block's name. The name of the block is the name used after `block.fn.`. In javascript a function can be passed around as a value just like other values, so we can simply assign it to the name of the block.

Each block constructor receives a `config` argument containing the configuration that was given by the developer.

```javascript
    // handle configuration
    var options = $.extend({
        size: '64pt',
        text: 'RED',
        color: 'red'
    }, config);
```
This part takes the config and uses the [jQuery extend](http://api.jquery.com/jquery.extend/) function to take a default configuration and augment it with whatever fields are given by the developer.

Note that the `$.extend` function does a 'shallow' extend: it does not look into the values in the configuration, so you can not do `$.extend({text: {size: '64pt', weight: 'bold'} }, config)` with `config = {text: { weight: 'normal'} }` and have a correct `text.size` field.

```javascript
    // create HTML representation
    var $el = $('<span></span>').appendTo(this.$element);
    $el.css('font-size', options.size);
```
The block constructor is responsible for creating and updating the HTML representation of the block. This piece of code creates a new `<span>` element

The container for which `block('#id')` was called is available as `this.$element`, so you can write a block constructor without needing to know in advance where it needs to create the content.

```javascript
    // create HTML element for display
    var data = {
        text: options.text,
        color: options.color
    }
```
We keep track of the data for this block, which will allow the actions we define later on the modify the data. This also helps with the update function we will define next. The initialization uses the configured options to set the starting state.

```javascript
    // update function to update element
    var update = function() {
        $el.text(data.text+'!').css('color', data.color);
    }

    // invoke update to initialise the display
    update();
```
The update function uses the block's data to update the HTML represntation of the block. We immediately invoke the function to initialize the block to its default state.

```javascript
    // register actions
    this.actions({
        word: function(e, message) {
            data.text = message.text;
            update();
        },
        color: function(e, message) {
            data.color = message.color;
            update();
        }
    });
```
Next up, we define what actions the block accepts. The function `this.actions` is a function that takes an object with action names and associated functions that should be executed when the action is emitted. Of course, you still need to use `events.connect` to connect the event to a block.

Note that the function each receive an 'event', which is not the same as the ECA event, but a thing that is only relevant for the browser, and a 'message'. The message is where you will find the data that was put in the `emit` in the rules.

For example, `emit('foo', {'action': 'color', 'color': 'green'})` with foo connected to the block will execute the color function.

```javascript
    // return the element for further work
    return this.$element;
}
```
Finally, we need to finish up. We do so by returning the block's container so the developer can chain function calls to the container like so: `block('#foo').shout().css('font-weight', 'bold')`.

```javascript
})(jQuery, block);
```
This closes the definition scope and executes the function that we opened all the way at the start of the file.