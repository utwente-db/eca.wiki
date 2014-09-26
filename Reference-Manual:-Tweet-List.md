**Constructor**: `tweets`

**Description**: Displays a tweet list with minimal formatting and a configurable backlog.

**Required files**: `lib/tweets.js` (+ `lib/jquery-2.1.1.min.js`), `style/layout.css`, `style/theme.css`

## Configuration

```javascript
{
    memory: 20
}
```

`memory`: The number of tweets to remember. This list is based on the [FIFO](http://en.wikipedia.org/wiki/FIFO) principle: if a tweet would grow the listing beyond the size of the memory, the oldest tweet is discarded.

## Actions

The tweets block accepts any dictionary containing the fields detailed below, regardless of the `action` field. The tweets block expects at least the following fields (with the `entities` field being optional):

```python
{
    'user': {
        'screen_name': "...",
        'name': "..."
    },
    'created_at': "...",
    'text': "...",
    'entities': {
        ...
    }
}
```
These fields are used to display the tweet in a simple format. This format corresponds with Twitter's [tweet object format](https://dev.twitter.com/overview/api/tweets). The `entities` field is optional. If given, the tweet list will convert hastags, links, and mentions to links in the interface, allowing the user to click through to twitter. See Twitter's docs on [Entities in Objects](https://dev.twitter.com/overview/api/entities-in-twitter-objects) for information about the content of the entities dictionary.

Event data produced by the [[Tweet Generator|Reference Manual: Tweet Generator]] can be sent to the tweets block verbatim, so the following rules will produce a quick tweet viewer when coupled with a tweet list in the browser:

```python
@event('init')
def setup(c,e):
    start_offline_tweets('data/bata_2014.txt')

@event('tweet')
def echo(c,e):
    emit('tweet', e.data)
```
