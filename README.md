# ParamaLegends

A Spigot plugin that turns Minecraft survival into an RPG: four combat classes with 40+ custom spells, a gold-like currency, NPC shops, boss fights and much tougher mobs.

Built with friends in 2021 for our own Minecraft server, on Spigot 1.17.

## What it adds

- **Four classes, each with its own spell book**
  - **Magic:** Ignite, Gust, Blink, Fling Earth, Life Drain, Summon Lightning, Illusory Orb, Dragon's Breath, Nova and more, plus a per-spell mastery system that raises damage the more you cast.
  - **Archery:** custom arrows such as Neurotoxin and Viper Bite, and abilities like Hunter's Eye, Whistling Wind, Royal Artillery and Huayra's Fury.
  - **Swordsman:** Shields Up, Enrage, Onslaught, Phoenix Dive, Terrifying Cruelty, Calamity and others.
  - **Reaper:** stealth and burst skills such as Prowl, Hidden Strike, Dash Strike, Coated Blade, Blade Mail and Memento Mori.
- **Experience and levels per class,** with new spells unlocked as you level up.
- **Mana** that regenerates over time and is spent on spells.
- **Lectrum,** an in-game currency earned from kills, used to buy spells and gear, and sendable between players.
- **NPC altars and shops** placed in the world: a class shop for each class, a general shop, a Destiny altar and boss altars.
- **Boss fights:** a Nature boss with a King Slime phase, a raid fight and a reworked Ender Dragon, each with a boss bar.
- **Harder mobs** with configurable health, damage and rewards, scaled by a world level that admins can raise as the game goes on.
- **Extras:** custom food with its own recipes, and a winery for brewing drinks.
- **In-game changelog** through `/whatsnew`.

## Commands

| Command | What it does | Who |
| --- | --- | --- |
| `/setupgame` | Starts setting up a new game | Admin |
| `/startgame <areasize>` | Starts the game once it is set up | Admin |
| `/lectrum [balance\|pay]` | Checks your Lectrum or pays another player | Everyone |
| `/destiny` | Shows your destiny | Everyone |
| `/mastery <spellname>` | Shows your mastery of a magic spell | Everyone |
| `/whatsnew` | Shows recent changes | Everyone |
| `/spawnaltar <altarname>` | Places an altar or shop NPC | Admin |
| `/removealtar` | Removes a nearby altar or NPC | Admin |
| `/destinyset <player> <destiny> <level>` | Sets a player's destiny | Admin |
| `/lectrumset <player> <lectrum>` | Sets a player's Lectrum | Admin |
| `/worldlevelset <level>` | Sets the world level | Admin |

Admin commands need the `paramalegends.gameadmin` permission, which server operators have by default.

## Requirements

- A Spigot or Paper server for Minecraft 1.17
- Java 16
- [WorldGuard](https://enginehub.org/worldguard) 7 (a required dependency)

## Building

```bash
./gradlew build
```

The plugin jar is written to `build/libs/`. Drop it into your server's `plugins/` folder along with WorldGuard and restart the server. Mob stats live in `config.yml` and `mobattributes.yml`.

## Code layout

```
src/main/java/me/cuna/paramalegends/
  ParamaLegends.java   Plugin entry point
  classgame/           Class listeners (magic, archery, swordsman, reaper)
  spell/               One class per spell
  shopgame/            NPC shops
  altar/               Altars and boss summoning
  boss/                Boss fights
  game/                Setup, mob spawning, damage, experience, world rules
  food/, fun/          Custom food and drinks
  command/             Command handlers
```

## Status

Finished in October 2021 (version 1.2) and no longer maintained. It targets Minecraft 1.17 and is not updated for newer versions.
