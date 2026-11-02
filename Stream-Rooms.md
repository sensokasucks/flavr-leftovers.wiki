# Stream Rooms

[Stream Rooms](https://github.com/sensokasucks/stream-rooms) is the 3D room that goes with Stream Core: a big screen shows the video you're watching, and your chatters sit in the seats as an audience with speech bubbles. It has its own wiki: **[github.com/sensokasucks/stream-rooms/wiki](https://github.com/sensokasucks/stream-rooms/wiki)**.

> **Versions:** Stream Core 2026.11.1 goes with **Stream Rooms 2026.11.1**. The [Audience looks](Audience-Looks) page needs both.

## Connecting

Stream Rooms connects to Core on its own: in Stream Rooms, **Chat tab → Connect**, with the address `ws://127.0.0.1:3850/ws`. Start Core first; if Core starts later or restarts, Stream Rooms reconnects by itself.

## What Core does for Stream Rooms

| Feature | Set up in Core | What happens in the room |
|---|---|---|
| **The audience** | [Connect your platforms](Connecting-Chat-Platforms) | Every chatter takes a seat and talks in a speech bubble, with their picture, emotes, reply lines and title |
| **How they look** | **Overlays → [Audience looks](Audience-Looks)** | Bubble colours and shapes, silhouettes, your own pictures, a look per group |
| **Profile pictures** | Pictures card; **Connect Twitch** for Twitch | Pictures fill the silhouettes' heads |
| **Hide a picture** | **Never show a picture for** | Same list as Stream Rooms' **Hide pictures of**; each adds to the other |
| **Reactions** | **Settings → [Reactions](Chat-Reactions)** | Tomatoes land on seats, signs go up, lights flicker, the crowd dances |
| **Chat games** | **On stream → [Chat games](Chat-Games)** | Boards on the reply screen; crowd moments; `!seat` and `!swap` move people |
| **Answers to commands** | [Chat commands](Chat-Commands) | Shown on the room's reply screen and chat windows |
| **The curtain** | **Live controls → Stage curtain**, or mods' `!curtain open` / `close` / `reveal` | The curtain closes, opens, or does the big reveal |
| **Keeping trolls out** | **People → [Red flags](Chat-History-and-Flags#red-flags)** | Red-flagged chatters leave their seat and the chat windows, and nothing more from them reaches the room |

## How they talk to each other

- Stream Rooms tells Core **which effects the current room can play** and **which targets it has** (the screen, the webcam, each chatter's seat, each presenter and podium), so reactions never ask for something the room can't do. `!targets` in chat lists them.
- Stream Rooms reports whether each reaction played. If it couldn't, Core refunds the points (with **Refund points if Stream Rooms can't play it** on).
- Stream Rooms sends its **Hide pictures of** list, which Core adds to **Never show a picture for**.
- On the Stream Rooms side, the Audience tab's **Bubbles show** decides which messages get a speech bubble in a busy chat (paid, highlighted, replies...). Core sends every message either way.
- Core sends the **Audience looks** when Stream Rooms connects and after every change. Stream Rooms downloads silhouette pictures once and remembers the looks.

## Safety

The link Stream Rooms uses can post replies and trigger refunds, so Core only accepts it from a program, never from a web page in a browser (even one on your own PC). See [Safety](Safety).
