![JMenus banner](JMenusBanner.webp)

<div align="center">

# JMenus

**A fast, modern GUI menu plugin for Paper and Folia**

Build menus in YAML, in game, or in your browser. Add shops, limits, player input, animations,
auto-filled lists and Bedrock forms without writing a line of Java.

![Paper](https://img.shields.io/badge/Paper-1.21.4%2B-2f80ed?style=flat-square)
![Folia](https://img.shields.io/badge/Folia-supported-6ee7a0?style=flat-square)
![Java](https://img.shields.io/badge/Java-21%2B-f89820?style=flat-square)
![Bedrock](https://img.shields.io/badge/Bedrock-Floodgate%20forms-5eead4?style=flat-square)

[Website](https://j2dplugins.xyz/jmenus.html) · [Releases](https://github.com/TheRealJ2D/JMenus/releases) · [Report a bug](https://github.com/TheRealJ2D/JMenus/issues)

</div>

---

## Contents

- [Features](#features)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Commands](#commands)
- [Permissions](#permissions)
- [Menu reference](#menu-reference)
- [Actions](#actions)
- [Requirements](#requirements)
- [Placeholders](#placeholders)
- [Feature guides](#feature-guides)
- [Configuration](#configuration)
- [Migrating from DeluxeMenus](#migrating-from-deluxemenus)
- [Developer API](#developer-api)
- [Building from source](#building-from-source)

---

## Features

| | |
|---|---|
| **Three ways to edit** | YAML files, a drag-and-drop in-game editor, or a browser editor with a live preview |
| **Shops** | Buy with Vault, sell single items or everything of a type, take items as payment |
| **Limits & cooldowns** | Per-player limits (forever, daily, weekly, monthly) and cooldowns, saved in SQLite or MySQL |
| **Confirm screens** | One line adds an "Are you sure?" screen before any button |
| **Auto-filled lists** | Fill slots with online players, warps, menus, fixed values or a placeholder, with automatic pages |
| **Player input** | Ask for text in chat or in an anvil, validated against safe patterns |
| **Variables** | Per-player and global variables for counters, currencies and progress |
| **Animations** | Items that cycle through frames, redrawn efficiently |
| **Open triggers** | Open menus from a hotbar item, a block, an NPC, a tagged entity or on join |
| **Modern items** | MiniMessage, hex colors, `item-model`, tooltip styles, dyed armor, custom heads |
| **Custom item plugins** | ItemsAdder, Nexo, Oraxen and HeadDatabase items as menu icons |
| **Menu types** | Chests (1–6 rows), hoppers, dispensers and droppers |
| **Bedrock forms** | Geyser/Floodgate players get native Bedrock forms automatically |
| **Languages** | Messages and menu text follow each player's game language |
| **Networks** | BungeeCord/Velocity server switching and player counts |
| **Folia** | Runs on Folia's region threads |
| **Developer API** | Events, custom actions and variable access for other plugins |
| **DeluxeMenus import** | Convert existing DeluxeMenus menus with one command |

---

## Installation

1. Download the latest jar from [Releases](https://github.com/TheRealJ2D/JMenus/releases).
2. Put it in your server's `plugins` folder.
3. Restart the server.

**Requirements:** Paper 1.21.4 or newer (or Folia) and Java 21 or newer.

**Optional plugins**

| Plugin | Adds |
|---|---|
| [Vault](https://www.spigotmc.org/resources/vault.34315/) + an economy plugin | `[money]`, `[sell]`, `money:` requirement, `%player_balance%` |
| [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) | Every PAPI placeholder in menus, plus JMenus' own `%jmenus_...%` placeholders |
| [Citizens](https://www.spigotmc.org/resources/citizens.13811/) | Open menus by right-clicking NPCs |
| [Floodgate](https://geysermc.org/download) | Native Bedrock forms |
| ItemsAdder / Nexo / Oraxen / HeadDatabase | Custom items and heads as icons |

---

## Quick start

```
/jm create shop shop
```

This creates `plugins/JMenus/menus/shop.yml` from the built-in shop template. Open it with `/jm open shop`.

A minimal menu looks like this:

```yaml
title: "<gradient:#ffbf3c:#5eead4><bold>My Server</bold></gradient>"
size: 3
command:
  enabled: true
  name: menu
fill-item:
  material: BLACK_STAINED_GLASS_PANE
  name: " "
items:
  spawn:
    slot: 11
    material: COMPASS
    name: "&aSpawn"
    lore:
      - "&7Click to teleport."
    actions:
      - "[teleport] spawn"
      - "[sound] ENTITY_ENDERMAN_TELEPORT:1:1"
  close:
    slot: 15
    material: BARRIER
    name: "&cClose"
    actions:
      - "[close]"
```

Save the file. Menus reload on their own when the file changes, or run `/jm reload`.

---

## Commands

Main command: `/jmenus` (aliases `/jm`, `/menus`). Run `/jm help` in game for a clickable list.

| Command | Description |
|---|---|
| `/jm open <menu> [args]` | Open a menu |
| `/jm openfor <player> <menu> [args]` | Open a menu for another player |
| `/jm list` | List every menu with its command and page count |
| `/jm create <menu> [template]` | Create a menu (templates: `basic`, `server`, `warps`, `shop`) |
| `/jm edit <menu> [page]` | Open the in-game editor |
| `/jm edit <menu> title <text>` | Change a menu's title |
| `/jm edit <menu> rows <1-6>` | Change a menu's size |
| `/jm delete <menu>` | Delete a menu file |
| `/jm setwarp <name>` / `delwarp <name>` / `warps` | Manage warps for `[teleport]` |
| `/jm giveitem <menu> [player]` | Give a menu's hotbar open-item |
| `/jm bindblock <menu>` / `unbindblock <menu>` | Open a menu from the block you're looking at |
| `/jm resetlimits <player> [menu or menu:item]` | Reset limits and cooldowns |
| `/jm import deluxemenus [menu\|all] [overwrite]` | Convert DeluxeMenus menus |
| `/jm webeditor [stop]` | Get a private browser-editor link, or stop the editor |
| `/jm reload` | Reload config, warps and menus |

---

## Permissions

| Permission | Default | Allows |
|---|---|---|
| `jmenus.open` | everyone | `/jm open` |
| `jmenus.open.<menu>` | per menu | Opening a menu, when `use-permissions` is on |
| `jmenus.open.others` | op | `/jm openfor` |
| `jmenus.list` | op | `/jm list` |
| `jmenus.create` / `jmenus.edit` / `jmenus.delete` | op | Creating, editing and deleting menus |
| `jmenus.warp` | op | Warp commands |
| `jmenus.giveitem` | op | `/jm giveitem` |
| `jmenus.bind` | op | `/jm bindblock`, `/jm unbindblock` |
| `jmenus.limits` | op | `/jm resetlimits` |
| `jmenus.import` | op | `/jm import` |
| `jmenus.webeditor` | op | `/jm webeditor` |
| `jmenus.reload` | op | `/jm reload` |
| `jmenus.update` | op | Update notifications on join |
| `jmenus.bypass.cooldown` | op | Ignores the global click cooldown |
| `jmenus.admin` | op | Everything above |

---

## Menu reference

### Menu keys

| Key | Description |
|---|---|
| `title` | Menu title. Supports `&` codes, `&#RRGGBB`, MiniMessage and placeholders |
| `size` | Rows, 1–6 |
| `type` | `chest` (default), `hopper`, `dispenser` or `dropper` |
| `command.enabled` / `command.name` / `command.aliases` | Give the menu its own command |
| `permission` / `permission-default` | Custom open permission, and whether everyone has it |
| `update-interval` | Seconds between refreshes of placeholders and lists (0 = off) |
| `fill-item` | Item placed in every empty slot |
| `open-sound` / `close-sound` | `SOUND:volume:pitch` |
| `open-requirements` / `open-deny-actions` | Conditions to open, and actions when they fail |
| `open-actions` / `close-actions` | Actions when the menu opens or closes |
| `args` / `args-usage` | Named arguments (`/menu <player>`) and the usage message |
| `open-item` | A hotbar item that opens the menu ([guide](#open-triggers)) |
| `open-on-join`, `open-on-blocks`, `open-on-npc`, `open-on-entity-tags` | Other ways to open the menu |
| `bedrock-form` / `bedrock-content` | Bedrock form on or off for this menu, and its body text |

### Item keys

| Key | Description |
|---|---|
| `slot` / `slots` | `10`, `"10,12,14"`, `"10-16"` or a list |
| `page` | Show on one page only (0 = every page) |
| `priority` | Lower wins when items share a slot |
| `material` | Any material, or `itemsadder:id`, `nexo:id`, `oraxen:id`, `hdb:id` |
| `amount` | Stack size; can be a placeholder |
| `name` / `lore` | Display name and lore |
| `glow` | Enchantment glint without an enchantment |
| `enchantments` | `["sharpness:5", "unbreaking:3"]` |
| `flags` | Item flags such as `HIDE_ENCHANTS`, `HIDE_ATTRIBUTES` |
| `skull` | `self`, a player name, `{entry}`, or `texture:<base64>` |
| `model-data` | Custom model data |
| `item-model` | Item model key, for example `minecraft:diamond` |
| `tooltip-style` / `hide-tooltip` | Custom tooltip style, or hide the tooltip |
| `color` | `#RRGGBB` or `R,G,B` for leather armor, potions and firework stars |
| `actions` | A list for any click, or one list per click type |
| `view-requirements` | Hide the item unless these pass |
| `click-requirements` / `deny-actions` | Conditions to click, and actions when they fail |
| `limit`, `limit-reset`, `cooldown`, `limit-id`, `limit-actions`, `cooldown-actions` | [Limits & cooldowns](#limits-and-cooldowns) |
| `confirm` | [Confirm screen](#confirm-screens) |
| `list` | [Auto-filled list](#auto-filled-lists) |
| `animation` | [Animation frames](#animations) |

### Click types

```yaml
actions:
  left:
    - "[message] Left click"
  right:
    - "[message] Right click"
  any:
    - "[message] Every other click"
```

Click types: `left`, `right`, `shift_left`, `shift_right`, `middle`, `drop`, `control_drop`, `number_key`, `any`.

---

## Actions

Actions run in order. If one fails (not enough money, missing item, failed `[permission]`), the rest of the list is skipped.

| Action | Example | Description |
|---|---|---|
| `[message]` | `[message] &aHello %player_name%` | Send a chat message |
| `[broadcast]` | `[broadcast] &e%player_name% joined the event` | Message everyone |
| `[actionbar]` | `[actionbar] &aSaved` | Action bar message |
| `[title]` | `[title] &6Welcome;&7subtitle;10;40;10` | Title; subtitle, fade in, stay and fade out are optional |
| `[command]` | `[command] spawn` | Run a command as the player |
| `[console]` | `[console] give %player_name% diamond 1` | Run a command as the console |
| `[sound]` | `[sound] ENTITY_PLAYER_LEVELUP:1:1` | Play a sound |
| `[menu]` | `[menu] shop` | Open another menu (extra words become its args) |
| `[back]` | `[back]` | Return to the previous menu |
| `[page]` | `[page] next` | `next`, `prev`, `first`, `last` or a number |
| `[refresh]` | `[refresh]` | Redraw the menu |
| `[close]` | `[close]` | Close the menu |
| `[teleport]` | `[teleport] spawn` | A warp, `warp:<name>`, `player:<name>`, `x,y,z` or `world,x,y,z[,yaw,pitch]` |
| `[bungee]` | `[bungee] survival` | Send the player to another server |
| `[give]` | `[give] DIAMOND:3` | Give items |
| `[take-item]` | `[take-item] WHEAT:8` | Take plain items; fails if the player has too few |
| `[money]` | `[money] take:100` | `give`, `take` or `has` (Vault) |
| `[sell]` | `[sell] DIAMOND:1:50` | Sell an amount for a total price |
| `[sell-all]` | `[sell-all] WHEAT:2` | Sell every item of that type at a price each |
| `[permission]` | `[permission] vip.rank:[message] &aThanks for supporting!` | Run the action after `:` only with (or `!` without) a permission |
| `[var]` | `[var] add coins 5` | `set`, `add`, `take` or `reset` a [variable](#variables) |
| `[input]` | `[input] chat:name &eType a name` | Ask the player for [input](#player-input) |
| `[delay]` | `[delay] 20` | Wait this many ticks before the next action |

---

## Requirements

Use requirements in `view-requirements`, `click-requirements` and `open-requirements`. Every line must pass. Start a line with `!` to invert it.

| Requirement | Example |
|---|---|
| Permission | `permission: vip.rank` |
| Money (Vault) | `money: 500` |
| Experience level | `level: 10` |
| World | `world: world_nether` |
| Item in inventory | `item: DIAMOND:3` |
| Comparison | `%player_level% >= 10` |
| Text match | `%player_gamemode% == creative` |
| Contains | `%player_world% !contains nether` |

Comparison operators: `>=`, `<=`, `>`, `<`, `==`, `!=`, `contains`, `!contains`. Numbers compare as numbers, everything else as text.

---

## Placeholders

**Built in (no PlaceholderAPI needed)**

`%player_name%` `%player_uuid%` `%player_health%` `%player_max_health%` `%player_food%` `%player_level%` `%player_ping%` `%player_gamemode%` `%player_world%` `%player_x%` `%player_y%` `%player_z%` `%player_balance%` `%server_name%` `%server_online%` `%server_max_players%` `%server_version%` `%bungee_<server>%` `%bungee_total%`

**Menu placeholders**

| Placeholder | Value |
|---|---|
| `{page}` / `{pages}` | Current page and page count |
| `{menu}` | Menu id |
| `{args}`, `{arg1}`, `{<argname>}` | Menu arguments |
| `{entry}` | The list entry of this slot |
| `{input}`, `{input2}` | Answers from `[input]` |
| `{uses}`, `{limit}`, `{uses_left}`, `{cooldown}`, `{cooldown_seconds}` | Limit and cooldown status of the item |
| `{var_<name>}` / `{var_<name>:default}` | Player variable |
| `{global_<name>}` | Global variable |
| `{lang_<key>}` | Text from the player's language file |

**PlaceholderAPI expansion** (for scoreboards, tab and other plugins)

| Placeholder | Value |
|---|---|
| `%jmenus_var_<name>%` | Player variable |
| `%jmenus_global_<name>%` | Global variable |
| `%jmenus_menu%` / `%jmenus_page%` | Menu the player has open, and its page |
| `%jmenus_menus%` | Number of loaded menus |
| `%jmenus_uses_<menu>:<item>%` | Uses of a limited item |
| `%jmenus_uses_left_<menu>:<item>%` | Uses left |
| `%jmenus_cooldown_<menu>:<item>%` | Cooldown left |

---

## Feature guides

### Limits and cooldowns

```yaml
daily_reward:
  slot: 13
  material: SUNFLOWER
  name: "&eDaily Reward"
  lore:
    - "&7Claimed today: &f{uses}&7/&f{limit}"
    - "&7Next claim: &f{cooldown}"
  limit: 1
  limit-reset: daily        # never, daily, weekly or monthly
  cooldown: 30m             # optional; 10s, 5m, 2h, 1d
  limit-actions:
    - "[actionbar] &cCome back tomorrow!"
  actions:
    - "[money] give:250"
```

A use only counts when every action succeeds. Items with the same `limit-id` share one counter. Data is stored in `plugins/JMenus/data.db`, or in MySQL so the whole network shares it.

### Confirm screens

```yaml
confirm: true
```

or

```yaml
confirm:
  title: "&4Buy this rank?"
  return: false   # close the menu after confirming
```

### Auto-filled lists

```yaml
players:
  slots: 10-16,19-25
  material: PLAYER_HEAD
  skull: "{entry}"
  name: "&e{entry}"
  list:
    source: online-players    # online-players, warps, menus, values, placeholder
    sort: name                # none, name, name-desc
    include-self: false
    empty:
      material: BARRIER
      name: "&7Nobody is online"
  actions:
    - "[command] tpa {entry}"
```

- `values` takes a `values:` list.
- `placeholder` splits a placeholder result by `separator` (default `,`).
- When the entries don't fit, pages are added automatically. Use `{page}`/`{pages}` and `[page] next`.
- `view-requirements` filter the entries one by one.

### Animations

```yaml
header:
  slot: 4
  material: NETHER_STAR
  name: "&eWelcome"
  animation:
    interval: 10      # ticks per frame
    frames:
      - material: NETHER_STAR
      - material: AMETHYST_SHARD
        glow: true
      - material: ECHO_SHARD
        name: "&6Welcome"
```

Each frame only lists what changes. Only animated slots are redrawn.

### Player input

```yaml
actions:
  - "[input] anvil:name &8Player name"
  - "[command] seen {input}"
```

- Types: `chat` or `anvil`.
- Patterns: `text`, `name`, `number`, `integer`, or your own under `input.patterns` in `config.yml`.
- Answers containing `% { } < > & \ "` are always refused, so input can't inject placeholders or formatting.
- Players type `cancel` (chat) or close the anvil to cancel.

### Variables

```yaml
actions:
  - "[var] add coins 1"            # set, add, take, reset
  - "[var] set global:event on"    # global: is shared by every player
view-requirements:
  - "{var_coins} >= 10"
```

`take` fails, and stops the action list, if the result would go below zero.

### Open triggers

```yaml
open-item:
  material: COMPASS
  name: "&6Server Menu &7(Right-click)"
  slot: 8
  give-on-join: true
  locked: true            # can't be dropped, moved or placed
open-on-join: false
open-on-join-delay: 20
open-on-first-join-only: false
open-on-npc: [1, 2]               # Citizens NPC ids
open-on-entity-tags: ["shopkeeper"]
open-on-blocks: []                # use /jm bindblock <menu>
```

### Bedrock forms

Floodgate players see menus as native Bedrock forms. Every item with actions becomes a button. Turn it off for one menu with `bedrock-form: false`, or everywhere with `bedrock.forms: false`.

### Languages

Files in `plugins/JMenus/lang/` (English and Arabic are included) override messages and provide texts for `{lang_<key>}`. The file is picked from each player's game language, for example `ar_sa` → `ar.yml`.

### Web editor

1. Set `web-editor.enabled: true` in `config.yml` and pick a free `port`.
2. Run `/jm reload`, then `/jm webeditor`.
3. Open the link. Edit the YAML, watch the live preview, and save with Ctrl+S.

Links expire after `session-minutes`. `/jm webeditor stop` revokes every link.

> **Security:** anyone with a link can edit menus, including `[console]` actions, until it expires. Only share links with trusted staff.

---

## Configuration

`plugins/JMenus/config.yml` covers:

- **Storage:** `sqlite` or `mysql`
- **Menu defaults:** title, rows, fill item and sounds
- **Commands:** direct menu commands and tab completion
- **Global click cooldown**
- **Auto-reload:** reload menu files when they change
- **BungeeCord:** server names and aliases
- **Input patterns and chat timeout**
- **Language:** per player, with a default
- **Bedrock forms**
- **Web editor**
- **Messages**

Every option is explained in the generated file.

---

## Migrating from DeluxeMenus

1. Keep your `plugins/DeluxeMenus` folder in place.
2. Run `/jm import deluxemenus all`.
3. Check the console for notes on anything that couldn't be converted.

Titles, sizes, commands, items, heads, enchantments, flags, requirements and actions are converted. Existing JMenus menus are skipped unless you add `overwrite`.

---

## Developer API

Add JMenus as a `provided` dependency with [JitPack](https://jitpack.io/#TheRealJ2D/JMenus):

```xml
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.TheRealJ2D</groupId>
    <artifactId>JMenus</artifactId>
    <version>TAG</version>
    <scope>provided</scope>
</dependency>
```

Add `softdepend: [JMenus]` to your `plugin.yml`.

```java
JMenusAPI.openMenu(player, "shop");
JMenusAPI.setVariable(player.getUniqueId(), "coins", "100");

JMenusAPI.registerAction(new Action() {
    public String getType() { return "heal"; }
    public boolean execute(Player player, String args, MenuSession session) {
        player.setHealth(20);
        return true;
    }
});
```

**Events**

| Event | Cancellable | Fired when |
|---|---|---|
| `MenuOpenEvent` | yes | A menu is about to open |
| `MenuClickEvent` | yes | A player clicks a menu item |
| `MenuCloseEvent` | no | A menu closes |

---

## Building from source

```
git clone https://github.com/TheRealJ2D/JMenus.git
cd JMenus
mvn clean package
```

The jar is written to `target/`.

---

<div align="center">

Made by **J2D** · [j2dplugins.xyz](https://j2dplugins.xyz)

</div>
