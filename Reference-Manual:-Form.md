**Constructor**: `form`

**Description**: The form block creates a form targetted at a specific url.

**Required files**: `lib/form.js`

## Configuration

```javascript
{
  target: "/url/to/use",
  callback: (function)
}
```

`target`: the URL to submit the POST request to, defaults to the `action` attribute of the `<form>` tag inside the block container. Must be given either explicitly, or through the `action` attribute.

`callback`: a function that is called after the request has been succesfully submitted to the server.

## Actions

The form block has no actions.

## Supported form elements

The form block takes part of its configuration in the form of already available HTML inside the block container. For this block to actually be effective, the container needs at least a `<form>` tag with a `<input type="submit"/>` inside of it. Other form components inside the `<form>` are used to determine what information is sent to the rules server.

The following example form sends a name and a description:
```html
<div id="demoblock" class="grid_6 vert_2">
    <form>
        <input name="name" type="text"></input>
        <textarea name="description"></textarea>
        <input type="submit" />
    </form>
</div>
```

The form block supports:
  - `textarea`
  - `select`
  - `input` elements with `radio` or `checkbox` type are given special consideration
  - `input` elements for any other type usually works
  - `input` elements with `password` type: note that the _password is sent as plain text!_

