**Constructor**: `log`

**Description**: A list of log entries. Log entries are simple text without any conversion except for escaping of HTML-sensitive characters.

**Required files**: `lib/log.js` (+ `lib/jquery-2.1.1.min.js`), `style/layout.css`

## Configuration

_No configurable options._

## Actions

The log block accepts any emitted dictionary that contains a `text` field. This is regardless of the actual action named in the `emit`. Example log emit:

```python
emit('log', {
    'text': "The text goes here!"
})
```