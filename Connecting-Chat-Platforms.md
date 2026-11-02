# Connecting chat platforms

Stream Core reads **Kick**, **Twitch** and **YouTube** chat at the same time and treats every chatter the same way, whichever platform they use. All three are off until you turn them on.

Go to **Settings → Core + chat platforms**, fill in your channel, tick **Enabled** and press **Save & apply**. The platform connects straight away; no restart needed. **Status** then says **Connected**, or why not.

![Settings → Core + chat platforms](images/cfg-platforms.jpg)

| Platform | To read chat | Sign in for |
|---|---|---|
| **Kick** | Your channel name | Posting into your Kick chat (**Connect Kick**, optional) |
| **Twitch** | Your channel name | Chatter pictures and paid events chat doesn't carry (**Connect Twitch**, recommended) |
| **YouTube** | This stream's live video link (new every stream) | Nothing |

---

## Kick

Type your channel name: the part after `kick.com/`. Pasting the whole link works too. Core finds the chat room by itself and remembers it.

- Kick sends **subs, gifted subs, hosts and KICKs tips**, which become [alerts](Alerts) and land on the [Paid list](Paid-List).
- **Chatter profile pictures** looks each new chatter's picture up once, so it appears a moment after their first message. Core checks for a changed picture when a chatter's saved one is more than three days old.
- **Viewer poll (seconds)**: how often Core asks Kick for your viewer count.
- Reading Kick chat needs **no sign-in**.

> **Kick can't find the chat room?** Open `https://kick.com/api/v2/channels/YOUR_NAME` in your browser, find `"chatroom": {"id": …}` and put that number in **Settings → Advanced → Chatroom ID**.

### Connect Kick (optional)

*New in 2026.11.1.* **Connect Kick** signs Stream Core in to your Kick account so it can **post into your Kick chat**. Today that's the **Send test message** button; answering commands in Kick chat comes later. You don't need it to read chat.

![The Kick card, with the steps for making your Kick app](images/kick-card.png)

Kick doesn't let one app be shared without a secret, and Stream Core's code is public, so every streamer makes their own small Kick app. It's free, takes about five minutes, and you only do it once. The same steps are on the Kick card under **How to make your Kick app**.

**You need:** your Kick account (the one you stream on), with **Two-Factor Authentication (2FA)** turned on, and Stream Core running with the dashboard open.

1. **Turn on 2FA.** Sign in at [kick.com](https://kick.com), open your account **Settings**, and under security turn on **Two-Factor Authentication** (an authenticator app such as Google Authenticator or Authy works). Skip this if it's already on.
2. **Open the developer page.** Go to [kick.com/settings/developer](https://kick.com/settings/developer) and press **Create App**.
3. **Name it.** App name: anything, for example `My Stream Core`. Description: anything. The icon is optional.
4. **Redirect URL.** Paste exactly `http://localhost:3850/kick/callback`. The Kick card shows it with a **Copy** button. If you changed Core's port, use that number instead. It must be `localhost`, not `127.0.0.1`, and match letter for letter.
5. **Scopes.** If the form lists scopes (permissions), tick the ones for reading user information (`user:read`) and writing to chat (`chat:write`). Core asks for nothing else. Leave webhooks off.
6. **Create it, then copy the keys.** Press **Create App**, open the app again (Edit / Manage), and copy its **Client ID** and **Client Secret**.
7. **Paste them into Core.** On the Kick card, paste them into **Client ID** and **Client Secret**, and press **Save**.
8. **Connect.** Press **Connect Kick**. A Kick tab opens; check it shows your app's name and press **Allow**. The tab then says *Kick connected*; close it. The card now says **Kick account: connected as** your name.
9. **Test it.** Press **Send test message**. The line *Stream Core is connected to Kick chat.* appears in your Kick chat.

**Good to know:**

- **Keep the Client Secret private.** Don't show it on stream, in a screenshot, or share your `config.yaml`. If it leaks, make a new secret in your Kick app, paste it into Core, Save, and press **Connect Kick** again.
- The sign-in is saved in `data\kick_token.json` on your PC and only ever sent to Kick. Core renews it in the background. **Disconnect** cancels it at Kick and deletes the file.
- Changing the Client ID forgets the old sign-in; press **Connect Kick** again.
- Messages are posted as the account that pressed **Allow**, into that account's own channel. Sign in with the channel you stream on.

**When it doesn't work:**

| What you see | What to do |
|---|---|
| Kick's page says the redirect URL / redirect URI is invalid | The Redirect URL in your Kick app doesn't match. Copy it again from the Kick card (step 4). |
| *Kick refused the sign-in: invalid_client* | The Client ID or Client Secret is wrong or has a space in it. Paste both again and Save. |
| *This sign-in link is not the one Core is waiting for* | Core restarted, or you used an old tab. Press **Connect Kick** again. |
| No Kick tab opens | Your browser blocked the pop-up. Use the *open Kick's sign-in page* link the card shows. |
| *Press Save first…* | You pasted the keys but didn't press **Save** yet. |
| Test message: *Kick refused the message … press Reconnect* | The app is missing the chat scope. Tick it in the Kick app if the form has it, then press **Reconnect**. |
| The tab says it can't reach `localhost` | Stream Core isn't running, or runs on another port. Start Core, or fix the port in the Redirect URL. |

---

## Twitch

Type your channel name. Core reads chat without logging in, so for chat alone you're done. **BetterTTV, FrankerFaceZ and 7TV emotes** come along by themselves, animated ones included. Cheers, raids, follows and subs become alerts.

### Connect Twitch

Connect your Twitch account if you want any of these:

- **chatter profile pictures** for Twitch chatters,
- **paid events chat doesn't carry**: bits power-ups (with their exact bits), on-screen celebrations, charity donations and Hype Train summaries.

To connect:

1. Press **Connect Twitch** on the Twitch card.
2. Core shows an eight-letter code and a link to `twitch.tv/activate`. Open the link (you're normally already logged in there), type the code, press **Activate** and allow Stream Core.
3. Within a few seconds the card says **connected as** your name.

> **Use the channel owner's account.** Twitch only gives paid events to the channel's own account. If you connected before October 2026, press **Reconnect** once so Twitch allows the newer paid events. The Twitch card tells you when that's needed.

Good to know:

- The code works for about 15 minutes. If it runs out, press **Connect Twitch** again.
- Stream Core asks Twitch to read your chat, post in it and receive paid events. It never sees your password, and the sign-in happens between your PC and Twitch: nothing goes through anyone else's server.
- The sign-in is kept in `data\twitch_token.json` on your PC and only ever sent to Twitch. Core renews it in the background. **Disconnect** tells Twitch to cancel it and deletes the file. You can also revoke it on Twitch under **Settings → Connections**.
- Twitch cancels a sign-in by itself after a long stretch without use or when you change your password. The card then says so, and one more **Connect Twitch** fixes it.
- **Paid events** has its own tick, if you'd rather not have them.
- Twitch pictures: when a chatter's saved picture is more than a day old, Core checks for a new one in the background (one check covers 100 chatters).
- **Advanced: use your own Twitch app** is only for people who registered their own app at dev.twitch.tv. Paste its Client ID (and, for a "Confidential" app, the Client Secret). Leave both empty to use Stream Core's built-in app.

---

## YouTube

YouTube is different: you need the link of **this stream's** live video, and it changes every stream.

1. Start your stream on YouTube (or schedule it).
2. Copy its link: from the address bar, the **Share** button, or YouTube Studio. `watch?v=…`, `youtu.be/…` and `/live/…` links all work, and so does the bare video id.
3. On **Live controls**, paste it into **YouTube live video** and press **Connect**.

If you start Core before you go live, YouTube shows **retrying** and connects by itself once the stream is live.

- **Mode**: leave it on **innertube**. It needs no API key and has no daily limit. **official** uses the YouTube Data API (needs an API key, and every check spends quota). **auto** tries both.
- YouTube sends **Super Chats, Super Stickers, gifts bought with Jewels, new members, member milestones and gifted memberships**, which become alerts and land on the Paid list.
- YouTube sends each chatter's picture with every message, so nothing to set up for pictures.

### YouTube chat comes in clumps

YouTube sends chat a few seconds' worth at a time. Two settings help:

- **Check for new chat every … seconds** on the YouTube card. Empty means "as often as YouTube suggests", which is right for most people. In innertube mode it can be 1 to 30 seconds. Official mode never checks faster than YouTube asks.
- **Chat smoothing** (its own card, off by default). Tick it per platform (**YouTube**, **Twitch**, **Kick**) and Core lets each clump out one line at a time, at the pace people are really typing, so the chat overlay, Stream Rooms and the credits show a steady flow instead of bursts. **Never hold a line longer than** (5 seconds by default) keeps a busy chat from falling behind: the more chat waits, the faster it goes out. A line a mod deletes while it waits is never shown. Kick and Twitch send each line the moment it's typed and rarely need smoothing.

---

## Chatter profile pictures

The card at the bottom of the same page. Core saves each chatter's picture once (in `data\avatars`) and serves it to the chat overlay, other overlays and Stream Rooms.

- The **Chatter profile pictures** tick on each platform card decides whether Core looks pictures up at all. Twitch also needs **Connect Twitch**.
- **Save pictures in Core** off makes overlays load pictures straight from the platforms instead.
- **Never show a picture for** is a hide list: one name per line, or `kick:name` for one platform only. Stream Rooms has the same list (**Hide pictures of**) and adds its names here each time it connects, so to show someone again, take their name off in **both** places.
- A changed picture shows up by itself: Core keeps showing the old one and checks for a new one in the background (Twitch after a day, Kick after three days). The same link is never downloaded twice.

## What Core adds to every message

Every message that reaches an overlay or Stream Rooms carries:

- the platform, the chatter's name, colour and badges (mod, sub, VIP) and their profile picture,
- whether it's **paid** (Super Chats, KICKs, bits) or **highlighted** with Twitch channel points ("Highlight My Message" draws in Twitch's purple box, "Gigantify an Emote" draws its emote big),
- **emotes** as pictures: Twitch, BetterTTV, FrankerFaceZ and 7TV (animated ones move), Kick emotes and YouTube's custom emoji,
- YouTube **Super Stickers** and **Jewels gifts** as their pictures, with the amount in front of a sticker ("[$2.00]") and "sent Star" in front of a gift,
- **who it replies to**: Kick's and Twitch's reply button, and YouTube replies to a Super Chat, show "↩ Replying to *Name*: what they said",
- the chatter's **title** from chat games (*Regular*, *Die-hard*, *Legend*), once they have one.

When a mod deletes a message, times someone out, bans them or clears chat on any platform, those lines leave the chat overlay too.

## Does Core post into my chat?

Core **reads** all three platforms. It doesn't post its answers to commands ("@quietfox: you have 175 points") into your chat: those show on the [replies overlay](Overlays-in-OBS) and on Stream Rooms' reply screen instead. The only thing that posts today is **Send test message** on the Kick card, after you **Connect Kick**.
