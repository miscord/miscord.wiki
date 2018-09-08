If you want to specify which Discord channel connects to which Facebook chat, you can use custom mapping.  
Channel map is stored in file `channels.yml` (version 3.6.0+), every line is another connection.  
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