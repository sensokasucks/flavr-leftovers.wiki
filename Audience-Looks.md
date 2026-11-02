# Audience looks

**Overlays → Audience looks** decides how your chat audience looks in [Stream Rooms](https://github.com/sensokasucks/stream-rooms/wiki): the speech bubbles chatters talk in, the silhouettes they sit as, and a different look for mods, VIPs, subscribers or one platform.

*New in Stream Core 2026.11.1.* Stream Rooms used to have a **Bubble colours** option of its own; it moved here, together with a much bigger look editor, to keep Stream Rooms' panel tidy. It needs **Stream Rooms 2026.11.1 or newer**; older Stream Rooms versions ignore it.

![Neon bubbles and a random mix of silhouettes in the Lecture Hall (Panel)](images/looks-in-room.png)

## How it works

- Every change **saves on its own** after a moment. There's no Save button. The line under the preview says **Saved**.
- While Stream Rooms is connected to Core, it shows the change **straight away**: no restart, no button to press in Stream Rooms.
- Stream Rooms **remembers** the last looks it got, so it keeps them when Core isn't running.
- Silhouette pictures are kept in [Stored files](Stored-Files). Stream Rooms downloads each one once (and again only when you replace it).
- The **Preview** on the right draws three chatters the way Stream Rooms will: one ordinary message, one Super Chat and one highlighted message.
- Until you change something on this page for the first time, Stream Rooms ignores it, so a fresh Core never resets looks you had already set in an older Stream Rooms.

The page has three tabs: **Bubbles**, **Silhouettes** and **Groups**. In Stream Rooms, the Audience tab's **Audience looks in Stream Core...** button opens this page in your browser.

---

## Bubbles

![Audience looks → Bubbles](images/looks-bubbles.png)

**Bubble colours** is the first choice:

- **Light**: white bubbles with dark text (Stream Rooms' classic look).
- **Dark**: dark bubbles with light text.
- **My own style (below)**: everything on this tab is yours to set.

**Start from** fills in every setting from a ready-made look, which you can then change:

| Look | What it's like |
|---|---|
| **Light** / **Dark** | The two classic looks |
| **Comic** | Thick black outline, bold letters, pure white |
| **Neon** | Near-black see-through bubble, bold text, very round corners, chatter-colour outline |
| **Glass** | Smoky see-through bubble with a thin outline and a middle tail |
| **Paper** | Cream paper with a brown outline and brown names, nearly square corners |
| **Minimal** | Plain white box, no outline, a middle tail |
| **Thought cloud** | A cloud shape for everyone |

Your own looks appear in the same list once you press **Save as…**. **Delete** removes one of your own (it asks first); the ready-made ones can't be deleted.

### Every bubble setting

| Setting | What it does |
|---|---|
| **Shape** | **Each chatter's own** (the default: everyone keeps a shape picked from their name, so bubbles differ), or one shape for everyone: **Rounded box**, **Oval**, **Slanted box**, **Pinched box**, **Cloud** |
| **Corner roundness** | 0 (square corners) to 60, for the box shapes |
| **Tail** | Where the pointer under the bubble sits: **Left**, **Middle**, **Right** or **No tail** |
| **Fill** | The bubble's colour. The second slider makes it see-through. |
| **Chatter colour in fill** | How much of each chatter's colour mixes into the fill, 0 to 60%. 0 = the same fill for everyone. |
| **Text** | The colour of the message |
| **Name** | **Chatter's colour** (made darker or lighter so it reads on the fill) or **One colour (below)** |
| **Name colour** | The colour when Name is One colour |
| **Outline** | **Chatter's colour** or **One colour (below)** |
| **Outline colour** | The colour when Outline is One colour |
| **Outline width** | 0 (no line) to 16 |
| **Paid** | The bubble colour for Super Chats, Kicks and Bits |
| **Highlighted** | The bubble colour for Twitch messages highlighted with channel points |
| **Text size** | 16 to 56. The name, reply lines and emotes grow and shrink with it. |
| **Bold letters** | Thicker letters, easier to read from far away |
| **Text width** | 200 to 640: how wide the text gets before it wraps. Narrower = taller bubbles. |

> **Paid and Highlighted** only show while Stream Rooms' **Colour paid and highlighted messages** is ticked (Audience tab ▸ Advanced, on by default).

---

## Silhouettes

![Audience looks → Silhouettes](images/looks-silhouettes.png)

**Shape** is the figure everyone sits as. Seven are built in:

| Shape | |
|---|---|
| **Classic** | The original head and shoulders |
| **Big head** | A larger round head |
| **Broad shoulders** | Wider shoulders, smaller head |
| **Hoodie** | A hood over the head |
| **Cat ears** | Two ears on top |
| **Hair bun** | A bun on top |
| **Robot** | A boxy robot |

Or pick **My own picture** and choose a **Picture** from your Stored files.

### Using your own picture

1. Press **Upload a picture…** and pick a PNG, JPEG or WebP (GIF doesn't work here, because Stream Rooms can't read it). A picture with a see-through background works best. It's stored in Stored files and picked straight away.
2. Under **Where the chatter's picture sits (your own picture)**, move **Across** and **Down** so the chatter's round profile picture lands on your figure's head, and set **Picture size** (a share of the picture's width). Chatter pictures only show while Stream Rooms' **Chatter pictures** is on (Audience tab).
3. **Back to classic** goes back to the original silhouette in one click.

**Add many pictures…** picks several pictures at once. Each one is stored and saved as a look of your own, named after its file, ready for the Groups tab's **Random mix**. The audience doesn't change until you use them.

### Colour and size

| Setting | What it does |
|---|---|
| **Painted** | **In the chatter's colour**, **One colour for everyone**, or **The picture's own colours** (for your own picture) |
| **Colour** | The colour when Painted is One colour |
| **Brightness** | Darker or brighter silhouettes. Name tags keep their colour. |
| **Size** | How big the silhouettes are. Name tags and bubbles move up with them. |
| **The filler crowd uses it too** | The muted extra people in the Lecture Hall's tiers get the same shape |

**Saved** lists the silhouette looks you saved. Picking one makes it everyone's silhouette. **Save as…** and **Delete** work as on the Bubbles tab.

---

## Groups

![Audience looks → Groups](images/looks-groups.png)

Give mods, VIPs, subscribers or one platform their own look:

1. On the **Bubbles** or **Silhouettes** tab, set up a look and press **Save as…** (or use **Add many pictures…**).
2. On **Groups**, pick that look in the group's **Bubble** or **Silhouette** list. **Main style** means "the same as everyone else".

The groups, in order: **Mods**, **VIPs**, **Subscribers**, **Kick**, **Twitch**, **YouTube**, **Other chat**, **Everyone else**.

- **First match wins.** Someone in more than one group gets the first one in this list that has a look set. A mod who subscribes gets the Mods look.
- **Everyone else** covers whoever is left.
- **Random mix…** in a Silhouette list gives each chatter in that group one of several silhouettes. Tick two or more; the list then shows "Mix of N". Each chatter gets theirs from their name, so they keep the same one every time they chat, on every PC.

> **Example:** cat ears and big heads for mods, robots for YouTube, and a mix of five fan-made pictures for everyone else. Upload the five with **Add many pictures…**, then set Everyone else to **Random mix…** and tick them.

---

## Pictures and Stored files

- Silhouette pictures are ordinary [Stored files](Stored-Files). Their **Used by** line says "Audience looks".
- **Rename** in Stored files follows through to the looks. **Delete** puts any look that used the picture back to the classic silhouette (a random mix just loses that one picture).
- **Replace…** in Stored files swaps the picture; Stream Rooms downloads the new one the next time it gets the looks.

## Good to know

- Looks are saved in `fridge-stream-core\data\audience_looks.json`. Copy it along with the rest of `data\` when you [update](Updating).
- Changing a look never changes your chat overlay in OBS: these settings are only for Stream Rooms. The chat overlay's look is on [Chat overlay look](Chat-Overlay-Look).
- If the Audience looks page shows a red line about the admin token, double-click `data\Open dashboard.url` to sign in again.
