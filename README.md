# 🌟 ZMenus 1.3.0
*Developed by Zenologia*

This repository contains the public documentation for ZMenus. The source code is private.

[Buy ZMenus on BuiltByBit](https://builtbybit.com/creators/zenologia.480010/) · [Join the Discord](https://discord.gg/RTr4XXJQqd)

Build and edit clickable menus for warps, kits, rules, and more directly in Paper. On **Paper 26.3** you can also [set up a shop](#physical-currency-shops) that takes custom items as payment and tracks each player's purchases.

**New in 1.3.0** · [Build an Elytra trade](#trade-an-elytra-and-custom-items-for-an-unbreakable-elytra) · [Manage costs](#manage-costs) · [Upgrade an existing shop](#upgrade-an-existing-shop) · [Customize the price display](#shop-display)

## What it does (and doesn't) do

- ✅ Builds menus entirely in-game through a live GUI editor — no manual YAML required.
- ✅ Supports 10 container types (chest, hopper, furnace, brewing stand, and more) with multi-page chest menus.
- ✅ Runs per-item commands as the player, as the player with temporary OP, or as the console.
- ✅ Gates items and whole menus behind permissions, with per-item and global fallback items.
- ✅ Adds per-item cooldowns and one-time-use items, backed by YAML, SQLite, or MySQL.
- ✅ Renders all text with MiniMessage and resolves PlaceholderAPI placeholders per viewer.
- ✅ Registers a shortcut command for every menu (for example `/shop`).
- ✅ Lets players trade one or more items for a reward on Paper 26.3. Set a quantity and [matching mode](#matching-modes) for each required item. No economy plugin or NPC is needed.
- ❌ Does not register its own PlaceholderAPI placeholders — it consumes the placeholders other plugins provide.
- ❌ Not a chat, scoreboard, or hologram plugin.

---

## ⚙️ FEATURES
- 🛠️ Live in-game editor for creating, editing, renaming, and deleting menus
- 📦 10 container types, with 1–6 row chest menus and multi-page navigation
- 🖱️ Left-click to place a held item, right-click to delete, middle-click to clone
- ⚡ Per-item commands with `[player]`, `[playerop]`, and `[console]` execution modes
- 🔒 Per-item and per-menu permissions with automatic default permission nodes
- 🪧 Per-item fallback items, plus a configurable server-wide global fallback item
- ⏱️ Cooldowns (`10s`, `5m`, `1h`, `2d`, `1w`) and one-time-use items
- 🗄️ Cooldown storage in YAML, SQLite, or MySQL with automatic migration between backends
- 🛒 [Multi-item trades](#trade-an-elytra-and-custom-items-for-an-unbreakable-elytra), optional purchase confirmation and per-player limits on Paper 26.3
- 💬 MiniMessage and legacy `&` color codes, plus PlaceholderAPI support, in titles, names, lore, and commands
- 🔁 Hot-reload watcher that picks up menu file changes automatically
- 🧰 Per-menu shortcut commands with tab-completion across the admin command suite
- 🎨 Fully configurable editor GUIs, messages, and command names
- 🧩 `minecraft:item_model` support for custom item model definitions

---

## Requirements
- Paper 1.21.11 (Java 21), 26.1.x, 26.2, or 26.3 (Java 25 for 26.x)
- PlaceholderAPI (required — ZMenus will not enable without it)
- PacketEvents (required — ZMenus will not enable without it)
- Choose storage separately for cooldowns and purchase history
  - YAML (default for new installs)
  - SQLite
  - MySQL or MariaDB

**Shops require Paper 26.3.** The same JAR works on the older Paper versions listed above. Players can still open regular menus and use shortcuts there. ZMenus hides shop controls and paid slots on those versions.

---

## Optional dependencies
- **LuckPerms** — automatically migrates a menu's permission nodes when the menu is renamed
- **Geyser / Floodgate** — for Bedrock clients; `item_model` rendering depends on the operator's Geyser mappings. ZMenus detects Bedrock support through the Geyser plugin **or** Floodgate, so standalone Geyser setups (which run Floodgate on the backend) are recognized without the Geyser plugin installed.

---

## Installation

1. Install **PlaceholderAPI** and **PacketEvents** if they are not already present. ZMenus depends on both and will not start without them.
2. Drop `ZMenus.jar` into your server's `plugins/` folder.
3. Start the server once so the plugin can generate its files:
   - `config.yml`
   - `messages.yml`
   - `editor-guis.yml`
   - `cooldowns.yml`
   - `menus/` (folder for your menu files)
4. (Optional) Edit `config.yml`, `messages.yml`, or `editor-guis.yml` to customize behavior, text, and editor appearance.
5. Run `/zmenus reload` if you changed any settings, then follow the [quick start](#quick-start) to create your first menu.

Important notes:
- Menus are stored as individual files in `plugins/ZMenus/menus/`. Each `.yml` file is one menu.
- With `behavior.auto-reload-menus: true` (default), changes to files in the `menus/` folder are detected and reloaded automatically. In-game edits save back to those files.
- Cooldown data migrates automatically when you change `storage.cooldowns.type` and run `/zmenus reload`. ZMenus imports existing entries from the previous backend into the new one.
- Newly created menus receive a default open permission of `zmenus.<menu-name>`, which defaults to operators only until you grant it (see [Permissions](#permissions)).

---

## Quick start

1. `/zmenus create shop` — choose a container type (and rows for chests) from the selector, then land in the page editor.
2. **Place items** — pick up a stack on your cursor and left-click an empty slot in the page editor. Return the stack to your inventory.
3. **Configure an item** — left-click an item already in the editor to open the item editor, where you can set its name, lore, commands, permission, cooldown, and more.
4. **Set the menu permission** — in the settings menu, use *Edit Menu Permission*. Leave it blank to make the menu public, or set a node your players already have.
5. **Open it** — run `/shop` (the auto-generated shortcut) or `/zmenus open shop`.

---

## Physical currency shops

**Paper 26.3 only.** To edit the menu from the [quick start](#quick-start), run `/zmenus edit shop`, choose **Edit Page 1**, and left-click the offer's icon. For a new menu, `/zmenus create shop` opens the page editor after you choose a container. Place an icon and left-click it to open the item editor.

Choose **Shop Settings** on an `ACTION` item. Operators can do this by default. Other staff need both [menu editing access](#configurable-gating) and `zmenus.shop.edit`. Players only need permission to open the menu and see the item. For the default `shop` menu, grant players `zmenus.shop` or [make the menu public](#menu-access-permissions).

To change `/shop` to `/market`, choose **Edit Shortcut** in menu settings and enter `market` without the slash. Choose an unused name. Changing the shortcut keeps the menu permission and purchase history intact.

### Sell one Elytra per player each week

1. Place an Elytra icon on a page, open its item editor, and select **Shop Settings**. New `ACTION` items have shop mode turned off by default.
2. Hold a custom coin and click **Set currency from main hand**, or left-click the coin stack in your inventory. Capturing a sample leaves the original stack untouched.
3. Choose **Edit price** and enter `25`. Leave **Currency matching** on **Exact item** if your coin has identifying tags. See [matching modes](#matching-modes) for the alternatives.
4. Right-click the actual Elytra in your inventory or use **Set reward from main hand**. Choose **Edit reward quantity** and enter `1`. The menu icon and the delivered item are separate, so shop text stays off the reward.
5. Cycle **Purchase limit period** to **Weekly**, choose **Edit purchase limit** and enter `1`, then turn on **Shop mode**. Leave confirmation on to let the buyer review the purchase.

Each player can now buy one Elytra for 25 coins per week. Buying the Elytra uses only that player's allowance. There is no server-wide stock cap.

To show enchantments in the shop and on the confirmation screen, place the enchanted item as the icon or use **Use Main-Hand Item** in the item editor. Set the actual reward separately in **Shop Settings**. Changing the reward keeps your chosen icon, and editing the icon leaves the buyer's item untouched.

### Trade an Elytra and custom items for an unbreakable Elytra

Players pay **one Elytra, five Forge Coins and three Runes** to receive **one unbreakable Elytra**. Bring a sample of each required item and an Elytra that already has the unbreakable property. You can use your own custom items in place of the coins and runes.

| Required item | Amount | Matching mode in the editor | What qualifies |
|---|---:|---|---|
| Elytra | 1 | Any item of this material | Damaged, renamed and enchanted Elytras all count. |
| Forge Coin | 5 | Exact item | The coin must retain its name, lore and custom tags. |
| Rune | 3 | Material and model | The material and model data must match. A different name or lore is fine. |

1. On a new `ACTION` item, open **Shop Settings → Manage Costs**. Left-click the Elytra, coin and rune stacks in your inventory, once each. Three entries appear in the top panel. Your samples stay in your inventory.
2. Left-click the coin entry in the top panel and enter `5` in chat. Set the rune amount to `3` the same way. Leave the Elytra at `1`.
3. Leave the coin on **Exact item**. Right-click the Elytra entry until it shows **Any item of this material**. If the Rune has an item model or CustomModelData, right-click its entry once to select **Material and model**. Otherwise, leave it on **Exact item**.
4. Click **Back** to return to **Shop Settings**. Right-click the already-unbreakable Elytra in your inventory. Choose **Edit reward quantity**, enter `1`, leave **Purchase confirmation** enabled and turn on **Shop mode**.

The buyer receives a copy of the reward you selected, including its unbreakable property. Damage, names and enchantments from the traded Elytra do not transfer. The same setup works with other items.

> **Any item of this material** also accepts custom and already-unbreakable Elytras. Players should unequip the Elytra they want to trade and put any they want to keep in a chest. To accept only items identical to a fresh Elytra, capture an unused, unmodified Elytra and leave it on **Exact item**.

**Check the trade before opening it to players.** Put the editor samples and reward in a chest, then open `/shop` with one regular Elytra, four coins and three runes. With the default price display, the offer should show five coins required and four available. Attempting to buy should leave the inventory untouched. Add the fifth coin, left-click the offer and confirm. All three costs should be deducted once and the captured reward should appear.

### Manage costs

**Shop Settings** and **Manage Costs** handle inventory clicks differently. In **Shop Settings**, left-clicking a stack sets or replaces the **first cost**. Right-clicking a stack sets the **reward**. Open **Manage Costs** to append another requirement.

| Action in Manage Costs | Result |
|---|---|
| Left-click a stack in your inventory or choose **Add cost** with an item in hand | Append a sample without consuming it. The stack size does not set the price. |
| Left-click a cost | Enter a positive whole number in chat, or type `cancel` to keep the previous amount. |
| Right-click a cost | Cycle matching modes. Samples without model data skip model matching. |
| Shift-right-click a cost | Remove that requirement. Disable the offer before removing its last cost. |
| Previous or next arrow | Browse the list. Pages are added as needed, with 45 entries per page in the default layout. |

You can add as many costs as you need. Players must pay every cost in the list to buy one reward. Each new cost starts at `1` with **Exact item** matching. If you set the price or matching mode in **Shop Settings** before capturing the first item, the first cost uses those settings. Each successful edit saves immediately.

### Matching modes

| Editor label | Saved `match` value | What counts as payment |
|---|---|---|
| **Exact item** (default) | `EXACT` | Same material and item data as the sample, including damage, enchantments, name, lore and custom tags. Stack size is ignored. |
| **Material and model** | `MODEL` | Same material, `minecraft:item_model` and CustomModelData. The sample needs at least one model field. Names, lore and other tags are ignored. |
| **Any item of this material** | `MATERIAL` | Any item of the same base material, regardless of its damage, enchantments, name, model or other data. |

Model matching needs no plugin IDs. If two plugins produce identical material and model fields, both items are accepted. Choose **Exact item** when other data distinguishes the genuine currency.

### Upgrade an existing shop

Existing single-cost offers work in 1.3.0 without conversion. To add a requirement, open the existing offer's **Shop Settings → Manage Costs**. The current currency appears as the first entry. Left-click the extra item in your inventory, set its amount and matching mode, then review the full price in the player menu.

Editing the same offer preserves its ID and purchase history. Removing costs until one remains restores the single-cost file format. Deleting and recreating the offer starts a new purchase history.

On Paper 26.3, startup and `/zmenus reload` add missing controls and messages. If the **Currency matching** button still lists only two modes, save any custom wording you want to keep. Remove only `shop-editor.buttons.TOGGLE_MATCH.lore` from `editor-guis.yml` and run `/zmenus reload` to restore the current wording.

### Checkout and limits

Players left-click to buy one bundle. Confirmation is on by default and can be switched off per offer. Shift-clicks and duplicate submissions are blocked. ZMenus checks the hotbar and main inventory, excluding armor and the offhand. Players must unequip a worn Elytra to trade it.

ZMenus reserves exact matches first, then model matches and finally material matches. Within each mode it follows the order in the editor. One item cannot pay two costs. If the player lacks any required item or the full reward won’t fit after payment, the player keeps all their items. The menu refreshes after a purchase.

Suppose a trade requires one Forge Coin (`EXACT`) and two gold nuggets (`MATERIAL`). The coin is itself a custom gold nugget. A buyer with one coin and one plain nugget is still one nugget short. ZMenus reserves the coin first, even if the nuggets appear first in the editor.

Each offer delivers either a physical bundle or one console command. **Set console reward** replaces the physical reward. For example, enter `give %player% minecraft:diamond 3` as the command. ZMenus refunds the price if dispatch reports failure. A successful dispatch cannot verify whether another plugin delivered its reward. Use a physical reward for inventory space checks. Enabling an offer suspends the slot's ordinary command list. Disabling shop mode makes those commands active again.

| Limit | Purchases allowed per player |
|---|---|
| Unlimited (default) | Any number |
| Lifetime | A fixed total across all time. Set it to `1` for a one-time purchase. |
| Daily | A fixed total until the next daily reset |
| Weekly | A fixed total until the next weekly reset |

One successful purchase counts once toward the player's limit, regardless of the number of costs or the reward quantity. The normal item cooldown can also require a wait between purchases. Purchase history follows each offer through restarts, edits, and menu renames. Deleting and recreating an offer gives it a new ID and a fresh allowance.

Daily allowances reset at midnight in `America/New_York` by default. Weekly allowances reset on Mondays at the same local time. Change `shop.timezone`, `shop.reset-time`, and `shop.week-start` in `config.yml` to match your server's schedule.

---

## Commands

The base command defaults to `/zmenus` and can be renamed in `config.yml` (`commands.base-command`).

| Command | Description | Permission |
|---|---:|---|
| `/zmenus help` | List available subcommands | Anyone |
| `/zmenus create <menu> [type] [rows]` | Create a menu and open the editor | OP or `zmenus.create` * |
| `/zmenus edit <menu>` | Open an existing menu in the editor | OP or `zmenus.create` * |
| `/zmenus delete <menu>` | Delete a menu (chat confirmation) | `zmenus.delete` |
| `/zmenus rename <menu>` | Rename a menu (chat input) | `zmenus.rename` |
| `/zmenus open <menu> [player]` | Open a menu for yourself or another player | Menu permission (self) / OP or `zmenus.open.others` (other) |
| `/zmenus list` | List all loaded menus | Anyone |
| `/zmenus reload` | Reload configs and all menus | `zmenus.reload` |
| `/zmenus clearcooldown <player> [menu] [item]` | Clear stored cooldowns for a player | `zmenus.clearcooldown` |
| `/zmenus clearcooldown * <menu> <item>` | Clear one item's cooldown for every player | `zmenus.clearcooldown` |
| `/<menu-command>` | Per-menu shortcut that opens that menu | Menu permission |

\* Creation and editing access is configurable — see [Permissions](#permissions). Tab-completion is included for subcommands, menu names, container types, online players, and stored cooldown slots.

### About `clearcooldown`

- `/zmenus clearcooldown <player>` — clears every cooldown for that player.
- `/zmenus clearcooldown <player> <menu>` — clears all cooldowns for that player within a menu.
- `/zmenus clearcooldown <player> <menu> <item>` — clears one item slot for that player.
- `/zmenus clearcooldown * <menu> <item>` — clears that one item slot for all players.

The `<item>` argument is the numeric slot of the item in the menu.

---

## Permissions

ZMenus registers its permissions with **operators only** as the default. Grant them with your permissions plugin to delegate access to non-op staff.

| Node | Default | Effect |
|---|---:|---|
| `zmenus.create` | OP | Create and edit menus (applies when `require-op-for-menu-creation: false`) |
| `zmenus.shop.edit` | OP | Configure shop offers, including console rewards, on Paper 26.3. Also requires ordinary menu editing access. |
| `zmenus.delete` | OP | Delete menus |
| `zmenus.rename` | OP | Rename menus |
| `zmenus.reload` | OP | Reload configs and menus |
| `zmenus.clearcooldown` | OP | Clear stored cooldowns |
| `zmenus.open.others` | OP | Open menus for other players (applies when `require-operator: false`) |
| `zmenus.<menu>` | OP | Open the menu with that auto-generated default permission |

### Menu access permissions

When you create a menu named `shop`, **only operators can open the menu until you grant access**. Reserve `zmenus.shop.edit` for trusted staff who can configure console rewards.

- Grant `zmenus.shop` to the groups that should access the menu, or
- Open the menu in the editor and use *Edit Menu Permission*, then send a blank message to **clear** the permission and make the menu public.

### Configurable gating

- `permissions.require-op-for-menu-creation` (default `true`) — when `true`, only operators can create or edit menus. Set it to `false` to instead require `permissions.menu-creation-permission` (default `zmenus.create`). Leave that value blank to allow anyone.
- `commands.require-operator` (default `true`) — when `true`, opening a menu for *another* player requires OP. Set it to `false` to require `zmenus.open.others` instead.

---

## The in-game editor

Everything about a menu is editable in-game. Open the editor with `/zmenus create <menu>` (new) or `/zmenus edit <menu>` (existing). A menu can only be edited by one person at a time.

### Settings menu

The hub for a menu. From here you can:

- **Edit Page** — open the live page editor for the current page
- **Previous / Next Page**, **Add Page**, **Delete Current Page** — manage pages (chest menus only)
- **Edit Title** — change the menu title via chat (MiniMessage supported)
- **Rename Menu** — rename the menu via chat
- **Edit Menu Permission** — set or clear the open permission
- **Edit Shortcut** — change the command players use to open the menu (Paper 26.3)
- **Delete Menu** — delete the menu after confirmation

### Page editor

A live view of the menu where you arrange items:

- **Left-click an empty slot** with a stack on your cursor — copies the item into the slot. Dragging onto the menu is blocked.
- **Left-click an existing item** — opens the item editor
- **Right-click an existing item** — deletes it (after confirmation)
- **Middle-click an existing item** — clones it onto your cursor (if `editing.allow-middle-click-clone` is enabled)

### Item editor

Configure a single item:

- **Use Main-Hand Item** — copy your held item into the slot, including enchantments, stored book enchantments, glint settings, damage, and custom model data
- **Edit Name / Edit Lore** — set the display name and lore via chat (use `|` to separate lore lines)
- **Edit Commands** — choose an execution mode, then enter commands separated by `;`
- **Edit Permission** — restrict who sees the item (send blank to clear)
- **Cycle Item Type** — switch between `ACTION`, navigation, and `FILLER`
- **Edit Cooldown Duration** — set a cooldown like `10s`, `5m`, `1h`, `2d`, `1w`
- **Toggle Hide Attributes** — hide vanilla item attributes
- **Toggle One-Time Use** — make the item usable only once per player
- **Edit Cooldown Message** — set a custom on-cooldown message
- **Clear Cooldown** — remove the cooldown block from the item
- **Edit Item Model Data** — set a `namespace:variant` item model
- **Edit Fallback** — open the fallback item editor (requires an item permission first)
- **Shop Settings** — configure a [paid offer](#physical-currency-shops) on an `ACTION` item (Paper 26.3)

### Fallback item editor

When an item has a permission, you can define a fallback item shown to players who lack it. The fallback always hides attributes and supports its own name, lore, commands, cooldown, and item model.

> **Chat prompts:** name, lore, command, permission, and other text fields are entered via chat. Type `cancel` to abort, and send a blank message to clear fields that support clearing. Prompts time out after `behavior.chat-input-timeout-seconds` (default 30 seconds).

---

## Container types

| Type | Slots | Multi-page | Notes |
|---|---|---|---|
| `CHEST` | 9–54 (1–6 rows) | ✅ | The only type that supports rows and multiple pages |
| `HOPPER` | 5 | ❌ | |
| `DISPENSER` | 9 | ❌ | 3×3 grid |
| `BREWING_STAND` | 5 | ❌ | |
| `FURNACE` | 3 | ❌ | |
| `SMITHING_TABLE` | 4 | ❌ | |
| `GRINDSTONE` | 3 | ❌ | |
| `CARTOGRAPHY_TABLE` | 3 | ❌ | |
| `LOOM` | 4 | ❌ | |
| `STONECUTTER` | 2 | ❌ | |

---

## Item types

| Type | Purpose |
|---|---|
| `ACTION` | Runs its commands when clicked, or handles checkout for an enabled shop offer |
| `PAGE_NEXT` | Navigates to the next page |
| `PAGE_PREVIOUS` | Navigates to the previous page |
| `PAGE_FIRST` | Jumps to the first page |
| `PAGE_LAST` | Jumps to the last page |
| `FILLER` | Decorative; ignores clicks and any commands |

Navigation item types only work in `CHEST` menus. They hide automatically when there is no page to navigate to (for example, *Next Page* on the last page).

---

## Command execution modes

Each item command carries an execution mode. In the editor you pick the mode from a selector and enter only the command body; ZMenus stores the prefix for you.

| Prefix | Runs as | Use for |
|---|---|---|
| *(none)* or `[player]` | The clicking player | Commands the player can already run |
| `[playerop]` | The player, with temporary elevated permission | Commands the player normally cannot run |
| `[console]` | The server console | Admin, economy, and give commands |

Commands run in the order listed. Enter each command the way you would type it in chat, just without the leading slash. If a command fails, the player receives the configurable `commands.failed-execution` message.

---

## Cooldowns and one-time use

Items can be limited in two mutually exclusive ways:

- **Cooldown duration** — the item cannot be used again until the timer expires. Durations use `s`, `m`, `h`, `d`, and `w` suffixes (`30s`, `10m`, `1h`, `2d`, `1w`).
- **One-time use** — the item can be used only once per player, permanently (until cleared by an admin).

Cooldowns apply after command execution or a successful purchase. The remaining time is available as the `%time%` token in the item's name, lore, and cooldown message. Use `/zmenus clearcooldown` to clear a timer (see [Commands](#commands)). Purchase limits use separate records.

---

## Formatting and placeholders

All menu text — titles, item names, and lore — is rendered with **MiniMessage**, so you can use tags like `<red>`, `<gold>`, `<bold>`, and `<gradient:#ff0000:#00ff00>`.

**Legacy `&` color codes also work** in titles, item names, and lore, and can be mixed with MiniMessage in the same string. The `&0`–`&f` colors and `&k`–`&o` / `&r` format codes are translated to their MiniMessage equivalents before rendering (for example `&cSword` is the same as `<red>Sword`). Unlike vanilla, a legacy color code does not reset earlier formatting — a tag stays active until another tag overrides it, exactly like MiniMessage. Hex codes (`&#rrggbb`) are not translated; use MiniMessage `<#rrggbb>` for custom colors. (Chat messages in `messages.yml` remain MiniMessage-only.)

ZMenus resolves these values for each viewer.

- **PlaceholderAPI placeholders** — any `%expansion_value%` placeholder from an installed expansion is resolved in titles, names, lore, and commands.
- **`%time%`** — replaced with the remaining cooldown time (for example `1h 5m 30s`) on cooldown items; empty otherwise.

In addition, chest menu **titles** support `%page%`, which is replaced with the current page number on multi-page menus.

### Shop display

On Paper 26.3, ZMenus appends the lines in `shop.lore` to the offer's description when `shop.auto-lore` is enabled. For a custom layout, turn it off and use the same tokens in the item's name or lore. These tokens are local to ZMenus.

| Token | Display |
|---|---|
| `%shop_price%`, `%shop_currency%` | Required amount and item name for each cost |
| `%shop_costs%` | Combined price, for example `1 elytra + 5 Forge Coin + 3 Rune` |
| `%shop_reward%` | Reward description, including the quantity for physical bundles |
| `%shop_balance%` | Matching quantity available for this cost after reserving items for higher-priority costs |
| `%shop_remaining%`, `%shop_limit%` | Viewer’s remaining purchases and the offer’s limit |
| `%shop_reset%`, `%shop_cooldown%` | Time to the next allowance reset and remaining item cooldown |
| `%shop_status%` | Current purchase status for the viewer |

In lore, consecutive lines using `%shop_price%`, `%shop_currency%` or `%shop_balance%` repeat as a group for each cost. Put `%shop_costs%` on a separate line for a compact summary. In names and messages, `%shop_price% %shop_currency%` also shows the combined price. If repeating the lines would exceed the lore limit, ZMenus displays the costs inline.

To show how many of each item the player has, edit the existing `shop` section in `config.yml`. Keep `auto-lore: true`, replace only the `lore` list as shown below and run `/zmenus reload`.

```yaml
shop:
  auto-lore: true
  lore:
    - "<gold>%shop_reward%"
    - "<gray>%shop_currency%: <white>%shop_balance% / %shop_price%"
    - "%shop_status%"
```

For the [Elytra trade](#trade-an-elytra-and-custom-items-for-an-unbreakable-elytra), the middle line expands to three lines. A buyer who is one coin short sees these counts with the example item names.

```text
elytra: 1 / 1
Forge Coin: 4 / 5
Rune: 3 / 3
```

For a single price line, use `"<gold>%shop_costs%"` in place of the middle line. It displays `1 elytra + 5 Forge Coin + 3 Rune`.

---

## Configuration updates

`config.yml`, `messages.yml`, and `editor-guis.yml` each use `file-version: 2`. ZMenus treats files without this key as version 1. On startup and `/zmenus reload`, it fills in missing keys from the bundled files and updates the version. Existing values, custom keys, blank strings and lists stay in place. Deleting a key restores its default on the next load.

Only Paper 26.3 adds shop settings, purchase storage, shop messages and shop editor controls. Older servers keep any existing shop entries. Moving to 26.3 adds missing shop entries even if the files already say version 2.

ZMenus leaves invalid YAML and files with an invalid or newer version untouched. If an update fails, check the server log, correct the file and run `/zmenus reload` again.

If `config.yml` fails to load, cooldown storage can fall back to YAML and purchases can become unavailable. After reloading, check that the server is using your usual storage settings before reopening the shop.

## Configuration (`config.yml`)

This example includes the `shop` and `storage.purchases` sections generated on Paper 26.3.

```yaml
file-version: 2

global-fallback-item:
  material: BARRIER
  name: "<red>No Access"
  lore:
    - "<gray>You do not have permission"
    - "<gray>to use this item."

editing:
  allow-middle-click-clone: true
  default-container-type: CHEST
  default-rows: 3

commands:
  # The base command name. All commands are invoked via /<base-command>.
  base-command: "zmenus"
  # When true, opening a menu for another player requires OP instead of
  # the zmenus.open.others permission.
  require-operator: true

permissions:
  # 1. require-op-for-menu-creation: true  -> OP only
  # 2. menu-creation-permission non-empty  -> requires that permission
  # 3. menu-creation-permission blank      -> anyone can create
  require-op-for-menu-creation: true
  menu-creation-permission: "zmenus.create"

behavior:
  auto-reload-menus: true
  chat-input-timeout-seconds: 30
  suppress-stonecutter-recipe-grid: true

shop:
  timezone: "America/New_York"
  reset-time: "00:00"
  week-start: MONDAY
  auto-lore: true
  # Example layout. Customize the text and order of these lines.
  lore:
    - "<gold>%shop_reward%"
    - "<gray>Price: <yellow>%shop_price% %shop_currency%"
    - "<gray>Balance: <white>%shop_balance%"
    - "<gray>Purchases left: <white>%shop_remaining% / %shop_limit%"
    - "<gray>Resets in: <white>%shop_reset%"
    - "<gray>Cooldown: <white>%shop_cooldown%"
    - "%shop_status%"

storage:
  purchases:
    type: YAML
    sqlite:
      file: "purchases.db"
    # For MYSQL, fill in storage.purchases.mysql in the generated file.
  cooldowns:
    # Supported values: YAML, SQLITE, MYSQL
    type: YAML
    sqlite:
      # Relative paths are resolved inside the plugin data folder.
      file: "cooldowns.db"
    mysql:
      host: "127.0.0.1"
      port: 3306
      database: "zmenus"
      username: "root"
      password: ""
      use-ssl: false
      allow-public-key-retrieval: true
      # Optional extra JDBC parameters appended to the connection URL.
      connection-parameters: ""
      table-prefix: "zmenus_"
```

### Disable the global fallback item

When a player lacks an item's permission and that item has no fallback of its own, ZMenus shows the global fallback. To hide it, keep the `global-fallback-item` section in `config.yml` and set its `material` to two single quotes with no space between them.

```yaml
global-fallback-item:
  material: ''
```

Run `/zmenus reload` to apply the change. Deleting the `material` key or the entire section restores the default `BARRIER` on startup or reload. A blank value keeps the global fallback disabled. Individual item fallbacks still work.

### Notes
- `editing.default-container-type` and `editing.default-rows` pre-select the highlighted option in the create selectors.
- `behavior.chat-input-timeout-seconds` has a minimum of 5 seconds.
- `behavior.suppress-stonecutter-recipe-grid` hides the recipe grid a stonecutter draws in the centre of its window for STONECUTTER menus, so the items you place are not joined by clickable-looking recipe outputs. It applies only to ZMenus stonecutter menus; real stonecutters are unaffected.
- Changing `storage.cooldowns.type` and running `/zmenus reload` migrates existing cooldown data into the new backend automatically.
- Choose the [purchase history backend](#purchase-history) separately with `storage.purchases.type`.

---

## Configuration (`messages.yml`)

Messages for players, admins and the console are grouped by category. ZMenus writes missing messages to this file on startup and reload, preserving your translations and custom wording.

| Category | Audience | Rendering | Covers |
|---|---|---|---|
| `menu` | players | MiniMessage | reload/delete notices, edit locks, chat-prompt cancel/timeout |
| `cooldowns` | players / admins | MiniMessage | on-cooldown and "already used" messages, `clearcooldown` confirmations |
| `shop` | players | MiniMessage | confirmation, prices, purchase limits, refunds and receipts on Paper 26.3 |
| `shop-editor` | admins | MiniMessage | shortcut and offer prompts, cost amounts, matching modes and limits on Paper 26.3 |
| `general` | players / admins | MiniMessage | `error` wrapper applied to surfaced error text |
| `commands` | command senders | MiniMessage | command feedback, `usage:` lines, the `help:` listing |
| `editor` | admins | MiniMessage | every editor chat `prompt:`, GUI `status:` words, inline `error:` messages |
| `validation` | players / console | plain text | menu-name rejection reasons (shown wrapped in `general.error`, or logged plainly) |
| `log` | console | plain text | every server-log diagnostic (`dependency`, `luckperms`, `menu`, `command`, `runtime`, `cooldown`, `config`, `gui`) |

Player- and admin-facing categories use **MiniMessage**, so color/format tags like `<red>` and `<gold>` work. The `validation` and `log` categories are written to the server log as **plain text** — do not add MiniMessage tags there.

The generated file includes the full set of messages. Here are a few examples from Paper 26.3.

```yaml
file-version: 2

shop:
  purchased: "<green>Purchased %shop_reward% for %shop_price% %shop_currency%."
  limit-reached: "<red>Purchase limit reached."

general:
  error: "<red>%error%"

commands:
  menu-not-found: "<red>That menu does not exist."
  menu-created: "<green>Created menu '%menu%'."
  menu-list: "<green>Loaded menus: <white>%menus%"
  usage:
    create: "<red>Usage: /%command% create <menu> [type] [rows]"
  help:
    create: "<gold>/%command% create <menu> [type] [rows]"

editor:
  prompt:
    item-commands: "<yellow>Enter commands separated by ;. The selected %mode% mode will be applied to each command. Enter command bodies without a leading slash (for example smite, not /smite), and do not type [player], [playerop], or [console]. Send a blank message to clear commands. Type 'cancel' to abort."
  status:
    one-time-enabled: "<green>enabled"
  error:
    hold-item: "<red>Hold an item in your main hand first."

validation:
  name-blank: "Menu name cannot be blank."

log:
  dependency:
    placeholderapi-missing: "PlaceholderAPI is required. ZMenus will not start without it."
  menu:
    load-failed: "Failed to load menu file '%file%': %error%"
```

### Message tokens

Check the default text for the tokens each message accepts. The [shop display table](#shop-display) lists the purchase tokens.

- `%shop_costs%` — the combined price in purchase messages such as `shop.confirm`, `shop.not-enough` and `shop.purchased`. See [shop display](#shop-display) for the full list.
- `%time%` — remaining cooldown time
- `%player%` — target player name
- `%menu%` — menu name
- `%slot%` — item slot number
- `%count%` — number of affected players
- `%editor%` — the player currently editing a menu
- `%name%` — the conflicting menu name on rename
- `%command%` — the active base command label
- `%error%` — underlying reason text (in `general.error` and many `log` lines)
- `%menus%` — comma-separated list of loaded menus
- `%mode%` — the selected command execution mode in the command prompt
- `%old%` / `%new%` — previous and new menu name on rename
- `%file%`, `%type%`, `%material%`, `%fallback%`, `%path%`, `%backend%`, `%uuid%`, `%value%` — context tokens used by `log` and `validation` lines

---

## Configuration (`editor-guis.yml`)

Configure the type selector, row selector, settings menu, page editor titles, item editor, shop editor, fallback editor, and command-mode selector here. You can change button slots, materials, names, and lore, as well as each screen's title and inventory size where applicable.

On startup and reload, ZMenus adds missing keys to `editor-guis.yml` and preserves your customizations.

On Paper 26.3, edit `shop-editor.buttons` to move or rename the controls in **Shop Settings**. For example, the **Edit price** button uses `%shop_price%` for the current price, and **Edit purchase limit** uses `%shop_cap%` for the number of purchases allowed per player.

### Customize Manage Costs

In `editor-guis.yml`, `shop-editor.buttons.MANAGE_COSTS` opens the list. Set `shop-editor.costs.size` to a multiple of nine between 18 and 54. The bottom row and any slots assigned to controls are reserved. The default 54-slot layout holds 45 costs per page.

| Where to use the token | Available values |
|---|---|
| Shop Settings title and buttons | `%shop_cost_count%` counts the requirements. `%shop_price%`, `%shop_currency%` and `%shop_match%` describe the first cost. |
| Manage Costs title and buttons | `%cost_page%` and `%cost_pages%` show the current and total pages. `%shop_cost_count%` counts entries across all pages. |
| `shop-editor.costs.entry.name` and `entry.lore` | `%cost_index%`, `%cost_item%`, `%cost_material%`, `%cost_amount%` and `%cost_match%` describe the individual cost. |

The four controls under `shop-editor.costs.buttons` are `PAGE_PREVIOUS`, `BACK`, `ADD_COST` and `PAGE_NEXT`. The editor hides arrows when there is no page in that direction.

### Other editor placeholders

GUI titles and buttons support these placeholders depending on the screen: `%menu%`, `%menu_title%`, `%page%`, `%page_count%`, `%slot%`, `%container_type%`, `%item_type%`, `%one_time_status%`, `%hide_attributes_status%`, `%editor_mode%`, and (in the create selectors) `%type%` and `%rows%`.

---

## Menu file format (`menus/<name>.yml`)

Menus are normally built in-game, but each one is stored as a plain YAML file you can inspect or edit by hand. Saved files are reloaded automatically. This example shows an ordinary command item. For paid items, use **Shop Settings** to capture the full item data in-game.

```yaml
menu:
  name: kits
  title: "<gold>Server Kits"
  type: CHEST
  rows: 3
  command: kits
  permission: zmenus.kits
pages:
  '1':
    items:
      '11':
        material: DIAMOND_SWORD
        name: "<aqua>Claim a Sword"
        lore:
          - "<gray>Cooldown: <yellow>%time%"
        commands:
          - "[player] kit sword"
        permission: zmenus.kits.sword
        hide-attributes: true
        item_model_data: "minecraft:netherite_sword"
        type: ACTION
        cooldown:
          duration: 1h
          one-time-use: false
          message: "<red>Wait %time% before claiming again."
        fallback:
          material: BARRIER
          name: "<red>Locked"
          lore:
            - "<gray>You lack permission."
      '15':
        material: ARROW
        name: "<yellow>Next Page"
        type: PAGE_NEXT
```

### Field reference

| Field | Scope | Description |
|---|---|---|
| `menu.name` | menu | Unique menu identifier (also the file name) |
| `menu.title` | menu | MiniMessage title; supports `%page%` and placeholders |
| `menu.type` | menu | One of the [container types](#container-types) |
| `menu.rows` | menu | 1–6, chest menus only |
| `menu.command` | menu | The shortcut command label |
| `menu.permission` | menu | Open permission (blank for public, omitted for the default node) |
| `material` | item | The item material (required) |
| `icon-data` | item or fallback | Optional item data saved by the editor. Recapture the icon in-game to replace it. |
| `name` / `lore` | item | Display name and lore (MiniMessage and legacy `&` codes) |
| `commands` | item | Click commands with optional execution-mode prefix |
| `shop` | item | Offer settings and captured item data managed by **Shop Settings** |
| `permission` | item | Hides the item from players who lack it |
| `hide-attributes` | item | Hide vanilla attributes (default `true`) |
| `item_model_data` | item | `namespace:variant` item model |
| `type` | item | One of the [item types](#item-types) |
| `cooldown.duration` | item | A duration like `10s`, `5m`, `1h`, `2d`, `1w` |
| `cooldown.one-time-use` | item | Single use per player (mutually exclusive with duration) |
| `cooldown.message` | item | Custom on-cooldown message |
| `fallback` | item | Item shown when permission is missing (requires `permission`) |

Slot keys under `items` are the numeric inventory slots. Menu names must be filesystem-safe (no whitespace or reserved characters).

The editor saves one copy of the icon. Its name, lore, attribute visibility, and item model remain editable. If you change the material by hand, remove `icon-data` or capture a new icon. Menus without this field continue to use the material and display settings.

The editor generates `shop.id` for purchase tracking. Keep this ID when restoring an offer. Use the editor to create a separate offer with its own purchase history. A physical reward uses `shop.reward` and `shop.quantity`. A console reward uses `shop.command`.

Existing single-cost offers keep `shop.currency`, `shop.price` and `shop.match`. Offers with multiple costs store an ordered `shop.costs` list instead. Each entry contains an encoded `currency` sample, a positive integer `price` and a `match` of `EXACT`, `MODEL` or `MATERIAL`. Use the editor to capture item data. Mixing the two formats or including a malformed cost prevents the menu from loading.

---

## Purchase history

On Paper 26.3, select the history backend with `storage.purchases.type`. The player UUID and offer ID identify each player's purchases independently of menu names and slot numbers.

Each multi-cost transaction records one bundle (`price: 1`) with the full itemized price in the `currency` field. Single-cost records keep their original amount and currency name.

| Backend | Where data lives |
|---|---|
| `YAML` (default) | `plugins/ZMenus/purchases/<player-uuid>.yml` |
| `SQLITE` | `plugins/ZMenus/purchases.db` by default, set with `storage.purchases.sqlite.file` |
| `MYSQL` | `<table-prefix>purchases` in the database configured under `storage.purchases.mysql` |

To switch backends, set `storage.purchases.type` and run `/zmenus reload` or restart. The plugin copies missing records by purchase UUID, leaves the source intact, and keeps existing records in the destination. If two records with one UUID disagree, purchases stop until you resolve the conflict and reload. Keep `purchase-storage-state.yml` with your data. It identifies the previous backend without storing a second copy of your MySQL password.

When leaving MySQL, keep the original connection settings available through the first successful reload. To move between two MySQL servers, switch to YAML or SQLite first, reload successfully, then configure the new MySQL target and switch again.

Limits and checkout are coordinated on a single Paper server. A shared MySQL database does not serialize simultaneous checkouts on different servers. Storage writes finish before a reward is issued, so place the database near the server. A server crash during delivery can require checking the last history entry against the player's inventory.

Back up both the menu files and the purchase history to preserve offer IDs and purchase limits together.

---

## Cooldown storage

Cooldown and one-time-use data is persisted in one of three backends, selected by `storage.cooldowns.type`:

| Backend | Where data lives | Best for |
|---|---|---|
| `YAML` | `plugins/ZMenus/cooldowns.yml` | Single-server setups (default) |
| `SQLITE` | `plugins/ZMenus/cooldowns.db` | Single server with a file database |
| `MYSQL` | A MySQL/MariaDB table (`<prefix>cooldowns`) | Networks sharing data across servers |

All connection and pool-relevant values for MySQL — host, port, database, credentials, SSL, public-key retrieval, extra JDBC parameters, and the table prefix — are exposed in `config.yml`. When you switch backends and run `/zmenus reload`, ZMenus imports existing entries from the previous backend into the new one.

---

## Common scenarios

**Make a menu public to everyone:**  
Open the menu in the editor, choose *Edit Menu Permission*, and send a blank message to clear it.

**Give a kit only to players with permission, and show a "locked" item to everyone else:**  
Set an item permission, then use *Edit Fallback* to design the locked item shown to players without it.

**Trade several items for one reward.** Use [Manage Costs](#manage-costs) to add each requirement. The [Elytra example](#trade-an-elytra-and-custom-items-for-an-unbreakable-elytra) uses all three matching modes in one offer.

**Let players pay with a custom coin on Paper 26.3**  
Use [Shop Settings](#physical-currency-shops) to capture the coin and reward, then set the price. Regular command lists continue after a failed command, so separate charge and reward commands can give a player an unpaid reward.

**Let players claim a reward only once:**  
On the reward item, toggle *One-Time Use*.

**Share cooldowns across a network:**  
Set `storage.cooldowns.type: MYSQL`, fill in the MySQL section, and run `/zmenus reload` on each server.

---

## Troubleshooting

| Shop issue | What to check |
|---|---|
| **Shop Settings** is missing | Confirm the server runs Paper 26.3, the item type is `ACTION`, and the editor has both [required permissions](#permissions). |
| Adding an item replaced the first cost | Open **Manage Costs** before left-clicking the next stack. In **Shop Settings**, the same click edits the first cost. |
| The editor skips **Material and model** | Capture an item with an item model or CustomModelData. A display name alone does not qualify. |
| The player has the items but cannot buy | Check the hotbar and main inventory. Unequip armor, move items out of the offhand and check for different item data or [overlapping requirements](#checkout-and-limits). |
| A purchase says the offer changed | Reopen the menu and check the new price. Changes made while a buyer is reviewing an offer invalidate the old confirmation. |
| The menu stopped loading after manual edits | Check the log and the [shop fields](#field-reference). Use one cost format per offer. A malformed requirement prevents the menu from loading. |
| A player still has a purchase limit after `/zmenus clearcooldown` | This command clears the item timer. ZMenus tracks [purchase limits](#checkout-and-limits) separately. |

- **ZMenus does not enable:** PlaceholderAPI and PacketEvents are required. Install them and restart.
- **Players can't open a menu they should see:** the menu's default permission is `zmenus.<menu-name>`, which only operators have by default. Grant it, or clear the menu permission in the editor.
- **A placeholder shows as raw text:** make sure the providing PlaceholderAPI expansion is installed and the placeholder is correct.
- **Menu edits aren't appearing:** ensure `behavior.auto-reload-menus` is `true`, or run `/zmenus reload` after manual file edits.
- **A console/playerop command does nothing:** confirm the command body is valid and that the chosen execution mode has the permission to run it.
- **`item_model` isn't rendering for Bedrock players:** Bedrock model rendering depends on Geyser mappings configured by the server operator.
- **Startup warns that Geyser/Floodgate was not found:** this only appears when neither the Geyser plugin nor Floodgate is detected. With standalone Geyser, install Floodgate on the backend server and the warning is suppressed — Geyser Standalone runs as a separate process and cannot be detected directly.

---

## Uninstall

1. Remove `ZMenus.jar` from `plugins/`.
2. Delete `plugins/ZMenus/` if you no longer need the menus, configs, cooldowns, or purchase history stored there.
3. Restart the server.

---

## 🧑‍💻 Author

**ZMenus** is developed and maintained by **Zenologia**.

- GitHub: [@Zenologia](https://github.com/Zenologia)

If ZMenus saves you time on your server, a ⭐ on the repository is the best way to say thanks.
