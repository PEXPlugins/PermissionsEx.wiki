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
<tr><td>message-format</td><td><code>&lt;%prefix%player%suffix&gt; %message</code></td><td>Default message format. For placeholders look into <a href="#wiki-placeholders">Message Format Placeholders</a> section.</td></tr>
<tr><td>global-message-format</td><td><code>&lt;%prefix%player%suffix&gt; &e%message</code></td><td>Message format for Global Messages, for more details look into <a href="#wiki-ranged-mode">Ranged Mode</a> section.</td></tr>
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
<tr><td>chatmanager.chat.color</td><td>Permission to use color codes in chat messages. Example: <code>Hi &5There!</code></td></tr>
</tbody>
</table>
