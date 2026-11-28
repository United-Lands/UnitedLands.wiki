# Chat Commands

Back to [[Commands]].

## Default channels

Each channel command does two things:
- **Without a message**, it switches your active channel, so everything you type from then on goes there.
- **With a message**, it sends that one message to the channel, and your active channel stays the same.

| Command | Alias | Channel |
|---|---|---|
| `/globalchat [message]` | `/gc` | Everyone on the server |
| `/localchat [message]` | `/lc` | Players near you (100 blocks by default) |
| `/settlementchat [message]` | `/sc` | Your settlement |
| `/countrychat [message]` | `/cc` | Your country |
| `/staffchat [message]` | `/stc` | Staff only (needs `united.lands.admin`) |

If you leave or are removed from your settlement or country while you're in its channel, you're moved back to global chat.

## Custom channels

Players can create their own channels. Base command: `/channel` (aliases `/ch`, `/chan`).

| Command | What it does |
|---|---|
| `/channel list` | Lists the channels you can join. |
| `/channel join <channel> [password]` (alias `j`) | Switches to a channel. Password-protected channels need the password. |
| `/channel leave` | Goes back to global chat. |
| `/channel create <name> [password]` (alias `c`) | Creates a channel and switches you into it. |
| `/channel remove <channel>` | Deletes a channel you created. |

- Channel names may only use letters, digits, `_` and `-` (16 characters max by default).
- Each player can own a limited number of channels (1 by default).
- Channels with no activity for a while (3 days by default) are removed automatically.

### Channel owner commands

These need you to be **in** the channel and to be its creator.

| Command | What it does |
|---|---|
| `/channel kick <player>` | Moves a player out of the channel to global chat. |
| `/channel block <player>` | Kicks a player and stops them from rejoining. |
| `/channel unblock <player>` | Lets a blocked player join again. |
| `/channel set color <hexcolor>` | Sets the channel's text color. |
| `/channel set tag <tag>` | Sets the tag shown in front of messages. |
| `/channel set password [password]` | Sets a password. Without one, it removes the password. |
