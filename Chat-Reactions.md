# Chat reactions

A reaction is an emoji, an emote or a `!command` in chat that plays an effect: tomatoes, a boot, confetti, the lights flickering, a sign over someone's head. They play in [Stream Rooms](Stream-Rooms). When Stream Rooms isn't running, the reactions overlay plays the simpler ones on your stream instead.

**Core owns every rule** (who may, cooldowns, costs, who can be targeted); the game only draws what Core sends and reports back what happened. If the game can't play a reaction, Core gives the points back.

## Settings → Reactions

![Settings → Reactions](images/reactions.jpg)

Saving applies at once.

| Setting | What it does |
|---|---|
| **Reactions on** | The main switch |
| **Send effects to** | *auto* (Stream Rooms when it's connected, otherwise the reactions overlay, otherwise refused with "the stage isn't open"), *Stream Rooms only*, or *reactions overlay only*. Nothing is charged for a refused reaction. |
| **Who can be targeted** | *Everyone, until they opt out* (`!nothrow`), or *only people who opted in* (`!throwok`) |
| **Admins don't pay** | Admins use costed reactions for free |
| **Refund points if Stream Rooms can't play it** | Points come back when the game reports it couldn't play |
| **Lines Stream Rooms may post per minute** | A cap on the game's own reply lines |
| **Chat replies** | Answers about cooldowns and costs. Emoji triggers never get a reply, so chat isn't spammed. |
| **Pictures** | Upload pictures to throw (they go into [Stored files](Stored-Files)) |

### Each reaction

Click a reaction in the list to edit it:

| Field | What it does |
|---|---|
| **Triggers** | Emoji (`🍅`), emote names (`FLASHBANG`), commands (`!tomato`) |
| **Effect** | What plays (throw, rain, confetti, lights...), with its own settings (object, impact, colours...) |
| **Who** | public, mod or admin; optionally subs or VIPs only (mods and admins always pass) |
| **Cooldowns** | Per person, for everyone, and per target, in seconds |
| **Cost** | Points per use (needs chat points on) |
| **How many** | The most one message may fire (`🍅🍅🍅`, `!tomato x5`), and how many a bare command fires (**Per command**, for a `!barrage` of 10) |
| **Replies** | The wording of its answers |

## How chat uses them

| Typed in chat | What happens |
|---|---|
| `🍅` | Throws a tomato at the stage. `🍅🍅🍅` throws three (each one costs). |
| `🍅 @bob` or `!tomato @bob` | At that chatter's seat. The first `@mention` in the message is the target. |
| `!tomato screen`, `!tomato presenter 2`, `!tomato podium2`, `!tomato webcam`, `!tomato chat` | At a spot on the stage. Names ignore case, spaces, `_` and `-`. |
| `!tomato x5`, `!tomato @bob 5` | Five at once, up to the reaction's limit. (After a spot name, use `x3`: `!tomato presenter 2` means presenter 2.) |
| `!sign GO TEAM` | A sign over your own head for 20 seconds |
| `!sleep` (`!nap`), `!snack` (`!popcorn`), `!phone` | 💤, 🍿 or a lit-up phone at your seat |
| `!highfive @name` (`!hi5`) | You both jump and high-five across the room |
| `!nothrow` / `!throwok` | Opt out of, or into, being a target |
| `!targets` | Lists what can be aimed at in the current room |

**An emote can be the thrown object.** Core remembers every emote it has seen in chat (Twitch, BTTV, FFZ, 7TV, YouTube custom emoji, Kick), so a reaction whose object is `KEKW` throws that emote's picture once someone has used it.

## The reactions that come with Core

| Reaction | Triggers | Effect |
|---|---|---|
| Tomato | 🍅, `!tomato` | Thrown at a target; splats and sticks |
| Roses | 🌹, 💐, `!rose`, `!roses` | Thrown flowers |
| Confetti | 🎉, `!confetti` | Confetti burst (25 points by default) |
| Wiggle | `!wiggle`, `!dance` | The audience wiggles |
| Boot | 🥾, `!boot` | Throws the boot picture; bounces |
| Sign | `!sign <text>` | A sign over your own head |
| Sleep, Snack, Phone | `!sleep`, `!snack`, `!phone` | 💤, 🍿 or a lit-up phone at your seat |
| High five | `!highfive @name` | You both jump and high-five |
| Flashbang | Kick emote FLASHBANG | A white flash |
| Police lights | 🚨, Kick emote POLICE | Red and blue room lights |
| This is fine | Kick emote ThisIsFine | Cartoon fire on the stage |
| Dono wall | Kick emote DonoWall | A big shout "🧱 DONO WALL 🧱" |

New built-in reactions are added to your list once; if you delete one, it stays deleted.

## Effects

| Plays in | Effects |
|---|---|
| **Stream Rooms and the reactions overlay** | throw, fall down, rain, float up, confetti, big shout, camera shake, fireworks |
| **Stream Rooms only** | pile up, wiggle, stand and cheer, stadium wave, spotlight, lights (flicker, dim, tint, flash, police), meter, crowd motion (wiggle, jump, cheer, wave, spin, dance), sign, seat prop, high five, seat move, seat swap, stage fire |

Stream Rooms tells Core which effects it can play and which targets the current room has, so chat never asks for something the room can't do.

## Pictures

A reaction can throw, drop or float a picture instead of an emoji: set its **Object** to `img:` and the picture's name, for example `img:catjam`.

- **Any picture in [Stored files](Stored-Files)** (PNG, JPEG, GIF, WebP) can be thrown. A picture you already use for an alert needs no second upload. The Object box suggests them all.
- Uploading on **Settings → Reactions → Pictures** stores the picture under the name you type.
- Stored files shows which reactions use each picture. Renaming it there updates those reactions; deleting it puts them back to their default object (or the built-in picture of the same name, like the boot).
- Animated GIFs play.

## The reactions overlay (without Stream Rooms)

Add `http://127.0.0.1:3850/overlay/reactions.html` as a full-screen, transparent Browser source. It plays the effects in the first row of the table above when Stream Rooms isn't connected.

| Switch | What it does |
|---|---|
| `any=1` | Play even while Stream Rooms is connected |
| `scale=1.5` | Bigger or smaller (0.3 to 4) |
| `debug=1` | Show a log on the page |

## When tomatoes don't fly

1. **Reactions on**, and **Send effects to** isn't sending them somewhere that isn't running.
2. The reaction's permission, cooldown and cost.
3. Points on, if it costs any, and the chatter has enough.
4. The target didn't type `!nothrow`, and the sender isn't red-flagged.
5. In Stream Rooms: **Play reactions** on (Games tab). Without Stream Rooms, add the reactions overlay.
6. A chat command with the same name wins over the reaction; the Reactions page lists clashes.
