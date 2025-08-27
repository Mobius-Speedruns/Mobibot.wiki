# Welcome to the Mobibot Wiki

Mobibot is a Twitch bot that provides **information and stats about Minecraft speedruns**.

---

## Linking Mobibot to your channel/account

You can join or leave **inside any Twitch channel's chat** that currently uses Mobibot.  

Mobibot is actively used at: [**mobiusspeedruns**](https://www.twitch.tv/mobiusspeedruns) – feel free to start there!

| Command | Description |
|---------|-------------|
| `!join <minecraft_username>` | Mobibot joins your channel and associates it with the provided Minecraft username. |
| `!link <minecraft_username>` | Updates or adds the association between your Twitch account and Minecraft username. |
| `!leave` | Removes Mobibot from your channel entirely. |
| `!unlink` | Removes the association between Twitch and Minecraft username. **Mobibot will remain in your channel.** |

---

## How to Use Mobibot

Mobibot commands have **two modes of usage**:

1. **`!`** – Uses the **current streamer’s Minecraft username** for the command.  
2. **`+ <minecraft_username>`** – Uses the Minecraft username you provide.  
   * If no username is provided, Mobibot will attempt to find your associated Minecraft username (if you’ve linked your account).

---

## Commands

More commands are coming soon!  
If you have suggestions, feel free to [raise an issue](https://github.com/Mobius-Speedruns/Mobibot/issues) or ask in Twitch chat.  

Commands can be used with either `!` or `+`.

### RSG Commands

| Command | Description |
|---------|-------------|
| `!session` | Returns the session stats of the runner. |
| `!pb` | Returns the personal best time in RSG for the runner. |
| `!lastpace` | Returns the last pace of the runner. |
| `!lastnether` | Returns the last run of the runner that reached the Nether. |
| `!lastenter` | Returns the last run of the runner that reached the Nether. |
| `!lastbastion` | Returns the last run of the runner that reached the Bastion. |
| `!lastfortress` | Returns the last run of the runner that reached the Fortress. |
| `!lastblind` | Returns the last run of the runner that reached the first portal/blind. |
| `!laststronghold` | Returns the last run of the runner that reached the Stronghold. |
| `!lastend` | Returns the last run of the runner that reached the End. |
| `!lastfinish` | Returns the last run of the runner that was completed. |
| `!lastcompletion` | Returns the last run of the runner that was completed. |
| `!resets` | Returns the total number of resets of the runner. |
| `!seedwave` | Fetchs the current seedwave. |

### MCSR Ranked Commands

| Command | Description |
|---------|-------------|
| `!elo` | Returns the current MCSR Ranked elo of the runner. |
| `!lastmatch` | Returns the last MCSR Ranked game played by the runner. |
| `!winrate` | Returns the overall winrate and winrate per seed type of the runner. |
| `!record <player1> <player2>` | Returns vs record of player1 against player2. |
| `!average` | Returns the overall completion average and average per seed type of the runner. |
| `!leaderboard` | Returns the current leaderboard for the season. |

---

## Acknowledgements

Special thanks to [**oshy**](https://www.twitch.tv/oshy), who originally created Oshbot and heavily inspired Mobibot.  

Created by [**mobiusspeedruns**](https://www.twitch.tv/mobiusspeedruns)
