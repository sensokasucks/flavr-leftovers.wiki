# Admins, mods and permissions

Every command, reaction and chat game has a **permission**: who may use it. Stream Core decides that the same way on every platform.

## Your admins and mods

**Settings → Points, permissions + chat → Permissions** lists your **Admins** and **Mods**, one name per line.

![Settings → Points, permissions + chat](images/cfg-points.jpg)

### How to write names

| Platform | Write | Why |
|---|---|---|
| **Kick** | `kick:name` | Best written with the platform in front. |
| **Twitch** | `twitch:name` | Same. |
| **YouTube** | `youtube:UC…` (the channel id) | YouTube display names can be copied by anyone. Core prints a chatter's channel id in its black window the first time they chat. |

A **plain name** (no platform in front) matches Kick and Twitch logins, and case doesn't matter. But when **both Kick and Twitch are on**, a plain name only counts on the platform where it's your own channel name, because anyone could register that name on the other platform. The black window lists the names that need fixing when Core starts.

The setup wizard writes your own channel as `twitch:yourname` / `kick:yourname` for you.

## What the roles mean

| Role | Who | What they can do |
|---|---|---|
| **public** | Everyone | Commands and reactions marked public |
| **sub** | Subscribers (and YouTube members) | Things that ask for subs, if the command or reaction asks for it |
| **VIP** | Twitch VIPs | Things that ask for VIPs |
| **mod** | Your **Mods** list (and anyone you `!permit`); for chat games also the platform's own moderators | Everything public, plus mod commands (`!poll`, `!predict`, `!trivia`, `!curtain`...) |
| **admin** | Your **Admins** list | Everything. Admins also pay nothing for reactions unless you untick **Admins don't pay** on the Reactions page. |

Mods and admins pass every check, including sub-only and VIP-only ones.

> **Note:** your platform moderators (the green sword on Twitch, for example) count as mods for **chat games** (`!poll`, `!predict`, `!trivia`, `!curtain`...) straight away. For **chat commands** and **reactions** marked *mod*, only people on Core's **Mods** list (or with a `!permit`) count. Put your trusted mods on the list to be sure.

## Letting someone in for a while

`!permit <name> [minutes]` (admins only) lets one person use mod-only commands for a while, for example a guest running a poll.

## Where else permissions show up

- [Chat commands](Chat-Commands): each command's **Permission** column.
- [Chat reactions](Chat-Reactions): each reaction's **who** (public, mod, admin, optionally subs or VIPs only).
- [Chat games](Chat-Games): mod commands run polls, predictions, trivia, ratings and the curtain.
- [Custom flags](Chat-History-and-Flags#custom-flags) and red flags skip mods and the streamer unless you untick **Never flag moderators or the streamer**.
- The **Command tester** ([Chat commands](Chat-Commands#testing-a-command)) lets you pretend to be admin, mod or subscriber to check a permission.
