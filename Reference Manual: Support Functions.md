Web server-related functionality
================================

The web server is based upon the concept of routes, handlers and filters. A route is a combination of a path and set of HTTP methods that describe the route. A route leads to a handler, which does the heavy lifting for the web server. Filters are light-weight handlers for certain routes that are invoked before the actual handler and that can modify the request.

Specifics of how the web server works can be found in [eca/httpd.py](https://github.com/utwente-db/eca/blob/master/eca/httpd.py). If you just want to server some extra files or have a redirect to somewhere else the following sections should help you out.

## Customizing routes

Options to customize the web server are available in the `eca.http` module. To extend the web server's capabilities, add the `add_request_handlers` function to your rules module. The following example shows you have to use this function:

```python
import eca.http

def add_request_handlers(httpd):
    httpd.add_route('/hello', eca.http.HelloWorld, methods=['GET'])
```

This adds the `eca.http.HelloWorld` handler to the `/hello` url for all HTTTP `GET` requests. This will result in you being able to point your browser to `http://{server}/hello` and getting a simple Hello World page. (The placeholder `{server}` is `localhost:8080` with the default settings.)

The `httpd` argument exposes the following useful methods:

### add_route
```python
httpd.add_route(path, handler_factory, methods=['GET'])
```

Adds a route for the given path and request methods. The given route is handled by a handler generated from the handler factory.

  - `path`: the path to route
  - `handler_factory`: an object that creates handlers when called. This can be a class which is instanced, or a function, or an object that implements the `__call__` special method.
  - `methods`: a list of HTTP methods that is accepted by this route

### add_content
```python
httpd.add_content(path, local_path, methods=['GET', 'HEAD'])
```

Adds a route to static content to the server. This maps the given `path` to a local file structure at `local_path`.

  - `path`: the path to route. Traditionally ends with a `/` to create consistent redirection behaviour.
  - `local_path`: the local path from which content is served, this is relative to the current working directory
  - `methods`: a list of methods that are allowed. Usually the default of `['GET', 'HEAD']` is fine.

This method is shorthand for: `httpd.add_route(path, eca.http.StaticContent(path, local_path), methods)`

### add_filter
```python
httpd.add_filter(path, filter_factory, methods=[])
```

Adds a filter to the given route.

  - `path`: the path to filter
  - `filter_factory`: a factory object that creates filters when called
  - `methods`: a list of methods for which the filter applies


## Available handler factories

Several handler factories are available 'out of the box' for you to play with. Of special interest is the `eca.http.HelloWorld` handler, which is a starting point if you want to build your own handler. All handler factories can be referenced through the `eca.http` module (though some of them are actually defined elsewhere).


### HelloWorld
```
eca.http.HelloWorld
```

This handler for `GET` requests shows a simple Hello World.

### Redirect
```
eca.http.Redirect(other_url)
```

This handler redirects the browser to the given url. The given URL can either be an absolute URL (starting with `http` or `https`) or a URL realtive to the root of the web server.

  - `other_url`: the URL to redirect to


### GenerateEvent
```
eca.http.GenerateEvent(name)
```

This handler fires an event when a valid `POST` request is made.

  - `name`: the name of the event to fire


### EventStream
```
eca.http.EventStream
```

This handler acts as a source for Server Side Events.

### StaticContent
```
eca.http.StaticContent(url_path, local_path)
```

This handler serves static content in response to the request. Instead of using this handler directly, it is easier to use the `add_content` method documented above.

  - `url_path`: the URL prefix of the content
  - `local_path`: the path where the content resides on the file system

## Available Filter factories

Only two filters are available 'out of the box', both necessary to get a working ECA server.

### Cookies
```
eca.http.Cookies
```

Reads all cookies from the request and makes them available to other filters and handlers as `request.cookies`.


### SessionManager
```
eca.http.SessionManager
```

The sessions manager responsible for creating sessions. This manager creates a single rules context per sessions, and makes sure that the session's context is used as the current context for functions like `fire`.