# zVipeer's Fast and Furious Pack – add-on cars for GTA VI

Four new cars for GTA VI single player: **Toyota Supra**, **Mazda RX-7 VeilSide**, **Mitsubishi Lancer Evo** and **Volkswagen Golf Mk5**. They do not replace any car of the game.

**Download:** get the zip from the [latest release](https://github.com/dsvipeer/zVipeers-Fast-and-Furious-Pack-GTA6/releases/latest).

## Preview
![All four from behind](preview/all-four-rear.jpg)

![All four from the front](preview/all-four-front.jpg)

![Toyota Supra](preview/supra.jpg)

![Mazda RX-7 VeilSide and Volkswagen Golf Mk5](preview/rx7-golf.jpg)

![Mazda RX-7 VeilSide from behind](preview/rx7.jpg)

![Mitsubishi Lancer Evo](preview/evo.jpg)

![Volkswagen Golf Mk5](preview/golf.jpg)

## Features
- Each car comes in its own colour and design, with any spawner
- Full interior with working dials
- Working headlights, tail lights, brake lights and turn signals
- Wipers and windows work
- Hood, trunk and doors open
- Crash damage

The colour and design are fixed, so the game's paint jobs do not change them.

## You need
- GTA VI build 1.0.2.1
- The VODKA or LarpMoreBetter launcher
- [s21carloader](https://github.com/Parricidium/s21carloader/releases) 1.3 or newer
- Any mod menu with a vehicle spawner that supports add-on vehicles, or the optional spawn menu below

Single player / offline only. Made and tested on VODKA; other setups have different mods and may behave differently.

## Install
1. Close the game and install s21carloader if you do not have it yet.
2. Copy the `mods` folder of the download into your launcher's folder, let it merge and replace files when asked.
3. In the launcher's Mods tab, check that `0-zvipeer-cars`, `s21carloader`, `andfurious`, `tokyodrift`, `lancer` and `tokyodr` are on, then start the game. The first start takes a little longer.

`0-zvipeer-cars.dll` finds your game folder and gets the cars that are on ready. All my cars share this one file. To update, copy the `mods` folder over the old one.

You do not have to use all four: turn off the ones you do not want in the Mods tab.

| Car | Name | Vehicle code |
|---|---|---|
| Toyota Supra | `andfurious` | `0x755844D242F63092` |
| Mazda RX-7 VeilSide | `tokyodrift` | `0xDF2D2772DBC1ED30` |
| Mitsubishi Lancer Evo | `lancer` | `0xF18BEFAEA37B67F8` |
| Volkswagen Golf Mk5 | `tokyodr` | `0x4288E1B7D784FF94` |

## With my other cars
This download holds only these four cars, and it works together with my other cars. Copy their `mods` folders in any order.

s21carloader has limited room: when not all cars that are on fit, the ones that fit are loaded and `mods/zvipeer-cars.log` names the rest. My [Gol G4](https://github.com/dsvipeer/VW-Gol-G4-GTA6) and the Golf Mk5 of my [Fast and Furious Pack](https://github.com/dsvipeer/zVipeers-Fast-and-Furious-Pack-GTA6) do not fit together.

## Optional spawn menu (beta)
For when your mod menu does not list the cars. It needs [VISE](https://github.com/letilav0/VISE) 0.7.1 or newer with its Luau plugin.

1. Copy the `scripts` folder from `optional-spawner` into your launcher's folder, next to `vise.ini`.
2. Press the **equals** key (=), or open the **FnF Cars** app on the in-game phone.
3. Choose a car.

Key already used by another mod? Change it in `scripts/lib/fnf_config.luau`. The file lists every key with its name and code.

## Remove
Sell the car first if you own it or parked it in a garage, and save. Otherwise that save can stop on a black screen until the car is put back. Then delete the car's `.dll` and its folder from `mods`.

If you have no other car of mine, delete `mods/0-zvipeer-cars.dll` too.

Do they not show up? `mods/zvipeer-cars.log` says why in plain words. More help, and the instructions in Portuguese, are in [README.txt](README.txt).

## Re-uploading
Please do not re-upload this mod to other websites, in full or in part, and do not sell it or put it behind paid links. Share the link to this page instead. Videos and screenshots are welcome.

The GTA VI conversion, texts, pictures and spawn menu are by zVipeer. The original 3D models belong to their authors.

## Credits
Assetto Corsa
