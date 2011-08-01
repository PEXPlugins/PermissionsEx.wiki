ChatManager - новая функция PEX представленная в версии 1.13 призванная предоставить быструю, out-of-box functionality of conventional chat plugin like a iChat or HeroChat. ChatManager предоставлять довольно гибкие возможности для настройки чата, вроде per-user/group message format, ranged chat, global chat mode. Естественно ChatManager предоставляет базовые возможности of chat plugin, like custom message format, chat coloring, prefixes/suffixes.

## Configuration  
**ChatManager is disabled by default**, to enable ChatManager you have to edit <code>plugins/ChatManager/config.yml</code>:

    enable: true
    ranged-mode: false
    chat-range: 100.0
    message-format: '<%prefix%player%suffix> %message'
    global-message-format: '<%prefix%player%suffix> &e%message'

### Configuration properties
<table width="100%">
<thead><tr><th width="20%">Property</th><th>Default Value</th><th>Description</th></tr></thead>
<tbody>
<tr><td>enable</td><td>false</td><td>Determines what ChatManager is enabled or not</td></tr>
<tr><td>ranged-mode</td><td>false</td><td>Enables Ranged Mode, special mode when any chat message have limited range. This means what message can be recieved only in specified range. For more details look into <a href="#wiki-ranged-mode">Ranged Mode</a> section</td></tr>
<tr><td>chat-range</td><td>100</td><td>Amount of blocks in which chat message can be heard by default. Matter only if ranged mode is enabled</td></tr>
<tr><td>message-format</td><td><code>&lt;%prefix%player%suffix&gt; %message</code></td><td>Default message format. For placeholders look into <a href="#placeholders">Message Format Placeholders</a> section.</td></tr>
<tr><td>global-message-format</td><td><code>&lt;%prefix%player%suffix&gt; &e%message</code></td><td>Message format for Global Messages, for more details look into <a href="#ranged-mode">Ranged Mode</a> section.</td></tr>
</tbody>
</table>

### User/Group options
Also it's possible to specify user/group specific settings. For example you can enable Ranged Mode only for specific groups, change their chat range, specify them message format. They are almost identical to Configuration properties.
If not specified than values from configuration file would be used.

<table width="50%">
<thead><tr><th width="40%">Option</th><th>Description</th></tr></thead>
<tbody>
<tr><td>force-ranged-mode</td><td>Enables Ranged Mode for specific user/group.</tr>
<tr><td>chat-range</td><td>Chat range for user/group, in blocks.</td></tr>
<tr><td>message-format</td><td>Message format.</td></tr>
<tr><td>global-message-format</td><td>Message format for global messages.</td></tr>
</tbody>
</table>

### Permissions
ChatManager also have few permissions:
<table width="50%">
<thead><tr><th width="40%">Permission</th><th>Description</th></tr></thead>
<tbody>
<tr><td>chatmanager.chat.global</td><td>Permission to send global messages when ranged mode enabled.</td></tr>
<tr><td>chatmanager.chat.color</td><td>Permission to use color codes in chat message. Example: <code>Hi &5There!</code></td></tr>
</tbody>
</table>

## Ranged Mode <a name="wiki-ranged-mode"></a>
ChatManager consist Ranged Mode feature. When this mode enabled any message is limited by specified range. By default range equals 100 blocks. Also there is special feature - Global Message, which require special permission (<code>chatmanager.chat.global</code>) and gives ability. Global Message is message which not limited by range like any other. To send global message you have to type "!" sign **before** message text, example: <code>!Hi everyone, i have good new for you!</code>. Also Global Message have own message format and by default colored in orange color. Check <code>global-message-format</code> configuration property for details.

## Message Format Placeholders <a name="wiki-placeholders"></a>
<table width="50%">
<thead><tr><th>Placeholder</th><th>Description</th></tr></thead>
<tbody>
<tr>
    <td><code>%message</code></td><td>Message text itself.</td>             
</tr>
<tr>
    <td><code>%player</code></td><td>Sender name</td>
</tr>
<tr>
    <td><code>%prefix</code></td><td>Sender prefix</td>
</tr>
<tr>
    <td><code>%suffix</code></td><td>Sender suffix</td>
</tr>
<tr>
    <td><code>%world</code></td><td>World name of sender.</td>
</tr>
</tbody>
</table>

### Time placeholders
ChatManager also have time placeholders which given from php date() function. But only Time related placeholders were implemented.
<table width="100%">
<thead><tr><th>Placeholder</th><th>Description</th><th>Placeholder</th><th>Description</th></tr></thead>
<tbody>
<tr>
<td><code>%H</code></td><td>24-hour format of an hour with leading zeros: <code>00-23</code></td>
<td><code>%i</code></td><td>Minutes with leading zeros: <code>00-59</code></td></tr>
<tr><td><code>%h</code></td><td>12-hour format of an hour with leading zeros: <code>01-12</code></td>
<td><code>%s</code></td><td>Seconds, with leading zeros: <code>00-59</code></td></tr>
<tr><td><code>%G</code></td><td>24-hour format of an hour without leading zeros: <code>0-23</code></td>
<td><code>%a</code></td><td>Lowercase Ante meridiem and Post meridiem: <code>am or pm</code></td></tr>
<tr><td><code>%g</code></td><td>12-hour format of an hour without leading zeros: <code>1-12</code></td>
<td><code>%A</code></td><td>Uppercase Ante meridiem and Post meridiem: <code>AM or PM</code></td></tr>
</tbody>
</table>