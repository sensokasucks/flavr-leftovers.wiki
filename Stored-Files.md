# Stored files

**Overlays → Stored files** is one library for every picture, video, sound and font you upload. Upload a file once and use it in as many places as you like: alerts, the chat overlay, reaction pictures, chat widgets, Stream Rooms silhouettes and your own CSS.

![Overlays → Stored files](images/files.jpg)

## Using the page

- **Upload**: pick one or more files and press **Upload**. Uploading a file that's already stored reuses it instead of keeping two copies.
- **Show** filters the list by pictures, videos, sounds or fonts. Sounds have a play button.
- **Used by** under each file says where it's used ("Alerts: Follow sound, Alerts: Subscribe sound", "Audience looks").
- **Replace…** swaps the file everywhere it's used, in one go. Swap your follow sound for a new one without touching the Alerts page.
- **Rename** and **Delete** follow through every place that uses it.
- **Copy CSS** gives you a line to paste into custom CSS: `url(/media/name)` for a picture, or a whole `@font-face` rule for a font.

## Where you can pick a stored file

| Place | How |
|---|---|
| [Alerts](Alerts) → Pictures and sounds | The drop-down next to each kind, or **Upload new** |
| [Chat overlay](Chat-Overlay-Look) → Pictures and sounds | The same |
| [Chat reactions](Chat-Reactions#pictures) | `img:<name>` as a reaction's object |
| [Chat widgets](Chat-Widgets) | Widget settings that take a picture |
| [Audience looks](Audience-Looks) | Your own silhouette pictures (PNG, JPEG, WebP) |
| Your own CSS | `url(/media/<name>)`, from **Copy CSS** |

## What happens on Delete

- **Alerts and chat overlay**: that slot goes back to empty (alerts fall back to the kind they borrow from).
- **Reactions**: go back to their default object, or the built-in picture of the same name (like the boot).
- **Audience looks**: any look using the picture goes back to the classic silhouette; a random mix just loses that one.

## Sizes and types

| Type | Formats | Largest file |
|---|---|---|
| Pictures | PNG, JPEG, GIF, WebP | 15 MB |
| Sounds | MP3, OGG, WAV, M4A | 15 MB |
| Videos | WebM, MP4 (played muted) | 50 MB |
| Fonts | WOFF2, WOFF, TTF, OTF | 15 MB |

- Up to 500 files.
- Files live in `data\media\` and are served at `http://127.0.0.1:3850/media/<name>`.
- Files you drop by hand into `overlay\assets\alerts\` or `overlay\assets\chat\` (named after the slot, like `follow.gif` or `badge-mod.png`) are copied into Stored files when Core starts, and keep working.
- Older reaction pictures in `data\reaction_images\` move in at start under the same names.

> **Tip: a custom font in your chat or alerts.** Upload the font file, press **Copy CSS**, paste it into Custom CSS, and use the font's name in your rules. (Fonts from Stored files can't be used inside a [chat widget](Chat-Widgets); Google Fonts in the widget's own settings work.)
