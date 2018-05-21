If you want to format your messages on Messenger differently, you can change format value (`config.messenger.format`)

Supported variables:
- `{username}`
- `{message}` or `{content}`
- `{source}` (`Discord` or `Messenger: group name` in case of Messenger linking)

Example:
```
[{username}] {message}
```
will result in messages like this:
```
[Bjornskjald] hello
```

Source formats are also configurable:
- Discord (`config.messenger.sourceFormat.discord`): default `(Discord)`
- Messenger (`config.messenger.sourceFormat.messenger`): default `(Messenger: {name})`