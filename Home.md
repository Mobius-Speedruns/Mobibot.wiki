# Welcome to the Mobibot Wiki

Mobibot is a Twitch bot that provides **information and stats about Minecraft speedruns**.

---

## Quickstart
Use the following to link your minecraft username to your twitch name.

`!link <your_minecraft_username>`

Use join if you want the bot to join your twitch channel.

`!join <your_minecraft_username>`

## Linking Mobibot to your channel/account

You can join or leave **inside any Twitch channel's chat** that currently uses Mobibot.  

Mobibot is actively used at: [**mobiusspeedruns**](https://www.twitch.tv/mobiusspeedruns) – feel free to start there!

| Command | Description |
|---------|-------------|
| `!join <minecraft_username>` | Mobibot joins your channel and associates it with the provided Minecraft username. |
| `!leave` | Removes Mobibot from your channel entirely. |
| `!link <minecraft_username>` | Updates or adds the association between your Twitch account and Minecraft username. |
| `!unlink` | Removes the association between Twitch and Minecraft username. |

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
| `!wasted` | Returns the total time wasted during a the session. |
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

| Command | Description | Example |
|---------|-------------|---------|
| `+elo <player> <season>` | Returns the current MCSR Ranked elo of the runner. | +elo Inverted_Mobius, +elo Inverted_Mobius 8 |
| `+lastmatch <player> <season>` | Returns the last MCSR Ranked game played by the runner. | +lastmatch Inverted_Mobius, +lastmatch Inverted_Mobius 8 |
| `+record <player1> <player2> <season>` | Returns vs record of player1 against player2. | +record Inverted_Mobius Infume |
| `+winrate <player> <season>` | Returns the overall winrate and winrate per seed type of the runner. | +winrate Inverted_Mobius |
| `+average <player> <season>` | Returns the overall completion average and average per seed type of the runner. | +record Inverted_Mobius Infume |
| `+leaderboard <season>` | Returns the current leaderboard for the season. | +leaderboard 8, +lb 9 |

---

## Acknowledgements

Special thanks to [**oshy**](https://www.twitch.tv/oshy), who originally created Oshbot and heavily inspired Mobibot.  

Created by [**mobiusspeedruns**](https://www.twitch.tv/mobiusspeedruns)
