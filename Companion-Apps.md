# Companion apps

These live in their own downloads, so Stream Core stays small.

| App | What it is | Talks to Core? | Download |
|---|---|---|---|
| **Stream Rooms** | The 3D room with your chat as the audience | Yes | [stream-rooms](https://github.com/sensokasucks/stream-rooms) ([wiki](https://github.com/sensokasucks/stream-rooms/wiki)) |
| **Fridge Chat Credits** | A standalone, lighter version of the end credits | No, it replaces Core | [fridge-chat-credits](https://github.com/sensokasucks/fridge-chat-credits) |
| **Reactive Image** | An audio-reactive picture avatar | No | [flavr-reactive-image](https://github.com/sensokasucks/flavr-reactive-image) |
| **Game plugins** | Minecraft, Factorio, Granvir, OpenTTD and Gamer Stonks | Yes, as plugins | [flavr-game-plugins](https://github.com/sensokasucks/flavr-game-plugins) |

## Stream Rooms

The 3D audience. See [Stream Rooms](Stream-Rooms) for what Core does for it, and its own wiki for everything else.

## Fridge Chat Credits

The end credits roll, without the rest of Stream Core. It listens to the chat platforms itself and drives the same credits overlay, on its own port (3854).

- Use it when you **don't** run Stream Core. If you run Core, use Core's own [End credits](End-Credits) instead; it has the same look and more (the Credits list, movie style).
- Its look keys are the same as Core's credits, so a saved style moves between the two.

## Reactive Image

A small native Windows app for an audio-reactive PNG avatar: idle, soft, speak and loud pictures that follow your microphone, plus custom states on hotkeys or from a tablet (port 3851). Capture its window in OBS or XSplit. It doesn't talk to Core.

## Ports

Every app keeps to its own port, so they can all run at once:

| Port | App |
|---|---|
| 3847 | Factorio helper |
| 3850 | Stream Core |
| 3851 | Reactive Image |
| 3852, 3853 | Minecraft client and server mods |
| 3854 | Fridge Chat Credits |
| 3855 | Granvir |
