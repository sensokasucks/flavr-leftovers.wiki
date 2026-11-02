# Chat points and people

## Chat points

Points are Stream Core's own currency, kept in its database on your PC. Chatters earn them by chatting, and spend them on reactions, chat games and Gamer Stonks shares.

Turn them on under **Settings → Points, permissions + chat → Chat points**:

| Setting | What it does | Default |
|---|---|---|
| **Chat points** | The main switch | Off |
| **Points per message** | Earned for chatting | 1 |
| **Cooldown** | Seconds between awards per person, so spam earns nothing | 30 |
| **Points per sub** | New sub or resub (also YouTube memberships) | 500 |
| **Points per follow** | First follow only, so unfollow + refollow pays nothing | 250 |
| **Points per gifted sub** | To the gifter, for each sub or membership they gift | 1000 |
| **Points per YouTube gift** | To the sender, per gift bought with Jewels | 0 (off) |

Chatters check theirs with `!points` (or `!balance`). Turning points off also silences `!points` (the *points* [command group](Chat-Commands#command-groups) follows the switch).

### What points pay for

| Spend | Where | Page |
|---|---|---|
| Reactions with a cost (confetti is 25 by default) | `🎉`, `!tomato x5`... | [Chat reactions](Chat-Reactions) |
| Predictions, duels, slots, heists | `!predict`, `!duel`, `!slots`, `!heist` | [Chat games](Chat-Games) |
| Bumping a request | `!bump` (100) | [Chat games](Chat-Games) |
| A front-row seat in Stream Rooms | `!seat front` (50) | [Chat games](Chat-Games) |
| Gamer Stonks shares | `!buy` | [Gamer Stonks](Gamer-Stonks) |
| OpenTTD company cash | `!invest` | [Game integrations](Game-Integrations) |

Ways to earn besides chatting: `!claim` once per stream (50), predictions and games, trivia (100 for the first right answer), [custom flags](Chat-History-and-Flags#custom-flags) that give points, and admins giving them by hand.

## Users & points

**People → Users & points** lists everyone Core has seen, with their points and the accounts linked to them. Search by name. Click a person to open their page:

![People → Users & points](images/users.jpg)

- **Adjust points**: type `50` or `-20` and a reason, then **Apply**. The button answers "Gave 50 points to Bob (now 1,250)".
- **Note**: a private note about this person.
- **Chat log**: opens [Chat history](Chat-History-and-Flags) with only their lines. **Download CSV** saves what they wrote.
- **Red-flag**: keeps them off your stream ([Red flags](Chat-History-and-Flags#red-flags)).

### One person, several platforms

If someone chats on both Kick and Twitch, they can keep one balance:

- **Link another platform account**: pick the platform and type their name there. If Core already knows that name, the two become one person and their points add up. If not, their first chat line on that platform joins this person.
- **Merge another person into this one**: type part of their name, press **Find** and pick them from the list. Core asks first, naming both people and their points, because **a merge can't be undone**.

Clicking a name on the Chat history page opens the same person page.

## Keeping points safe

- Points live in `data\stream_core.db`. **Back up the `data` folder** if your chatters' points matter to you, and copy it when you [update](Updating).
- Core's points ledger checks and takes points in one step, so two quick commands can't spend the same points twice.
- Red-flagged chatters earn nothing and can't spend.
- Overlays and web pages can't hand out points: only the dashboard (with the admin token), chat commands and the game links can ([Safety](Safety)).
