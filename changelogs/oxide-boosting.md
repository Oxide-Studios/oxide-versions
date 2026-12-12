# Changelog

## [1.0.0] - 2026-12-11

### Added
- First release of `oxide-boosting`.
- Runs on QBCore, Qbox and ESX through `o-link` 1.14.0 or newer. ESX needs `ox_inventory`; Qbox uses `ox_inventory` and QBCore uses `qb-inventory`.
- Car theft contracts in five classes, D to S. Each class has its own cars, reward, lock, tracker, police minimum, cooldown and time limit.
- Reputation per character, with five tiers (Rookie, Runner, Booster, Wheelman, Legend) that unlock the classes in order. A delivery gives the class's reputation, a chop or a keep half of it, and a failed contract takes a quarter away.
- The Contracts board on `/boosting`: four offers at a time, a new set every 15 minutes, and pages for the current contract, the crew, the profile and the week. With Oxide Phone or Oxide Tablet, the board is a Contracts app.
- Contract cars park where cars are really left: kerbside bays, driveways and lot bays, 52 spots in nine areas. Cheap classes park in the city, and class A and S cars in Rockford Hills, Richman and the Vinewood Hills.
- Before a car is parked, the accepting player's game checks its spot against the roads and skips a spot in a traffic lane. `/boosting spots` checks every spot from an admin's game.
- A lockpick at the driver's door, a wire game under the dash and a tracker hack from the passenger seat. The server times and judges all three.
- After the hotwire the engine starts and the player gets keys through your vehicle keys resource. If that resource keeps the engine off, the contract card tells the player to use its engine key.
- Three ways to end a contract: deliver the car for the reward, strip it at a chop yard, or keep a class A or S car, registered to the player through your vehicles system on a stamped plate with its VIN scratched off.
- Chop yards: the doors and wheels come off one at a time and go into the yard's dumpster trailer, where each becomes a Car Door or Car Wheel item. The parts pile up in the dumpster for everyone to see. A smaller parts bin ships as an option (`Config.Chop.container`, `shared/bins.lua`).
- Admins move a yard's container in game from `/boosting settings` > World > Delivery > Parts containers.
- Car parts sell to Oxide Blackmarket dealers (1.10.0 or newer), with black market reputation for each part. Without Oxide Blackmarket, they sell at the yard. When the yard can't pay, the player keeps the parts.
- Plates: unscrew a car's rear plate in a screwdriver minigame and fit it, or another, to any car. A swapped plate changes only what the car shows; garage records stay as they are. Taking plates off other players' cars is off by default.
- A plate press that sells blanks and stamps them into plates with new numbers.
- Police play: a police minimum per class, a 10-30 alert the lockpick can raise, a live tracker in class B, A and S cars, drop-offs that refuse the car while police are near, and Recover vehicle for officers on duty. Police can't take contracts.
- With Oxide Police 1.15.1 or newer, a recovered car opens an MDT case. With Oxide Police 1.17.0 or newer and `o-link` 1.15.0 or newer, police also see stolen plates, swapped plates and scratched VINs in the vehicle search and in the plate and VIN checks at the car.
- With Oxide Dispatch 1.7.0 or newer, the tracker alert follows the car, and a break-in that sets off the alarm raises one alert instead of two.
- Crews of up to four: the leader accepts, every member can do every step, and the pay is split between the members near the drop-off.
- With Oxide Bait Car 1.2.0 or newer, officers can switch a bait car to a lure, and boards offer it like any other car. Only the drop-off ends a lure contract.
- Player-car mode, off by default: boards can offer a car another player left parked in the world. The thief is paid at the drop-off and the car goes to its owner's impound.
- Gang influence for Oxide Gangs (1.1.0 or newer) for every finished contract, by class and by how it ended.
- A weekly leaderboard of reputation gained from contracts.
- `/boosting place` and `/boosting remove` for spawn spots, drop-offs, chop yards and plate presses. One chop yard and one plate press ship at La Puerta.
- Admin subcommands to give items, set reputation, put an offer on a player's board, start or end a contract, clear cooldowns, show or reset totals, clear the week's leaderboard and show the tips again.
- In-game settings (`/boosting settings`) for almost every setting, applied live with no restart. The car lists, places, animations, keys and the parts container stay in the config files.
- A contract a restart ends costs no reputation and no cooldown.
- When a delivery can't be paid, the player and every admin online are told who is owed what.
- With Oxide HUD, players can move or hide the contract card, minigame header and controls row in `/hud`, and Boosting uses your server's accent colour.
- First-time tips for each step.
- Its own props: pick gun, screwdriver, hack device, dash tracker, impact wrench, dumpster trailer, parts bin, plate press and plates. A model that won't load warns admins, and `Config.ModelSwaps` replaces a missing contract car or base-game prop.
- Six inventory items with icons (`items/ox_inventory_items.lua`, `items/qb_items.lua`). Boosting also uses the `lockpick` item your server already has.
- Server exports `GetSetting` and `SetSetting`.
- English and French text (`locales/en.json`, `locales/fr.json`). For French, add `setr ox:locale "fr"` to your `server.cfg`.
- The database tables are created automatically when the resource starts. `sql/install.sql` is a reference copy.
