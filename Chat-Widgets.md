# Chat widgets

Some chat designs sold on Etsy or Ko-fi are more than CSS: they come as a zip with their own HTML, CSS, JavaScript and settings, made for StreamElements (or as code boxes for Streamlabs). Stream Core runs those widgets with chat from **all three platforms**, not just Twitch.

![The Sticky Notes widget (a made-up example) running on Core's chat](images/ov-widget.jpg)

## Adding one

1. **Overlays → Chat widgets → Add a widget**: pick the widget's zip and press **Import zip**. (Or open **Or paste the code boxes** and paste the HTML, CSS, JS and fields.)
2. Press **Settings & preview**. The widget's own settings appear as controls (colours, fonts, sizes, switches, pictures from Stored files), with a live preview. Made-up chatters fill it while chat is quiet. The widget's own **test buttons** are there too. Change what you like and press **Save settings**.
3. Press **Copy OBS address** and add it to OBS as a Browser source ([Overlays in OBS](Overlays-in-OBS)).

![Overlays → Chat widgets, with a widget's settings open](images/widgets.jpg)

## What you can import

- a **StreamElements export zip** (`widget.ini`, or `html.txt` / `css.txt` / `js.txt` / `fields.txt` / `data.txt`),
- any zip with the widget's `.html`, `.css`, `.js` and fields `.json`,
- or the four **code boxes** pasted by hand.

Core guesses whether it's a StreamElements or a Streamlabs widget.

## What the widget gets

Chat messages (with badges, emotes and colours), deleted messages and timeouts, follows, subs, resubs, gifted subs, YouTube memberships, tips, Super Chats, Super Stickers, YouTube gifts, charity, bits, power-ups, KICKs, raids and hosts, all in the shapes StreamElements and Streamlabs use, so it behaves as it would there.

- **Kick and YouTube chatters are dressed up as Twitch chatters**, because that's what these widgets expect.
- Back-to-back YouTube and Kick emotes get spaces between them, so widgets that match emotes word by word still draw them.
- **jQuery** is there, as on StreamElements, along with a stand-in for StreamElements' `SE_API`.
- Red-flagged chatters never reach a widget.

## Address switches

Address: `http://127.0.0.1:3850/overlay/widget.html?name=<widget>`

| Switch | What it does |
|---|---|
| `name` | Which widget (required; **Copy OBS address** fills it in) |
| `platforms=kick,twitch` | Only these platforms |
| `alerts=0` | Chat only: no follows, subs, tips, cheers or raids |
| `hide=30` | Streamlabs chat boxes: lines leave after that many seconds (StreamElements widgets have their own setting) |
| `history=1` | Start with the last few messages |
| `preview=1` | Made-up chatters while chat is quiet |

The same switches are on **Sources & overlays → Chat widget → Customise**.

## What doesn't come across

- Streamlabs **alert box** custom code (only Streamlabs chat boxes work).
- StreamElements **counters** (goal bars, follower counts) always read 0.
- Fonts from Stored files can't be used inside a widget. Google Fonts in the widget's own settings work.

## Safety

A widget's code runs **walled off** from the rest of Core, in a sandboxed frame. It can't see your dashboard sign-in or change any settings. Import only widgets you got from someone you trust anyway.

Widgets are kept in `data\widgets\`. The developer notes are in `overlay\WIDGETS.md`.
