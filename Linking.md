Linking two (or more) Messenger chats (`config.messenger.link`)

```
"link": {
  "chat A's thread ID": "chat B's thread ID",
  "chat C's thread ID": [
    "chat D's thread ID",
    "chat E's thread ID"
  ]
}
```

[*Thread ID?*](../FAQ#where-to-find-thread-id)

So, chat A will be linked to chat B, and chats C, D and E will be linked with each other.

It's the best to use linking with custom mapping (map only the "main" channels, in this example it's A and C)