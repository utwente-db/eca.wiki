This page is a reference for the core event handling and rule writing functions. The core module is easiest to import with:

```python
from eca import *
```
Which gives you access to the following:

## Rules Declarations

A rule is declared by writing an action function and declaring which event triggers the rule. Optionally, you can include one or more conditions that must be true for the rule to actually trigger.

This contrived example shows how to create an action for the even `foo` conditional upon the event's level being equal or greater to the context's level:

```python
@event('foo')
@condition(lambda c, e: e.get('level') >= c.level)
def action(ctx, event):
    print(event.level)
```
  - The `@event('foo')` line declares the event that triggers this action.
  - The `@condition` line declares a condition that must be met for the rule to trigger. In this case the condition is expressed as the lambda function `lambda c,e: e.get('level) >= c.level`
  - The `def action(c, e)` defines a function taking the arguments `ctx` and `event`

### event
```python
@event(name)
```

Indicates that the decorated function is an action associated with the named event. You can have multiple `@event` declarations on a single action function.

  - `name`: a string naming the event that triggers this rule.


### condition
```python
@condition(test)
```

Indicates that the decorated function is conditionally triggered. You can have multiple `@condition` declarations on a single action function, and all conditions must be met for the rule to be considered.

  - `test`: a callable test that receives the context and the even and must return a truth value. This is usually a lambda function.


## Firing and Emitting

Inside your actions you can fire new events, emit events and globally fire events.

### fire
```python
fire(eventname, data=None, delay=None)
```
Fires a new event within this context.

  - `eventname`: the name of the new event
  - `data`: optional data associated with the event. This will be available as the `event.data` field for rules triggered by the fired event.
  - `delay`: delay in seconds before the event is fired. `None` indicates that the event is fired immediately.

### emit
```python
emit(name, data, id=None)
```

Emits a new event to the outside world (which is usually the browser).

  - `name`: the name of the emitted event
  - `data`: a piece of data that can be converted to JSON through [json.dumps](https://docs.python.org/3/library/json.html#json.dumps)
  - `id`: optional identifier to be emitted. `None` indicates no identifier is emitted.

### fire_global
```python
fire_global(eventname, data=None, delay=None)
```
Fires a new event in all contexts.

Arguments have the same meaning as with [[fire|Reference Manual: Events#Fire]].

## Advanced Use

These functions are not necessary for normal use, but might be of use.

### shutdown
```python
shutdown()
```

Tries to stop the current context. This can be used to shut down the current program in case of a console context. In the server, this only prevents the context from receiving further global events.

### auxiliary
```python
auxiliary(name)
```

Retrieves an auxiliary object associated with the current context by name. 

  - `name`: the name of the object to retrieve

### register_auxiliary
```python
register_auxiliary(name, aux)
```
Registers an auxiliary object to be associated with the current context. This should be used for objects that are related to the context but should not be in the scope of the data directly available to rules through `context.name`.

  - `name`: the name of the auxiliary object
  - `aux`: the object itself

## Multiple Rule sets

It is possible to declare multiple rule sets. This is not something that is required, or even necessary, for any assignment. 

The [demos/advancedcontexts.py](https://github.com/utwente-db/eca/blob/master/demos/advancedcontexts.py) demo shows how to use these concepts.

### Rules
```python
Rules()
```

The Rules object is a rules set that is used by ECA to determine which rules can be triggered by which events. It is used by the `spawn_context` function to create new contexts with a specific rule set.

### spawn_context
```python
spawn_context(init_data=None, name='<unnamed context>', rules=rules, daemon=False)
```

Spawns a new context. The new context's `init` event's `event.data` is the passed `init_data`.

  - `init_data`: optional data that will be as the new context's `init` event data
  - `name`: optional name of the context, mainly useful for debugging
  - `rules`: optional instance of `Rules` as described above. If left out the default rule set will be used.
  - `daemon`: optional boolean indicating whether this context is a daemon context or not. When running in console mode, the program exits when there are no non-daemon contexts.