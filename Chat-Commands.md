# Chat commands

Commands are what people type in chat starting with `!`, like `!points`. The `!` is a setting (`core.command_prefix`). `!help` lists the commands that are on right now, including reaction and chat game commands.

Core answers commands on the [replies overlay](Overlays-in-OBS) and on Stream Rooms' reply screen, not in your platform chat.

## Command groups

**Settings → Command groups** turns whole sets of commands on or off at once, without a restart.

![Settings → Command groups](images/cmd-groups.jpg)

| Group | Commands | On when |
|---|---|---|
| **core** | `!help`, `!permit` | Always |
| **points** | `!points`, `!balance` | Chat points are on |
| **reactions** | `!tomato`, `!sign`, `!highfive`... | Reactions are on |
| **chat_games** | `!poll`, `!predict`, `!slots`, `!claim`... | Chat games are on |
| **credits** | `!credit`, `!credits` | Credits are on |
| **market** | `!buy`, `!sell`, `!tickers`, `!portfolio` | The Gamer Stonks plugin is on |
| **minecraft**, **factorio**, **openttd**... | Each game's commands | That game's plugin is installed, on and running |

A group tied to a feature is only on while the feature is on, so turning points off also silences `!points`. The **Live** column says whether each group is active right now and why.

## Editing commands

**Settings → Chat commands** lists every command with its **group**, **permission**, **aliases** and **description**. Click one to change it, or **Add command** for a new one. Changes apply at once. (Under the hood this is `config\commands.json`.)

![Settings → Chat commands](images/cmd-commands.jpg)

| Field | What it does |
|---|---|
| **Name** | What chat types, without the `!` |
| **Aliases** | Other names for the same command (`!balance` for `!points`) |
| **Group** | Which command group switches it on and off |
| **Permission** | **public**, **mod** or **admin** ([Admins, mods and permissions](Admins-Mods-and-Permissions)) |
| **Priority** | If two commands share a name, the higher priority wins and the page warns you about the clash |
| **Description** | What `!help` and the dashboard show |

**Who wins a name?** A command in `commands.json` wins over a reaction or a chat game with the same name. The Reactions and Chat games pages list any such clashes.

## Testing a command

**Games → Integrations → Command tester**:

1. Type a command, for example `!tomato @bob x3`.
2. Pick a platform and the roles to pretend (admin, mod, subscriber).
3. Press **Dry run** to see what would happen without doing it, or **Live execute** to do it for real.

![Games → Integrations: the command tester](images/cmd-tester.jpg)

**Live controls** has a smaller dry-run box too (**Try a chat command**), which reaches neither the game nor chat. The Minecraft panel on the Integrations page (with the Minecraft plugin) shows the player's health and lets you push metrics to the stats overlay.

## Built-in commands

### For everyone

| Command | Does | Group |
|---|---|---|
| `!help` | Lists the commands that are on | core |
| `!points`, `!balance` | Your points | points |
| `!credits` | About the end credits | credits |
| `!nothrow` / `!throwok` | Opt out of / into being a reaction target | reactions |
| `!targets` | What can be aimed at in the current room | reactions |

Reaction commands are on [Chat reactions](Chat-Reactions); chat game commands on [Chat games](Chat-Games); market commands on [Gamer Stonks](Gamer-Stonks).

### For admins

| Command | Does |
|---|---|
| `!permit <name> [minutes]` | Lets one person use mod-only commands for a while |

## When a command does nothing

1. **Command groups**: is its group on? The **Live** column says why not.
2. **Chat commands**: its permission, and whether another command owns the name.
3. Is the chatter red-flagged? Red-flagged chatters' commands are ignored.
4. Try it in the **Command tester** with the same platform and roles.
