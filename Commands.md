# Commands index

- [autochannel](https://github.com/zekroTJA/zekroBot2/wiki/Commands#autochannel)
- [autorole](https://github.com/zekroTJA/zekroBot2/wiki/Commands#autorole)
- [ban](https://github.com/zekroTJA/zekroBot2/wiki/Commands#ban)
- [bf](https://github.com/zekroTJA/zekroBot2/wiki/Commands#bf)
- [broadcast](https://github.com/zekroTJA/zekroBot2/wiki/Commands#broadcast)
- [bug](https://github.com/zekroTJA/zekroBot2/wiki/Commands#bug)
- [cat](https://github.com/zekroTJA/zekroBot2/wiki/Commands#cat)
- [clear](https://github.com/zekroTJA/zekroBot2/wiki/Commands#clear)
- [cmdlogchan](https://github.com/zekroTJA/zekroBot2/wiki/Commands#cmdlogchan)
- [eval](https://github.com/zekroTJA/zekroBot2/wiki/Commands#eval)
- [game](https://github.com/zekroTJA/zekroBot2/wiki/Commands#game)
- [gif](https://github.com/zekroTJA/zekroBot2/wiki/Commands#gif)
- [guild](https://github.com/zekroTJA/zekroBot2/wiki/Commands#guild)
- [id](https://github.com/zekroTJA/zekroBot2/wiki/Commands#id)
- [info](https://github.com/zekroTJA/zekroBot2/wiki/Commands#info)
- [joinmsg](https://github.com/zekroTJA/zekroBot2/wiki/Commands#joinmsg)
- [kick](https://github.com/zekroTJA/zekroBot2/wiki/Commands#kick)
- [leavemsg](https://github.com/zekroTJA/zekroBot2/wiki/Commands#leavemsg)
- [lewd](https://github.com/zekroTJA/zekroBot2/wiki/Commands#lewd)
- [link](https://github.com/zekroTJA/zekroBot2/wiki/Commands#link)
- [msgchan](https://github.com/zekroTJA/zekroBot2/wiki/Commands#msgchan)
- [music](https://github.com/zekroTJA/zekroBot2/wiki/Commands#music)
- [mvall](https://github.com/zekroTJA/zekroBot2/wiki/Commands#mvall)
- [passgen](https://github.com/zekroTJA/zekroBot2/wiki/Commands#passgen)
- [pastebin](https://github.com/zekroTJA/zekroBot2/wiki/Commands#pastebin)
- [perms](https://github.com/zekroTJA/zekroBot2/wiki/Commands#perms)
- [prefix](https://github.com/zekroTJA/zekroBot2/wiki/Commands#prefix)
- [quote](https://github.com/zekroTJA/zekroBot2/wiki/Commands#quote)
- [rand6](https://github.com/zekroTJA/zekroBot2/wiki/Commands#rand6)
- [report](https://github.com/zekroTJA/zekroBot2/wiki/Commands#report)
- [restart](https://github.com/zekroTJA/zekroBot2/wiki/Commands#restart)
- [say](https://github.com/zekroTJA/zekroBot2/wiki/Commands#say)
- [stups](https://github.com/zekroTJA/zekroBot2/wiki/Commands#stups)
- [suggest](https://github.com/zekroTJA/zekroBot2/wiki/Commands#suggest)
- [test](https://github.com/zekroTJA/zekroBot2/wiki/Commands#test)
- [urbandict](https://github.com/zekroTJA/zekroBot2/wiki/Commands#urbandict)
- [user](https://github.com/zekroTJA/zekroBot2/wiki/Commands#user)
- [vkick](https://github.com/zekroTJA/zekroBot2/wiki/Commands#vkick)
- [voicelogchan](https://github.com/zekroTJA/zekroBot2/wiki/Commands#voicelogchan)
- [vote](https://github.com/zekroTJA/zekroBot2/wiki/Commands#vote)
- [xp](https://github.com/zekroTJA/zekroBot2/wiki/Commands#xp)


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


## ban

> Ban a member from the guild with reason and entry in reports database

| | |
| --------- | --------- |
| Permission | 5 |
| Group | GUILDADMIN |
| Aliases |  |

**Usage**

```php
zb:ban <Member mention/ID> <reason>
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
zb:broadcast all <msg>```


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


## cat

> ðŸ˜¼

| | |
| --------- | --------- |
| Permission | 0 |
| Group | FUN |
| Aliases | cats |

**Usage**

```php
zb:cat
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


## joinmsg

> Set a message appearing in notification channel when new member joins the guild

| | |
| --------- | --------- |
| Permission | 4 |
| Group | SETTING |
| Aliases | joinmessage |

**Usage**

```php
zb:joinmsg <message ([m] -> member, [g] -> guild>
```


## kick

> Kick a member from the guild with reason and entry in reports database

| | |
| --------- | --------- |
| Permission | 5 |
| Group | GUILDADMIN |
| Aliases |  |

**Usage**

```php
zb:kick <Member mention/ID> <reason>
```


## leavemsg

> Set a message appearing in notification channel when member leaves the guild

| | |
| --------- | --------- |
| Permission | 4 |
| Group | SETTING |
| Aliases | leavemessage |

**Usage**

```php
zb:leavemsg <message ([m] -> member, [g] -> guild>
```


## lewd

> [R18 | NSFW]  ðŸ’¦

| | |
| --------- | --------- |
| Permission | 0 |
| Group | FUN |
| Aliases | hentai |

**Usage**

```php
zb:lewd
zb:lewd enable/disable
```


## link

> Link voice channels with text channels

| | |
| --------- | --------- |
| Permission | 4 |
| Group | SETTING |
| Aliases | ln |

**Usage**

```php
zb:link <vchan> <tchan>
zb:link reset <vchan> <tchan>
zb:link list
```


## msgchan

> Set a text channel as notification message channel

| | |
| --------- | --------- |
| Permission | 4 |
| Group | SETTING |
| Aliases | notifychan |

**Usage**

```php
zb:msgchan (<name/ID>)
zb:msgchan reset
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


## passgen

> Generatr a random and safe password with some parameters

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | password, pw |

**Usage**

```php
zb:passgen <length> <charset as RegExpr OR Safety Level>
Safety Levels:
0 - ver simple
1 - simple
2 - normal
3 - heavy
4 - ultra heavy```


## pastebin

> Paste some code on pastebin

| | |
| --------- | --------- |
| Permission | 0 |
| Group | MISC |
| Aliases | paste |

**Usage**

```php
zb:pastebin [-t="some title"] [-l=language] <your code here>
// Available languages are listed on https://pastebin.com/api#5.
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
zb:rand6 setops <URL>
zb:rand6 rules
zb:rand6 help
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


## urbandict

> Get a definition from urban dictionary

| | |
| --------- | --------- |
| Permission | 0 |
| Group | CHAT |
| Aliases | udict, ud |

**Usage**

```php
zb:urbandict
zb:urbandict <query> (-i=<index>)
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


## vkick

> Kick a member out of its current voice channel

| | |
| --------- | --------- |
| Permission | 4 |
| Group | MODERATION |
| Aliases | voicekick |

**Usage**

```php
zb:vkick <Member mention/ID/name>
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

