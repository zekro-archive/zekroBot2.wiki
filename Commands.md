# Commands index

- [autochannel](https://github.com/zekroTJA/zekroBot2/wiki/Commands#autochannel)
- [broadcast](https://github.com/zekroTJA/zekroBot2/wiki/Commands#broadcast)
- [bf](https://github.com/zekroTJA/zekroBot2/wiki/Commands#bf)
- [id](https://github.com/zekroTJA/zekroBot2/wiki/Commands#id)
- [restart](https://github.com/zekroTJA/zekroBot2/wiki/Commands#restart)
- [mvall](https://github.com/zekroTJA/zekroBot2/wiki/Commands#mvall)
- [guild](https://github.com/zekroTJA/zekroBot2/wiki/Commands#guild)
- [vote](https://github.com/zekroTJA/zekroBot2/wiki/Commands#vote)
- [quote](https://github.com/zekroTJA/zekroBot2/wiki/Commands#quote)
- [user](https://github.com/zekroTJA/zekroBot2/wiki/Commands#user)
- [autorole](https://github.com/zekroTJA/zekroBot2/wiki/Commands#autorole)
- [info](https://github.com/zekroTJA/zekroBot2/wiki/Commands#info)
- [test](https://github.com/zekroTJA/zekroBot2/wiki/Commands#test)
- [perms](https://github.com/zekroTJA/zekroBot2/wiki/Commands#perms)
- [game](https://github.com/zekroTJA/zekroBot2/wiki/Commands#game)
- [say](https://github.com/zekroTJA/zekroBot2/wiki/Commands#say)
- [eval](https://github.com/zekroTJA/zekroBot2/wiki/Commands#eval)
- [prefix](https://github.com/zekroTJA/zekroBot2/wiki/Commands#prefix)
- [clear](https://github.com/zekroTJA/zekroBot2/wiki/Commands#clear)
- [report](https://github.com/zekroTJA/zekroBot2/wiki/Commands#report)
- [cmdlogchan](https://github.com/zekroTJA/zekroBot2/wiki/Commands#cmdlogchan)
- [voicelogchan](https://github.com/zekroTJA/zekroBot2/wiki/Commands#voicelogchan)
- [stups](https://github.com/zekroTJA/zekroBot2/wiki/Commands#stups)
- [bug](https://github.com/zekroTJA/zekroBot2/wiki/Commands#bug)
- [xp](https://github.com/zekroTJA/zekroBot2/wiki/Commands#xp)
- [rand6](https://github.com/zekroTJA/zekroBot2/wiki/Commands#rand6)
- [music](https://github.com/zekroTJA/zekroBot2/wiki/Commands#music)
- [gif](https://github.com/zekroTJA/zekroBot2/wiki/Commands#gif)
- [suggest](https://github.com/zekroTJA/zekroBot2/wiki/Commands#suggest)


---

# Commands

## autochannel

> Manage automatic voice channels

| | |
| --------- | --------- |
| Permission | 3 |
| Group | GUILDADMIN |
| Aliases | autochan, ac, autochans |

**Usage**

```php
zb:autochannel set <channel>
zb:autochannel unset <channel>
zb:autochannel list
```


## broadcast

> Send messages to all servers or server owners

| | |
| --------- | --------- |
| Permission | 999 |
| Group | ADMIN |
| Aliases | bcast, bc |

**Usage**

```php
zb:broadcast owners <msg>
zb:broadcast all <msg>
```


## bf

> Execute some brainfuck code

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | brainfuck, bfck |

**Usage**

```php
zb:bf -c <code> [-i "<input>"] [-v] [-b <cellsize>]
```


## id

> Get elements by ID or IDs of elements

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | whois, whatis, identify |

**Usage**

```php
zb:id <ID>
zb:id <name>
```


## restart

> Restart the bot

| | |
| --------- | --------- |
| Permission | 100 |
| Group | ADMIN |
| Aliases |  |

**Usage**

```php
zb:restart
```


## mvall

> Move all members in current channel to another

| | |
| --------- | --------- |
| Permission | 2 |
| Group | MODERATION |
| Aliases | moveall, mv |

**Usage**

```php
zb:mvall <channel>
```


## guild

> Get information about guild

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | guildstats, server |

**Usage**

```php
zb:guild
```


## vote

> Create a vote

| | |
| --------- | --------- |
| Permission | 0 |
| Group | CHAT |
| Aliases | poll |

**Usage**

```php
zb:vote <title> | <answer 1> | <answer 2> | <...>
zb:vote close
```


## quote

> Quote a message of any channel in the guild

| | |
| --------- | --------- |
| Permission | 0 |
| Group | CHAT |
| Aliases | q |

**Usage**

```php
zb:user <messageID>
```


## user

> Get information about user on guild

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | member, userinfo, uinfo, profile |

**Usage**

```php
zb:user <user>
zb:user
```


## autorole

> Set the role users will automatically get after joining the guild

| | |
| --------- | --------- |
| Permission | 5 |
| Group | GUILDADMIN |
| Aliases | guildrole, joinrole |

**Usage**

```php
zb:autorole <role>
zb:autorole reset
```


## info

> Get info about the bot

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | about |

**Usage**

```php
zb:info
```


## test

> Just for testing purposes

| | |
| --------- | --------- |
| Permission | 999 |
| Group | DEBUG |
| Aliases |  |

**Usage**

```php
no help
```


## perms

> Set the permission levels for specific roles

| | |
| --------- | --------- |
| Permission | 5 |
| Group | SETTING |
| Aliases | permroles, perm, permlvl |

**Usage**

```php
zb:perms <LVL>, <role1>, <role2>, ...
zb:perms list
zb:perms reset <lvl>
```


## game

> Set messages the bot should show in playing text

| | |
| --------- | --------- |
| Permission | 999 |
| Group | SETTING |
| Aliases | playing, botmsg |

**Usage**

```php
zb:game msg <message 1>, <message 2>, ...
zb:game type <playing, streaming, listening, watching>
zb:game url <twitch url>
zb:game reset
```


## say

> Send an embed message with the bot

| | |
| --------- | --------- |
| Permission | 2 |
| Group | CHAT |
| Aliases | saymsg |

**Usage**

```php
zb:say <message>
zb:say -e <message>
zb:say -e:<color> <message>
zb:say colors
```


## eval

> evaluate code with this command

| | |
| --------- | --------- |
| Permission | 999 |
| Group | ADMIN |
| Aliases | evaluate, exec |

**Usage**

```php
zb:eval <js code>
zb:eval objects
```


## prefix

> Register a guild specific prefix

| | |
| --------- | --------- |
| Permission | 5 |
| Group | GUILDADMIN |
| Aliases | pre, guildpre, guildprefix |

**Usage**

```php
zb:prefix <new prefix>
zb:prefix
```


## clear

> Clear an ammount of messages in a chat

| | |
| --------- | --------- |
| Permission | 4 |
| Group | MODERATION |
| Aliases | purge, clean |

**Usage**

```php
zb:clear <ammount>
zb:clear <ammount> <user>
zb:prefix
```


## report

> Report a user or get information about recent reports

| | |
| --------- | --------- |
| Permission | 4 |
| Group | MODERATION |
| Aliases | rep |

**Usage**

```php
zb:report <VictimID/Mention>
zb:report list <ID/Mention>
```


## cmdlogchan

> Set command log channel

| | |
| --------- | --------- |
| Permission | 4 |
| Group | SETTING |
| Aliases | cmdlog |

**Usage**

```php
zb:cmdlogchan <channel>
```


## voicelogchan

> Set voice log channel

| | |
| --------- | --------- |
| Permission | 4 |
| Group | SETTING |
| Aliases | voicelog |

**Usage**

```php
zb:voicelogchan <channel>
```


## stups

> Send someone a nudge with the bot

| | |
| --------- | --------- |
| Permission | 0 |
| Group | CHAT |
| Aliases | nudge, msg, pn |

**Usage**

```php
zb:stups <user> <message>
```


## bug

> Get info how to submit a bug or suggestion

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | suggestion, bugreport, issue |

**Usage**

```php
zb:bug
```


## xp

> Get information about your level status and guilds best list

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | lvl, level |

**Usage**

```php
zb:xp
zb:xp <user>
zb:xp list
```


## rand6

> Play RANDOM6SIEGEÂ© game

| | |
| --------- | --------- |
| Permission | 0 |
| Group | FUN |
| Aliases | r, r6 |

**Usage**

```php
zb:rand6 d
zb:rand6 a
zb:rand6 r
zb:rand6 list
zb:rand6 listops
zb:rand6 help
```


## music

> Play music from youtube with the bot

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | m |

**Usage**

```php
zb:music
```


## gif

> Display some gifs from giphy

| | |
| --------- | --------- |
| Permission | 0 |
| Group | CHAT |
| Aliases |  |

**Usage**

```php
zb:gif <search query> (<index>)
```


## suggest

> Submit your guggestions about this bot

| | |
| --------- | --------- |
| Permission | 0 |
| Group | CHAT |
| Aliases | wish |

**Usage**

```php
zb:suggest <message>
```

