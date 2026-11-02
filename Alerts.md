# Alerts

Alerts pop up on stream when something happens: follows, subs, resubs, gifted subs, raids, hosts, bits, Super Chats, Super Stickers, YouTube gifts, KICKs, YouTube memberships, and Twitch power-ups, celebrations, charity donations and Hype Trains. They come from real events as they happen, from every platform, into one overlay.

![A sub alert](images/ov-alert-sub.jpg)

![A YouTube Super Sticker alert shows the sticker itself](images/ov-alert-sticker.jpg)

## Getting them on stream

1. **Overlays → Sources & overlays → Stream alerts overlay → Copy**.
2. In OBS, add a **Browser** source with that address (`http://127.0.0.1:3850/overlay/alerts.html`), 1920 × 1080.
3. Fire a test from **Live controls** or the Alerts page to see it.

## The Alerts page

**Overlays → Alerts** has three tabs.

### Presets + custom (the test bench)

Click any kind to fire a test alert as **TestViewer**, without waiting for a real follow. The **Live overlay preview** on the right shows it exactly as OBS will. **Custom** fires one with your own name, platform, amount, message and **Gift or sticker name**. **Live controls** has the same test buttons.

![Overlays → Alerts: firing a test Super Sticker](images/alerts.jpg)

### Look (CSS)

- **Skin**: **Classic**, **Card**, or **Custom CSS only** (nothing but your CSS).
- **Custom CSS**: alert CSS you wrote or bought for Streamlabs or StreamElements usually works here with little or no change. Paste it, **Save CSS**, and the overlay picks it up straight away. If a pack still fights the default look, switch the skin to **Custom CSS only**.
- **Stylesheet**: keep more than one custom CSS. Type a name, **Add stylesheet**, paste, **Save CSS**. A source with `css=` and that name uses it; the others keep the main one. **Delete** removes one.
- **Tier amounts** (5, 20, 100 by default): sorts money alerts into `tier-1` to `tier-4`, so one stylesheet can make big Super Chats bigger, like Streamlabs alert variations. Bits and KICKs count 100 to the dollar.

![Alerts → Look (CSS)](images/alerts-css.jpg)

### Pictures and sounds

Every alert kind gets a **picture or video** (GIF, PNG, WebP, JPEG, WebM or MP4) and a **sound** (MP3, OGG, WAV or M4A). Pick from your [Stored files](Stored-Files) in the drop-down, or **Upload new** (which stores the file and uses it in one step). One sound can serve many kinds. **Sound volume** sets how loud they play.

- Sounds play inside OBS and XSplit without any click. (A normal browser tab needs one click on the page first; that's a browser rule.)
- Videos play muted; the kind's sound plays alongside.
- With no picture, a glowing tile shows.

![Alerts → Pictures and sounds](images/alerts-media.jpg)

> **Tip:** newer kinds borrow an older kind's picture and sound until you give them their own. A Super Sticker uses the Super Chat's, KICKs use the Donation's, a YouTube new member uses the Subscribe one. A Super Sticker or YouTube gift with no picture of its own shows the sticker or gift itself.

## Every alert kind

| Alert | Comes from | Until it has its own picture and sound, it uses |
|---|---|---|
| Follow | Twitch | — |
| Subscribe | Twitch, Kick | — |
| Resub | Twitch, Kick | — |
| Gifted sub | Twitch, Kick | — |
| Raid | Twitch | — |
| Host | Kick | — |
| Bits / Cheer | Twitch | — |
| Super Chat | YouTube | — |
| Donation | Tests and plugins | — |
| Super Sticker | YouTube | Super Chat (or the sticker itself) |
| YouTube gift (Jewels) | YouTube | Super Chat (or the gift itself) |
| KICKs | Kick | Donation |
| Bits power-up | Twitch (needs Connect Twitch) | Bits |
| On-screen celebration | Twitch (needs Connect Twitch) | Bits |
| Charity donation | Twitch (needs Connect Twitch) | Donation |
| Hype Train summary | Twitch (needs Connect Twitch) | Raid |
| YouTube new member | YouTube | Subscribe |
| YouTube member milestone | YouTube | Resub |
| YouTube gifted memberships | YouTube | Gifted sub |
| Chat flag | A [custom flag](Chat-History-and-Flags#custom-flags) with **Show an alert** | Follow |

Points for subs, follows and gifts are set under [Chat points](Chat-Points-and-People). A red-flagged chatter never gets an alert.

## Several alert boxes, each with its own look

The alerts overlay's address takes options, so you can add it to OBS more than once: one source for money alerts in a big box, one for follows in a corner, one for Twitch only in purple. **Sources & overlays → Stream alerts overlay → Customise** builds the address with tick boxes.

![The same overlay with layout=side: picture beside the text](images/ov-alert-side.jpg)

| Switch | Example | What it does |
|---|---|---|
| `platforms` | `platforms=kick,twitch` | Only alerts from these platforms |
| `group` | `group=money` | `money` (Super Chats, stickers, gifts, bits, KICKs, donations), `subs` (subs, resubs, gifts, memberships) or `community` (follows, raids, hosts) |
| `kinds` | `kinds=superchat,bits` | Only these kinds. Streamlabs words work too: `follower`, `sub`, `cheer`, `tip`, `sticker` |
| `hide` | `hide=follow,host` | Every kind except these |
| `min` | `min=5` | Skip money alerts below this amount (any currency) |
| `min_bits`, `min_kicks` | `min_bits=500` | The same for bits and KICKs |
| `tests` | `tests=0` | Ignore test alerts on this source |
| `duration` | `duration=8` | Seconds on screen |
| `sound`, `volume` | `sound=0`, `volume=40` | Mute, or this source's volume in % |
| `image`, `message` | `image=0` | Hide the picture, or the viewer's message |
| `layout` | `layout=side` | `above` (default), `side`, or `banner` (text over the picture) |
| `align` | `align=left` | `left`, `center` or `right` |
| `in`, `out` | `in=bounceIn&out=fadeOutUp` | Entrance and exit animations (animate.css names) |
| `letters` | `letters=wiggle` | Every letter of the name moves: `wiggle`, `rubberBand`, `tada`, `pulse` |
| `tiers` | `tiers=5,20,100` | Where bigger-amount looks start |
| `queue` | `queue=5` | Most alerts waiting in line; extras are dropped (default 50) |
| `css` | `css=money` | Use the stylesheet saved as "money" |
| `skin` | `skin=card` | `classic`, `card` or `custom` |
| `preview` | `preview=1` | Shows "waiting for an alert" so you can place the source |

**Example:** a big box for money only, $5 and up, eight seconds, with its own stylesheet:
`http://127.0.0.1:3850/overlay/alerts.html?group=money&min=5&duration=8&css=money`

How long an alert stays by default is `overlay.alert_duration_ms` (six seconds), which you can also set on the overlay's Customise panel.

## Writing CSS for alerts

The overlay uses the same ids and classes as Streamlabs and StreamElements alert boxes.

| Selector | What it is |
|---|---|
| `#wrap` | The whole source (with `data-layout`) |
| `#alert-box` | The alert. Carries a kind class (`follower-alert`, `subscriber-alert`, `cheer-alert`, `superchat-alert`, `sticker-alert`, `kicks-alert`, `member-alert`, `membership-alert`...), `platform-twitch` / `-youtube` / `-kick`, `layout-*`, `tier-1`…`tier-4`, `test-alert` |
| `#alert-image`, `#alert-video` | The picture or video |
| `#alert-text` | Streamlabs' wrapper around the text |
| `#alert-message` | "Name subscribed!" |
| `#alert-user-message` | The viewer's own message |
| `.name`, `.amount`, `.months`, `.viewers`, `.item` | The values inside the message (also as Streamlabs' `span[data-token]`) |
| `[data-kind]`, `[data-platform]`, `[data-amount]`, `[data-currency]`, `[data-tier]` | Attributes on `#alert-box` |
| `.animated.fadeIn` / `.fadeOut` | animate.css classes, as packs expect |

```css
/* bigger names for big tips */
#alert-box.tier-4 .name { font-size: 64px; }
/* a purple look for Twitch only */
#alert-box.platform-twitch { --alert-accent: #9146ff; }
```

**CSS variables** you can change instead of rewriting rules:

```css
:root {
  --alert-accent: #53fc18;
  --alert-font: "Montserrat", sans-serif;
  --alert-name-size: 34px;
  --alert-msg-size: 18px;
  --alert-image-size: 96px;
}
```

To use your own font, upload it to [Stored files](Stored-Files) and press **Copy CSS** there. The full list for developers is in `overlay\ALERTS.md`.

## When alerts don't show

1. Is the alerts overlay in OBS, with the right address? Open it in a browser tab: a small line in the corner says whether Core answers.
2. Fire a test from **Live controls**. If tests show but real ones don't, the platform isn't connected (**Status**), or the event needs **Connect Twitch** (power-ups, celebrations, charity, Hype Trains).
3. Check the source's address for filters (`kinds=`, `min=`, `platforms=`, `tests=0`) that skip that alert.
4. No sound? Sounds play in OBS by themselves; check **Sound volume** and `sound=` / `volume=` on the address.
