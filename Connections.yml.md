## 3.10.x and newer

Your connection list is stored in a file named `connections.yml`.
Example format:
```yaml
connection name:
  - type: discord
    id: '1234'
    name: 'test channel'
  - type: messenger
    id: '5678'
    name: 'Testing Facebook thread'
```

Each connection entry consists of "endpoint" blocks, which have 3 properties: `type` (discord/messenger), `id` and `name`.  
When you add a new connection, `type` and `id` is required, `name` will be added automatically.  
You can add as many endpoints to one connections as you want.

## Pre-3.10.x

Channel map is stored in file `channels.yml`, every line is another connection.  
You can add your own connections like this:
```yaml
'discord channel name or id': 'facebook thread id'
```
([here](faq#where-to-find-thread-id) you can find how to get your thread IDs)

If you want to map multiple Facebook threads to one Discord channel, do it like this:
```yaml
'discord channel name or id':
  - 'thread ID A'
  - 'thread ID B'
  - 'thread ID C'
```

On every launch Miscord will parse `channels.yml` to get a list of channels and will notify you if something's wrong.  
For each Discord channel there will be added a comment with that channel's name, so it will be more readable.
