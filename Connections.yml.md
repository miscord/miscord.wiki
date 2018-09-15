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

On every launch Miscord will parse `connections.yml` to get a list of connections and will notify you if something's wrong.  
For each connection endpoint there will be added a name, so it will be more readable.
