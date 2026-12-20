# Changelog

## [1.4.1] - 2026-12-20

### Changed
- The jerry can at the extractor drum's kerosene step and at the pool stomp pour is now the base-game `prop_jerrycan_01a`. Change it under **Production → Extraction → Extractor drum** and **Production → Stomping → Pool stomp** in `/cocaine settings`.

### Fixed
- Loading kerosene into a drum no longer cancels when the can model can't load. The base-game can takes its place, and one warning names the missing model and the setting that holds it.
- The pool stomp pour no longer waits 10 seconds to start when its can model is missing, and shows the base-game can instead.

### Documentation
- `docs/TROUBLESHOOTING.md`: what to do when a jerry can is missing or a warning names a can model.
- `docs/CONFIGURATION.md` and `docs/INSTALLATION.md`: what updating to 1.4.1 changes, plus corrected descriptions for the menu's Basic and Advanced tabs, the stamina setting's unit, and the two cut settings that have no effect.

### Migration Guide
- Replace the folder, then restart the whole server. There is no SQL to run, no item to add and no config to change.
- On that start, each saved jerry can still set to the Benny's can `lr_smodd_cs_jerrycan01_001` moves to `prop_jerrycan_01a` once, with its position in the hand and over the drum. A can you picked yourself is kept.

## [1.4.0] - 2026-11-24

### Added
- Perks at levels 2, 4, 6, 8, 9 and 10: at least one more leaf from wild bushes, faster soaks in drums you load (15%, then about 23%), cuts that take less purity from your crack (25%, then 40%), and +3 purity on every cook at level 10. Edit them under **Players → Cocaine Perks** in `/cocaine settings`.
- Master ranks past level 10: every 4,000 XP is a rank, up to five (Master Refiner I at 15,000 XP to V at 31,000). Each rank picks one perk from a pool of six in the profile's **Ranks** tab; a respec clears every pick for $25,000. Tune them under **Players → Master Ranks**.
- Cut mastery: a track for every cut and one for cocaine cooks (**Powder**). **Familiar** at 5 cooks (50 XP, and the profile shows the cut's purity and yield), **Skilled** at 15 (100 XP, +1 purity on cooks with that cut), **Master** at 40 (250 XP, +1 more purity, a badge). The first cook on a track pays 50 XP, for up to 3 tracks a day. Tune it under **Players → Cut Mastery**.
- Daily and weekly goals: 3 a day and 2 a week, drawn for each player's level, with targets and XP growing with the level and each master rank. A player can swap one daily goal a day. Edit the pool under **Players → Cocaine Goals**.
- A journal: each step's first time pays XP once, and beating your best purity by 5 pays 25 XP (**Players → Cocaine XP → Cocaine journal**).
- Brick stamps: a level 10 cook with **Master** on a cut or Powder registers one stamp, a name and a symbol, for $50,000. Bricks they press carry it; bags never do. Street sales of those bricks through Oxide Drug Selling 2.3.0 build the stamp's reputation, more for purer bricks, and add oxide-cocaine's `PriceFor` to Oxide Drug Selling's cocaine pricing to let a famous stamp's bricks sell for up to 15% more (see `docs/CONFIGURATION.md`). Tune them under **Players → Brick Stamps**.
- The profile as the **Refiner** app on oxide-phone and oxide-tablet (app id `cocaine_profile`), with a level widget and a goals widget. Turn it off, per device or without widgets, under **Players → Cocaine App**.
- A level-up banner and "+XP" pop-ups. On Oxide HUD they and the stage card can be moved or hidden in `/hud`. Cook XP follows the batch's purity: half for Dirty, one and a half times for Pure.
- Two premium cuts, **Procaine** (level 8) and **Tetracaine** (level 9). Cuts can be added and removed under **Production → Adulterants**.
- The extractor drum: tip in the mash and pour in kerosene, then drain it at the tap one bucket at a time. How cleanly a bucket drains sets its grade, which raises or lowers the purity of cooks that use it. A drum holds up to 3 buckets.
- Weather can speed up wild bush regrowth in rain and slow it in cold or heat. Off by default: **Environment → Weather**. Needs Oxide Weather through o-link. With Oxide Weather 1.1.2 or older, the cover check can fail when nearby players run the game at a high frame rate, and bushes then regrow at the normal speed. A newer Oxide Weather fixes it.
- Gang influence through oxide-gangs for cooks and pressed bricks (**Core → Gang Activity**, off by default), and a skills mirror that adds every cocaine XP grant to a skill of your skill system (**Players → Cocaine XP → Skills mirror**).
- French translation (`locales/fr.json`): add `setr ox:locale "fr"` to your `server.cfg`. Cut names, purity grades, item descriptions and the police alert follow the language, and numbers are grouped the French way. Names you changed in the settings show as you wrote them.
- `items/ox_inventory_items.lua`: every item, ready to paste into ox_inventory.
- Admin commands: `/cocaine setxp`, `resetjournal`, `setmastery`, `resetgoals`, `setrank`, `resetpicks`, `setstamp`, `clearstamp` and `setrep` (see `docs/ADMIN.md`).
- For developers: the `GetPlayerRank` and `PriceFor` exports and the `oxide-cocaine:server:levelUp` and `oxide-cocaine:server:rankUp` events; `GetPlayerProgression` now lists every unlock and returns the journal. See `docs/EXPORTS.md`.

### Changed
- `/cocaine stats` opens the profile (Overview, Mastery, Goals, Ranks) instead of the stats card.
- The brick press pays 80 XP (was 30), the same as bagging the 10 cocaine it takes.
- "Made" counts finished products only: each bag and each brick. Totals already saved stay.
- The level table must start at level 1 with 0 XP and climb, and every level needs a purity penalty. A table saved before keeps working until you edit its levels.
- `/cocaine setlevel` shows the level-up banner when it raises a level.
- The **Start Cook** button keeps the HUD on screen.

### Fixed
- A brick that doesn't fit in your inventory gives the 10 cocaine back at the brick's purity. Before, they came back without a grade.
- Police alerts: a station's cooldown starts only when the alert roll passes, so a failed roll no longer blocks it.
- A usage whitelist rule that lists only gangs now requires the gang; before, it let everyone through.
- Saved settings are never replaced by the file defaults on start, and numbers in the settings menu no longer show long decimals.
- The settings menu: ESC that cancels a world picker no longer closes it, a refused save keeps the old value and says why, a failed reset shows an error, its text is translated, and it closes when the character unloads.
- A function left in a customised config no longer stops the settings from loading.
- Edits to `Config.SceneAnims` in `shared/config.lua` take effect again.
- The Cocaine Manual's level chart listed the wrong unlocks.
- A player's progression is reloaded after they log out or disconnect, on every framework.

### Documentation
- New and rewritten sections in `docs/` for every feature above; `docs/INSTALLATION.md` points to `items/ox_inventory_items.lua`.
- The README, the product page and every guide now match this version: the two file-only switches, all ten cuts and tables, every command, export and event, and the update steps.
- The 1.3.0 notes said every stage used a gang territory's `yield` modifier. Only the cook does, and those notes now say so.

### Migration Guide
- Replace the folder, then restart the whole server. This update adds files, and `restart oxide-cocaine` alone doesn't load them.
- Five tables are created on that start, with no SQL to run: `cocaine_cook`, `cocaine_mastery`, `cocaine_goals`, `cocaine_ranks` and `cocaine_stamps` (also in `sql/install.sql`). `cocaine_container_state` gains a `buckets` column on the same start (also `sql/migrations/extractor_buckets.sql`).
- Register the `procaine` and `tetracaine` items in your inventory (`docs/INSTALLATION.md`; icons in `items/`). Your saved cut list gains both once.
- A saved brick press reward still at 30 moves to 80 once. Values you changed stay.
- Update Oxide Drug Selling to 2.3.0 at the same time for stamped bricks.

## [1.3.0] - 2026-09-02

### Added
- **Gang territory affects production** — the cook inside a gang territory uses that territory's `yield` modifier for its output (the other stages don't), extractors use its `growth` modifier for soak time, and wild coca plants there regrow faster by the same modifier. Needs the oxide-gangs territory system; modifiers are set per territory in `oxide-gangs/shared/config/territories.lua`. Without it (or outside any territory) nothing changes.
- A stage never returns nothing: even on a territory with a below-1.0 yield modifier you always get at least one unit for your inputs.

### Fixed
- Settings you switched **off** in `/cocaine settings` reverted to their file defaults on every restart. Saved off-toggles now stick.

## [1.2.1] - 2026-08-05

### Fixed
- Saving a settings section in `/cocaine settings` could break the cooking or packaging scene camera — an extremely zoomed-in or empty view that stayed broken until the setting row was deleted from the database. Numbers you save now keep their exact values, previously saved settings repair themselves automatically on the next server restart, and a corrupt value can no longer be saved at all.

## [1.2.0] - 2026-07-27

### Added
- **Police alerts** — stomping, cooking, brick pressing and packaging can now tip off police with a configurable chance. Ships disabled; enable it in the new Dispatch section of `/cocaine settings` (or `Config.Dispatch` in `shared/config.lua`). Set one master chance or override per stage, with a per-site cooldown so one lab doesn't spam calls. Works with oxide-dispatch or any dispatch resource o-link supports; with no dispatch resource installed, online officers still get a notification and a map blip. Alerts use the station's real location, and the default message deliberately doesn't name the drug.
- **Placement zone modes** — new `Config.ZoneMode` chooses how placement zones work: `blacklist` (the previous behavior — block placement inside drawn zones, still the default), `whitelist` (allow placement only inside drawn zones), or `off`. The settings menu's Safe Zones section is now **Placement Zones**, with Zone mode, Blocked areas and Allowed areas. Careful: whitelist mode with no allowed areas drawn blocks placement everywhere — the menu warns you when that's the case.
- **Item usage whitelist** — restrict any usable item in the resource (station kits, bagged product, crack, the manual) to specific jobs or gangs, with optional minimum rank and on-duty requirements. Ships empty (nothing restricted); edit it in the new Usage Whitelist section of `/cocaine settings` or `Config.UsageWhitelist` in `shared/config.lua`.
- **Bystanders now see the work** — other players watching a stomp now see the leaf pile change and the alkali/water pours, a running brick press animates for everyone nearby, and players at the stove or packaging table play a working animation instead of standing frozen (`Config.SceneAnims` in `shared/config.lua`; each animation can be turned off).
- **Item browser in the settings menu** — item fields now have a browse button that opens a searchable catalog of your framework's items, with icons, instead of typing item names by hand.

### Changed
- Wild coca zones now store a named vertical band (`minZ`/`maxZ`) instead of a `thickness` value. Old config files and previously saved zones are converted automatically — nothing to edit.
- The zone editor in the settings menu was rebuilt: collapsible per-zone cards with Rename, Redraw, Teleport and Remove, and re-editing a zone opens at its stored heights.

### Fixed
- Emptying a list in the settings menu no longer breaks the editor.

### Documentation
- New Police Alerts sections in `docs/ADMIN.md`, `docs/CONFIGURATION.md` and `docs/FEATURES.md`; Placement Zones and the Usage Whitelist documented throughout; `docs/TROUBLESHOOTING.md` adds "Police alerts never fire" and "Police alerts fire too often".

### Migration Guide
- No SQL to run. Old zone shapes are read automatically and rewritten on your next settings save.
- Police alerts and the usage whitelist ship disabled/empty — nothing changes until you turn them on in `/cocaine settings`.
- Restart the server once after updating (new files and a rebuilt UI), not just a live resource refresh.

## [1.1.1] - 2026-07-24

### Fixed
- Harvesting a wild coca bush no longer fails silently — players now get a clear message when a bush can't be harvested or they moved too far from it (two new strings in `locales/en.json` for translators)
- Bushes on sloped terrain could refuse to harvest even when standing right next to them; distance is now checked horizontally, so hillside bushes work
- Harvesting bushes back-to-back was blocked by an overly long anti-spam window — starting a harvest is now limited to once per 2 seconds instead of 5
- Saving wild coca zone settings twice in quick succession could leave players seeing bushes in their old spots; clients now automatically re-fetch the new positions

## [1.1.0] - 2026-07-14

### Added
- **Live in-game settings editor — `/cocaine settings`** — every setting now lives in the database and is editable in-game by admins. Changes save instantly and apply to all players live, with no restart. Values are checked before saving and bad ones are rejected with a reason. 12 sections cover everything: recipes and amounts, minigame tuning (stomp, cook temperature game, bagging, brick press), cutting agents, extractor timers, wild coca zones and yields, progression, usage effects, station props, safe zones and world labels. Edited stations respawn for everyone live, waiting for any in-progress minigame to finish first; edited wild coca zones regrow the bushes on the spot.
- **Zones drawn in-world** — wild coca spawn zones and no-placement zones use a fly-around polygon tool, with a Teleport button on every zone row. Requires an up-to-date `o-link`; the menu tells you if yours is too old.
- New server exports `GetSetting(key)` and `SetSetting(key, value)` for other resources — see `docs/EXPORTS.md`.
- All 5 database tables are now created automatically on first start — fresh installs no longer run any SQL. `sql/install.sql` stays in the download for reference.

### Changed
- **Config files are now factory defaults.** On the first start after updating, everything in `shared/config.lua` and `shared/config/*.lua` — including your customizations — is imported into the database automatically. From then on the database is the source of truth: editing the config files does nothing on an existing install. The files still seed fresh installs, supply defaults for settings added by future updates, and back the per-setting "Reset to default" button.
- **Commands renamed to `/cocaine <subcommand>`** — `/cokestats` → `/cocaine stats`, `/cokekit` → `/cocaine kit`, `/setcokelvl` → `/cocaine setlevel`, plus the new `/cocaine settings`. The old names no longer exist. Typing `/cocaine` alone lists the subcommands.
- Admin command messages are now localized via `locales/en.json` (they were hardcoded English).
- The settings menu refuses to open while you're mid-stomp, mid-cook or mid-bagging, so a station is never changed out from under you.

### Documentation
- All docs rewritten around the settings editor: `docs/CONFIGURATION.md` explains the database-backed model and reorganizes every setting by menu section, `docs/INSTALLATION.md` drops the SQL step, `docs/ADMIN.md` documents the `/cocaine` command and the editor, `docs/TROUBLESHOOTING.md` covers "I changed a setting in a config file and nothing happened" and "the settings menu won't open", and `docs/EXPORTS.md` documents the new exports.

### Migration Guide
- No SQL to run. On the first start after updating, the `oxide_settings` table is created automatically and your existing config values — customizations included — are imported into it.
- From then on, change settings with `/cocaine settings` in-game; config file edits no longer apply on an existing install.
- Update `o-link` to the latest version to enable in-world zone drawing. Everything else works on an older `o-link`; the menu just shows a notice.
- A full restart of the resource is required once after updating (new files and a rebuilt UI), not just a live refresh.

## [1.0.1] - 2026-07-07

### Fixed
- Players whose game instance changed after loading (character select screens, instanced interiors) could miss all placed equipment — pools, extractors, cook tables, presses — until relog; the server now detects the change and refreshes them automatically
- Joining during server boot no longer produces a half-empty equipment snapshot

### Documentation
- `docs/ADMIN.md` now lists the correct `/cokekit` contents (4x Baking Soda plus 5x each of the other seven cutting agents)

## [1.0.0] - 2026-06-28

### Added
- Full cocaine production pipeline: harvest, stomp, soak, cook, bag, press
- Wild coca bush harvesting across configurable polygon zones with per-bush yield and respawn timers
- Free-walking pool stomp minigame with alkali and water pours and a four-stage leaf prop
- Passive soak extractor with restart-safe timers persisted to the database
- Interactive stove cook with a 6-key cycling temperature minigame and optimal-range purity scoring
- Overheat-explosion and cold-ruin failure states on the cook
- Crack as a second cook ("stepping on it") from powder cocaine
- Cutting agents on the crack cook: every batch takes one or two cuts that stretch it into more product at the cost of purity
- Eight configurable, level-gated cutting agents (baking soda, cornstarch, baby laxative, creatine, caffeine powder, benzocaine, lidocaine, levamisole)
- Live in-world preview of the selected cut floating above the stove while picking
- 5 purity grades (Pure, High, Mid, Low, Dirty) carried through every stage via item metadata
- Spoon-and-baggy bagging minigame with per-grade and mixed-grade (lowest-grade) bagging
- Brick press for compressing bulk cocaine into pressed kilos, gated to level 5
- Usable bagged cocaine and crack with sniff/smoke styles, purity-scaled stimulant effects, stress relief, and comedown
- 10-level progression with XP rewards for all production activities; leveling reduces the cook purity penalty and unlocks the brick press
- In-game illustrated cocaine manual that teaches the full system
- Four placeable stations (Coca Pool, Coca Extractor, Cook Table, Brick Press) with equipment ownership enforcement
- Safe-zone polygon system blocking equipment placement, and vehicle-use restriction
- Server exports: `GetPlayerLevel`, `GetPlayerProgression`, `AddXP`, `AddSold`
- Admin commands `/cokekit` and `/setcokelvl`, and the player command `/cokestats`
- Rate limiting on all server callbacks and events, session locking, and routing-bucket support
- Shared `drugs_progression` and `drug_equipment` tables compatible with other Oxide drug resources
- Custom streamed props for the kiddie pool, its leaf stages, and the seven cutting agents
- Full localization support via `locales/en.json`
- QBCore, QBX, and ESX support through `o-link`
