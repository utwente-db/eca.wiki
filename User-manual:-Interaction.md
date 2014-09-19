Interaction
-----------

_Relevant demos: [demos/drinks.py](https://github.com/utwente-db/eca/blob/master/demos/drinks.py), [demos/chat.py](https://github.com/utwente-db/eca/blob/master/demos/chat.py)_

Through the `emit` function, you can send information from the rules to the browser (as explained in [[Creating visualizations|User manual: Creating visualizations#dynamic-updating-of-blocks]]). The other way around is also possible: sending information from the browser to the rules. This can be used, for example, to create dashboard settings or to create custom filter that allows users to filter for specific hashtags.

To do so, start out with two things:
  - Tell the rules engine to listen for HTTP requests with a specific handler that generates events from incoming requests.
  - You need to have some way on your web page to send data to the server, usually this is done through a `<form>` tag and some javascript.


## Event generation

To allow your rules to react to information from the browser the request has to create an event. The `eca.http.GenerateEvent` handler is meant for this.

From [demos/drinks.py](https://github.com/utwente-db/eca/blob/master/demos/drinks.py), we have selected the relevant pieces of code:

```python
import eca.http
```

Imports the `eca.http` module which contains a set of useful handlers.

```python
def add_request_handlers(httpd):
    httpd.add_route('/api/order', eca.http.GenerateEvent('order'), methods=['POST'])
```

The `add_request_handlers` function in your rules module is invoked only if it exists. It can be used to add additional handlers beyond the default handlers. Inside the function, we add a route `/api/order` meaning that this url will be handled by a specific handler. As the handler we pass `eca.http.GenerateEvent('order')` which creates an event generating handler that creates `order` events. The final argument `methods` is necessary to tell the server that this route should be used for `POST` requests only.

Now, whenever a HTTP POST request is posted to `http://{server}/api/order` and the post body is valid JSON, this will generate an `order` event with the decoded JSON body as event data. These events are normal ECA events, allowing you to write rules to respond to them. See the demos for examples of this.

## Forms

The easiest way to get going with the interaction is to use the [[form block|Reference Manual: Form]]. First, create a simple form:

```html
<div id="reply-form" class="grid_6 vert_2">
  <form>
    <input type="text" name="notes" />
    <input type="submit" value="Place order" />
  </form>
</div>
```

Next, hook it up to a specific url to send the information to:

```javascript
block('#form').form({
  target: '/api/order'
});
```

This will automatically rig your form to submit POST requests to the given target. The information passed along as the post body will be a representation of the input of the form. For a more involved example, see [demos/drinks_static/index.html](https://github.com/utwente-db/eca/blob/master/demos/drinks_static/index.html).