**Constructor**: `wordcloud`

**Description**: Displays a word cloud. We use the terms 'word' and 'category' synonymously for this block.

**Required files**: `lib/wordcloud.js` (+ `lib/jquery-2.1.1.min.js`), `style/wordcloud.css`

## Configuration

```javascript
{
    filter_function: function(word, val, max) { return true },
    weight_function: function(word, val, max) { return val }
}
```

`filter_function`: The filter function determines which words to show based on the word itself, the value for the word and the maximum value over all words. It must return a boolean, `true` indicates that the word should be shown, `false` indicates that the word is to be left out.

`weight_function`: The weight function determines the weight for the given word. It is given the word, the value for the word and the maximum value over all words. It must return a number. The returned weight will be linearly scaled into ten steps, so it is only necessary to define a weight function if you want non-linear scaling.

## Actions

### set
  - `value`: A pair `[ category, value ]` that is inserted as a new category, or replaces the existing category

Adds the given category to the block and sets its value at the given value. If the category already exists its current value is overwritten by the given value.

### add
  - `value`: A pair `[ category, value ]` that is inserted as a new category, or the value is added to the existing category

Updates the block by adding the given value to the given categories current value. If the category does not exist, it is created at a value of `0` before the update is executed.

### reset

Resets the block to its original state.

## Styling the word cloud

If you want to override the default styling of the word cloud, you need to add your own CSS rules to the theme file, or to a new css file you link in your pages.

The easiest way to create your own style is to add a custom class to the container. Using `foo` as example class, you need the following css rules:

```css
div.jqcloud.foo span.w10 { /* properties here */ }
div.jqcloud.foo span.w9 { /* properties here */ }
div.jqcloud.foo span.w8 { /* properties here */ }
div.jqcloud.foo span.w7 { /* properties here */ }
div.jqcloud.foo span.w6 { /* properties here */ }
div.jqcloud.foo span.w5 { /* properties here */ }
div.jqcloud.foo span.w4 { /* properties here */ }
div.jqcloud.foo span.w3 { /* properties here */ }
div.jqcloud.foo span.w2 { /* properties here */ }
div.jqcloud.foo span.w1 { /* properties here */ }
```
The base styling can be seen in [template_static/style/wordcloud.css](https://github.com/utwente-db/eca/blob/master/template_static/style/wordcloud.css).