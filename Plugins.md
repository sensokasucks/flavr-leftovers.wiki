# Plugins

Stream Core runs fine on its own. **Plugins** add more:

- **Games**: Minecraft, Factorio, Granvir and OpenTTD ([Game integrations](Game-Integrations)).
- **Features**: the Gamer Stonks points market ([Gamer Stonks](Gamer-Stonks)).

They come in a separate download, **[flavr-game-plugins](https://github.com/sensokasucks/flavr-game-plugins)**, together with the game-side mods and helpers. Without plugins there are simply no game cards, game commands or game tickers.

## Installing a plugin

1. Download flavr-game-plugins: on its GitHub page, green **Code** button → **Download ZIP** (or its Releases page). Right-click the zip → **Extract All...**
2. Inside its `plugins` folder there's one folder per plugin (`minecraft`, `factorio`, `granvir`, `openttd`, `stonks`). Copy the folder of each plugin you want into Core's `fridge-stream-core\plugins` folder. You end up with, for example, `fridge-stream-core\plugins\stonks\plugin.json`.
3. Restart Core (close the black window and start it again). Each plugin gets a card under **Settings → Plugins**, under **Features** or **Games**.
4. Tick **Enabled (opt-in)** on its card, fill in its settings, press **Save & apply**, then **Restart Core now** in the bar at the top.

![Settings → Plugins](images/plugins.jpg)

A plugin with its own dashboard page (like Gamer Stonks) adds it to the menu under **Games**. Its commands get their own [command group](Chat-Commands#command-groups).

## Removing a plugin

Untick it, delete its folder from `plugins\`, restart Core. Its settings stay in `config.yaml` in case you put it back.

## Good to know

- Turning a plugin on or off **needs a restart** (the **Restart Core now** bar appears). Everything else applies at once.
- A plugin that can't load shows the error on its card, and the rest of Core keeps running.
- Plugins keep their own data in `data\plugins\<name>\`.
- When you [update Core](Updating), copy the folders inside `plugins\` to the new version.

> **Only install plugins you trust.** Plugins run inside Core with full access to your PC; unlike [chat widgets](Chat-Widgets), they aren't walled off.

## Writing your own

Plugins are Python folders with a `plugin.json`. A plugin can be a game or a feature, add its own dashboard pages, keep its own database, add chat commands, react to chat and [custom flags](Chat-History-and-Flags#custom-flags), and offer services to other plugins. The guide for developers is on [Writing plugins](Writing-Plugins).
