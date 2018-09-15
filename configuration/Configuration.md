**Everything's optional, except for Messenger username/password and Discord token**

# [Config Generator](https://miscord.net/config-generator.html)

Default location of config file:
- Windows: `%appdata%/Miscord/config.json`
- Mac: `~/Library/Application Support/Miscord/config.json`
- Linux: `~/.config/Miscord/config.json`
- Other: `~/.miscord/config.json`

# Miscord

**Top-level values in the config**

| Variable name | Description | Default value |
|---------------|-------------|---------------|
| `logLevel` | Log level (see [here](https://github.com/npm/npmlog#loglevelprefix-message-)) | `info` |
| `checkUpdates` | Enables checking updates on every launch | `false` |
| `errorChannel` | [Channel/user ID](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) for reporting errors | (none) |
| `commandChannel` | [Channel/user ID](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-) for executing config commands | (none) |
| `consoleTimestamps` | Shows timestamps in the console | `false` |
| `logsTimestamps` | Shows timestamps in the logs | `true` |
| `timezone` | Timezone for plan time parsing | (none) |

# Messenger

**These values should be in the `"messenger": {}` block**

| Variable name | Description | Default value |
|---------------|-------------|---------------|
| `username` | Messenger username | :heavy_multiplication_x: |
| `password` | Messenger password | :heavy_multiplication_x: |
| `forceLogin` | Skips login reviews (if any) | `true` |
| `whitelist` | Messenger chat whitelist (see more [here](whitelist)) | `[]` |
| `format` | Format of the message (see [here](format)) | `*{username}*: {message}` |
| `ignoreEmbeds` | Disables embed parsing from Discord | `false` |
| `sourceFormat` | Format of the source in a Facebook message (see more [here](format)) | `{ "discord": "(Discord)", "messenger": "(Messenger: {name})" }` |

# Discord

**These values should be in the `"discord": {}` block**

| Variable name | Description | Default value |
|---------------|-------------|---------------|
| `token` | Discord token | :heavy_multiplication_x: |
| `guild` | Discord guild (server) | (none) |
| `category` | Discord category name/id on the server | (none) |
| `renameChannels` | Renames channels according to Messenger | `true` |
| `showEvents` | Shows Facebook events on Discord (**note: it's currently broken, see [#275](https://github.com/miscord/miscord/issues/275)**) | `false` |
| `showFullNames` | Shows Facebook users' full names alongside their nicknames on Discord | `false` |
| `createChannels` | Enables creating new channels if not found (enable if you want Miscord to create channels automatically according to your Messenger chats) | `false` |
| `massMentions` | Allows mentioning `@everyone` and `@here` | `true` |