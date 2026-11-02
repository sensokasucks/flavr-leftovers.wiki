# Chat overlay look

The chat overlay shows chat from every platform in one box, at `http://127.0.0.1:3850/overlay/chat.html`. This page is about making it look the way you want.

![The chat overlay: three platforms, emotes, a reply, paid messages, a Super Sticker and a highlighted message](images/ov-chat.jpg)

## What a message carries

- the platform letter (**K**, **T**, **Y**),
- the chatter's colour, badges and profile picture,
- emotes (including BetterTTV, FrankerFaceZ and 7TV, animated ones moving),
- "↩ Replying to…" lines,
- a mark for **paid** messages (Super Chats, KICKs, bits),
- Twitch **Highlight My Message** in Twitch's purple box, and **Gigantify an Emote** with its emote drawn big,
- YouTube **Super Stickers** and **Jewels gifts** as pictures (2.5 × an emote).

When a mod deletes a message, times someone out or clears chat, those lines leave the overlay too. Red-flagged chatters never show.

## Overlays → Chat overlay

![Overlays → Chat overlay → Look (CSS)](images/chatlook.jpg)

There's a live preview on the right; made-up chatters fill it while chat is quiet.

### Skin

| Skin | What it is |
|---|---|
| **Classic** | Stream Core's look: dark fade at the bottom, text shadow, coloured badge chips |
| **Plain** | The neutral base most chat CSS packs expect: no fade, no shadow |
| **Custom CSS only** | Nothing but your CSS |

### Behaviour

| Setting | What it does |
|---|---|
| **Hide messages after** | Seconds until messages fade (0 keeps them) |
| **Messages kept on screen** | The most lines shown |
| **Newest message on top** | Flips the order |
| **Show chatter profile pictures** | On unless you switch it off. Where pictures come from is on [Connecting chat platforms](Connecting-Chat-Platforms#chatter-profile-pictures). |
| **Sound volume** | For the message sounds below |
| **At most one sound every** | Seconds between sounds, for busy chats |

**Save behaviour** applies within a few seconds.

### Custom CSS

Paste CSS you already have and press **Save CSS**. The overlay uses the same layout as the Streamlabs Chat Box, with StreamElements' and jChat's names alongside, so most chat CSS works with little or no change. **Selector cheat sheet** under the box lists every name (also [below](#names-to-use-in-css)).

**Stylesheet → Add stylesheet** keeps several looks. Put `?css=` and the stylesheet's name on each OBS source: your Twitch source can look purple and your YouTube source red.

You can also put rules in OBS's own **Custom CSS** box on the browser source instead.

### Pictures and sounds

![Chat overlay → Pictures and sounds](images/chatlook-media.jpg)

- **Background picture**.
- **Picture badges** that replace the text chips: **Mod badge**, **VIP badge**, **Sub badge** and the rest.
- **New message sound** and **Paid message sound** (Super Chats, KICKs).

Pick them from [Stored files](Stored-Files) or **Upload new**. Pictures: PNG, JPEG, GIF, WebP or WebM. Sounds: MP3, OGG or WAV.

## Using a free chat template

If you found a free chat template for Streamlabs, StreamElements or jChat:

1. Paste its CSS into **Custom CSS** and press **Save CSS**.
2. Add the family to the overlay's address: `?template=streamlabs`, `?template=streamelements` or `?template=jchat`.

The template then decides the whole look: the K / T / Y letters, chatter pictures and word badges stay out of its way (`&badges=1` or `&avatars=1` brings them back). Templates have settings like `{font_size}` written into them; when you save, Core fills in the common ones with its own font size, colours and "hide after" time, and tells you how many it filled.

| Family | Address | Tested with |
|---|---|---|
| Streamlabs Chat Box CSS | `?template=streamlabs` | The default Streamlabs template, nnja 8-bit, nico scroll, maylogger bubbles |
| StreamElements chat CSS | `?template=streamelements` | StreamElements' own custom chat, danirabbit cards, m1s1da bubbles, a JRPG dialog box |
| jChat / Chat Is This CSS | `?template=jchat` | jChat v2, Johnnycyan's ChatIS CSS, an SMS-bubble fork |

Placeholders Core fills in: `{font_size}`, `{text_color}`, `{message_hide_delay}`, `{{fontSize}}`, `{{fontName}}`, `{{emoteSize}}` and other common ones.

> A template that comes with its own **HTML or JavaScript** is a *widget*, not a template. Those go in [Chat widgets](Chat-Widgets).

![The chat overlay with ?platform=youtube: a Super Sticker and a Jewels gift show as pictures](images/ov-chat-youtube.jpg)

## Address switches

| Switch | Example | What it does |
|---|---|---|
| `platform` | `platform=twitch` | Only one platform (`kick`, `twitch`, `youtube`) |
| `platforms` | `platforms=kick,twitch` | A set of platforms |
| `badges` | `badges=0` | Hides the K / T / Y letters |
| `skin` | `skin=plain` | `classic`, `plain` or `custom`, for this source only |
| `hide` | `hide=30` | Seconds until messages fade (0 keeps them) |
| `top` | `top=1` | Newest message on top |
| `avatars` | `avatars=1` | Chatter profile pictures on or off for this source |
| `sound` | `sound=0` | Mutes this source |
| `template` | `template=streamlabs` | `streamlabs`, `streamelements` or `jchat` |
| `css` | `css=twitch` | Uses the stylesheet saved as "twitch" |
| `in` | `in=bounceIn` | Entrance animation, with a StreamElements template |
| `preview` | `preview=1` | Made-up chatters while there's no chat yet |
| `hint` | `hint=0` | Hides the status line in a browser tab |

**Customise** on Sources & overlays builds these for you.

## Names to use in CSS

| Selector | What it is |
|---|---|
| `#log` | The list of messages |
| `#log > div`, `.msg` | One message. Also `.paid` (Super Chats, KICKs, bits), `.system` (Core's own lines), `.highlighted`, `.gigantified`, `.animated` (Twitch channel points) |
| `[data-from="login"]`, `[data-platform="kick"]` | Who sent it, and from where |
| `.meta` | Badges + name (the chatter's colour is set here) |
| `.badges .badge` | Badge chips: `.mod`, `.vip`, `.sub`, `.broadcaster`, `.og`, `.founder` (picture badges also get `*-icon` classes) |
| `.name`, `.colon` | The name and the ":" after it |
| `.message`, `.emote` | The text and the emote pictures |
| `.emote.sticker`, `.emote.gift` | A YouTube Super Sticker / Jewels gift |
| `.plat` | The K / T / Y letter |
| `.reply` | The "Replying to…" line |
| `.avatar` | The chatter's picture |
| `.deleted` | A message a mod just removed (it leaves a moment later) |

StreamElements names also present: `.message-row`, `.user-box`, `.user-name`, `.user-message`, `[data-msgid]`. jChat names: `#chat_container`, `.chat_line`, `.user_info`, `.nick`, `[data-nick]`. The animate.css keyframes that templates name are built in.

### CSS variables

Change these instead of rewriting rules:

```css
:root {
  --chat-font: "Segoe UI", system-ui, sans-serif;
  --chat-size: 16px;
  --chat-text: #f5f7fa;
  --chat-name-weight: 700;
  --chat-emote-size: 28px;
  --chat-gap: 4px;
  --chat-bg: none;            /* the background fade */
  --chat-badge-size: 16px;
  --chat-avatar-size: 26px;
}
```

**Custom fonts:** upload the font to [Stored files](Stored-Files), press **Copy CSS**, paste the `@font-face` rule into Custom CSS, and use the font's name in `--chat-font`.

The full notes for developers are in `overlay\CHAT.md`.

## Where it's saved

- The main custom CSS: `overlay\chat-custom.css`. Extra stylesheets: `overlay\chat-css\`.
- Skin and picture choices: `overlay\chat-settings.json`.

Copy them along when you [update](Updating).
