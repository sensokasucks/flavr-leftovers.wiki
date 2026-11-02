# The Paid list

Busy chat moves fast, and a Super Chat can scroll away before you read it. **On stream → Paid** lists every paid message and tip from every platform, so none gets missed.

![On stream → Paid](images/paid.jpg)

## What's on it

- **YouTube**: Super Chats, Super Stickers, gifts bought with Jewels, new members, member milestones and gifted memberships.
- **Twitch**: bits cheers, bits power-ups, on-screen celebrations, charity donations, subs, resubs and gifted subs. (Power-ups, celebrations and charity need [Connect Twitch](Connecting-Chat-Platforms#connect-twitch).)
- **Kick**: KICKs tips, subs and gifted subs.

Each row has the time, platform, type, name, amount, message and the sticker or gift picture.

## Using it

1. **Tick** a row once you've read it out or thanked them. The yellow number next to **Paid** in the menu counts the paid messages and tips you haven't ticked.
2. **Filters** (the page remembers them):
   - not ticked / ticked / all,
   - this stream, today, the last 7 days, dates you pick, or everything,
   - **Money and tips**, **Subs and memberships**, or everything,
   - platforms,
   - **Types**: tick the kinds you want,
   - **At least**: an amount in each row's own unit, so `5` means 5.00 of any money, 5 bits or 5 KICKs,
   - with or without a message,
   - a name or words,
   - oldest, newest or biggest first.
3. The line above the table **adds up** what's shown, per currency: *$42.00 · €5.00 · 1,200 bits · 300 KICKs · 3 × Jewels gift*.
4. **Tick all shown** ticks every row the filters match. **Download CSV** saves them as a spreadsheet.
5. **Delete ticked rows older than … days** tidies the list. Nothing is deleted unless you press it, and **unticked rows are never deleted**.

## Good to know

- The list is saved in `data\stream_core.db`, so it survives a restart, and it's kept even when Save chat history is off. Clearing chat history doesn't touch it.
- A red-flagged chatter's paid message is still listed, marked 🚩, but never shown on stream.
- YouTube doesn't say what a Jewels gift is worth, so gifts show their name and picture instead of an amount. Twitch's chat doesn't say how many bits a power-up cost; with Connect Twitch the exact bits come from Twitch's paid events.
- Bits and KICKs count 100 to the dollar wherever amounts are compared (alert tiers, for example).
- Twitch retired Combos in 2026, so there's nothing to show for them.

## Platform by platform

| Platform | What Core sees | Needs |
|---|---|---|
| **YouTube** | Super Chats (amount and currency), Super Stickers (with the sticker picture), Jewels gifts (name and picture, no amount), new members, member milestones, gifted memberships (with the level name) | The live video link |
| **Twitch** | Bits cheers, subs, resubs, gifted subs, follows, raids. Also Highlight My Message and Gigantify an Emote. | Nothing |
| **Twitch, signed in** | Bits power-ups with their exact bits (giant emotes, message effects, your own power-ups), on-screen celebrations, charity donations, Hype Train summaries (level, Golden Kappa trains, top contributors) | **Connect Twitch** as the channel owner, **Paid events** ticked |
| **Kick** | KICKs tips (with the gift's name), subs, gifted subs, hosts | Nothing |

Points for subs, follows, gifts and Jewels gifts are set under [Chat points](Chat-Points-and-People). Bits, Super Stickers, gifts and KICKs count as donors in the [end credits](End-Credits).
