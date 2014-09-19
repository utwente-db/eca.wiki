Form block (form)
--------------------------------------

The `form` block creates a form targetted at a specific url.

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

The form block supports:
  - `textarea`
  - `select`
  - `input` elements with `radio` or `checkbox` type are given special consideration
  - `input` elements for any other type usually works
  - `input` elements with `password` type: note that the _password is sent as plain text!_

