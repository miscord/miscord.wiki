
<table>
  <tr>
    <th>Category</th>
    <th>Config variable</th>
    <th>Description</th>
    <th>Optional</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td rowspan="4">
      Miscord<br />
      <code>*</code>
    </td>
    <td><code>logLevel</code></td>
    <td>Log level (see <a href="https://github.com/npm/npmlog#loglevelprefix-message-">here</a>)</td>
    <td>:heavy_check_mark:</td>
    <td><code>"info"</code></td>
  </tr>
  <tr>
    <td><code>checkUpdates</code></td>
    <td>Checking updates</td>
    <td>:heavy_check_mark:</td>
    <td><code>true</code></td>
  </tr>
  <tr>
    <td><code>errorChannel</code></td>
    <td>Channel/user ID for reporting errors</td>
    <td>:heavy_check_mark:</td>
    <td><code>(none)</code></td>
  </tr>
  <tr>
    <td><code>commandChannel</code></td>
    <td>Channel/user ID for executing config commands</td>
    <td>:heavy_check_mark:</td>
    <td><code>(none)</code></td>
  </tr>
  <tr>
    <td rowspan="9">
      Messenger<br />
      <code>messenger.*</code>
    </td>
    <td><code>username</code></td>
    <td>Messenger username</td>
    <td>:heavy_multiplication_x:</td>
    <td>:heavy_multiplication_x:</td>
  </tr>
  <tr>
    <td><code>password</code></td>
    <td>Messenger password</td>
    <td>:heavy_multiplication_x:</td>
    <td>:heavy_multiplication_x:</td>
  </tr>
  <tr>
    <td><code>forceLogin</code></td>
    <td>Forces logging in to Facebook</td>
    <td>:heavy_check_mark:</td>
    <td><code>false</code></td>
  </tr>
  <tr>
    <td><code>filter.whitelist</code></td>
    <td>Messenger chat filtering (see <a href="filtering">here</a>)</td>
    <td>:heavy_check_mark:</td>
    <td><code>[]</code></td>
  </tr>
  <tr>
    <td><code>filter.blacklist</code></td>
    <td>Messenger chat filtering (see <a href="filtering">here</a>)</td>
    <td>:heavy_check_mark:</td>
    <td><code>[]</code></td>
  </tr>
  <tr>
    <td><code>format</code></td>
    <td>Format of the message (see <a href="format">here</a>)</td>
    <td>:heavy_check_mark:</td>
    <td><code>*{username}*: {message}</code></td>
  </tr>
  <tr>
    <td><code>ignoreEmbeds</code></td>
    <td>Disables embed parsing from Discord</td>
    <td>:heavy_check_mark:</td>
    <td><code>false</code></td>
  </tr>
  <tr>
    <td><code>sourceFormat.discord</code></td>
    <td>Format of the Discord source in message</td>
    <td>:heavy_check_mark:</td>
    <td><code>(Discord)</code></td>
  </tr>
  <tr>
    <td><code>sourceFormat.messenger</code></td>
    <td>Format of the Messenger source in message<br>Group name: <code>{name}</code></td>
    <td>:heavy_check_mark:</td>
    <td><code>(Messenger: {name})</code></td>
  </tr>
  <tr>
    <td rowspan="7">
      Discord<br />
      <code>discord.*</code>
    </td>
    <td><code>token</code></td>
    <td>Discord token</td>
    <td>:heavy_multiplication_x:</td>
    <td>:heavy_multiplication_x:</td>
  </tr>
  <tr>
    <td><code>guild</code></td>
    <td>Discord guild (server)</td>
    <td>:heavy_check_mark:</td>
    <td>(first guild available)</td>
  </tr>
  <tr>
    <td><code>category</code></td>
    <td>Discord category name/id on the server</td>
    <td>:heavy_check_mark:</td>
    <td>(none)</td>
  </tr>
  <tr>
    <td><code>renameChannels</code></td>
    <td>Renames channels according to Messenger</td>
    <td>:heavy_check_mark:</td>
    <td><code>true</code></td>
  </tr>
  <tr>
    <td><code>showEvents</code></td>
    <td>Shows Facebook events on Discord</td>
    <td>:heavy_check_mark:</td>
    <td><code>false</code></td>
  </tr>
  <tr>
    <td><code>showFullNames</code></td>
    <td>Shows Facebook users' full names alongside their nicknames on Discord</td>
    <td>:heavy_check_mark:</td>
    <td><code>false</code></td>
  </tr>
  <tr>
    <td><code>createChannels</code></td>
    <td>Enables creating new channels if not found (enable if you want Miscord to create channels automatically according to your Messenger chats)</td>
    <td>:heavy_check_mark:</td>
    <td><code>false</code></td>
  </tr>
  <tr>
    <td><code>massMentions</code></td>
    <td>Allows mentioning `@everyone` and `@here`</td>
    <td>:heavy_check_mark:</td>
    <td><code>true</code></td>
  </tr>
</table>