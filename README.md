# SPD Labs

An experimental mod menu for Android's **Shattered Pixel Dungeon** that runs **inside the official
app**, in the style of the Canvas mod loader for Sky. (It used to be called SPD God Mode.)

![The Labs window's Levels tab over the game](docs/labs-levels.png)

*The Levels tab, from a desktop test build of the same Labs window (on the phone, the button in the
corner reads **LABS**).*

There are two ways to get it: SPD Labs as an **Xposed module** (with **LSPosed** on rooted phones or
**LSPatch** without root it loads into the official Shattered Pixel Dungeon app itself), or launcher
mode: opening SPD Labs goes straight into the installed game, running inside SPD Labs (with
separate saves). The Labs window is the game's own interface: its window frame, tabs, buttons,
pixel font and sprites.

## The Labs window

Tap the red **LABS** button in the game to open or close the window (drag it to move it). The window has five tabs:

- **Items:** everything in the game's own item catalog (the journal's), as sprites in a grid, in
  the same groups. Pick an upgrade level and an amount, then tap a sprite to put it in your backpack.
  Potions, scrolls, stones and rings show the game's small symbol for what they really are, and
  **Tap to see what it is first** shows an item's real name and description (without identifying
  it for your run) before you add it. Keys go to your key display and open locks on the floor
  you're on.
  The upgrade level also applies to trinkets, up to +3 (the most the game's trinkets go), and
  **Upgrade trinkets (+1)** in Cheats raises the trinkets you carry by one level.
  Artifacts take the upgrade level too, up to +10 (their top level; artifacts with fewer real
  levels get the closest one), and **Upgrade artifacts (+1)** raises the ones you have by one level.
- **Spawn:** everything in the game's own bestiary, in its groups: regional enemies, bosses and
  their summons, universal enemies (mimics, statues, wraiths...), rare and quest enemies, NPCs,
  allies, every trap and every plant; then objects (skeletons, gravestones, remains, chests,
  locked and crystal chests with their keys, statues, barricades, bookshelves, grass, embers). Tap
  one, then tap a tile in the dungeon to place it there. Turn on **Spawn in a grid** and set a width
  and height to place many at once: tap where the grid goes (tap again to move it), and its tiles
  show green where something will spawn and red where they're blocked (walls, your hero,
  creatures, items, traps, plants); then press **Confirm spawn** in the bottom right corner. Tengu, DM-300 (and its pylons) and the
  Dwarf King only work on their own boss floor, so Labs asks you to rebuild the floor as that boss
  layout first. The Greater elemental only works in the vault it guards.
- **Levels:**
  - **Type** and **Shape:** pick a floor type (Normal, Overgrown, Waterlogged, Chasms, Dark, Large,
    Dangerous, Hidden) and a map shape (Loop or Figure eight) for the next rebuild. The game only
    has floor types past floor 1 and away from boss floors.
  - **Rebuild this floor as:** every level layout, by region, including the boss floors (marked
    with a skull) and the final floor. Each rebuild makes a new map. Boss layouts on other floors
    are experimental.
  - **Go to floor:** floors 1 to 26; tap a number to travel there.
- **Cheats:** **No damage** and **Infinite health** toggles; add levels, strength, gold or alchemy
  energy; heal, fill hunger, identify everything you carry.
- **View:** **Enemy hitboxes** (every enemy in sight gets a red box on its tile, allies a green
  one), an **Info overlay** (floor, health, gold, hidden traps, enemy health), reveal the map,
  reveal hidden traps, remove all enemies.

## Install

### No root: the game with the menu built in (easiest)

[apk/Shattered-Pixel-Dungeon-4.0.2-God-Mode.apk](apk/Shattered-Pixel-Dungeon-4.0.2-God-Mode.apk)
is Shattered Pixel Dungeon 4.0.2 built from the official source, unchanged except for the older
SPD God Mode menu (Items, Cheats, Map, Info) on top; it doesn't have the Labs features. It installs as "Shattered Pixel Dungeon", in place of the official app.

1. Uninstall the official Shattered Pixel Dungeon. **This deletes its saves on the phone:** Android
   won't install a differently signed copy over it, and without root its saves can't be copied out.
2. Install `Shattered-Pixel-Dungeon-4.0.2-God-Mode.apk` (allow installs from unknown sources when
   Android asks) and open it: the MOD button is on top of the game.

Its update checks are turned off, since the official updates can't install over it. The source
changes are in [builtin/god-mode-builtin.patch](builtin/god-mode-builtin.patch), made against
Shattered Pixel Dungeon v4.0.2.

### Keeping the official app: SPD Labs module

The module APK is [apk/SPD-Labs-2.8.apk](apk/SPD-Labs-2.8.apk). Installing it on its own
does **not** change the official app: Android doesn't let one app load into another, so it needs
LSPosed or LSPatch to get inside the game. You also need Shattered Pixel Dungeon installed (Play
Store, or https://github.com/00-evan/shattered-pixel-dungeon/releases) and Android 11 or newer for
launcher mode.

#### Rooted phone: LSPosed

1. Install the SPD Labs APK.
2. In **LSPosed**, open Modules, turn on **SPD Labs**, and tick **Shattered Pixel Dungeon** in
   its scope (it is suggested already).
3. Force-stop Shattered Pixel Dungeon (or restart the phone), then open the game as usual.

The official app is not changed, and the menu works on its normal saves.

#### No root: LSPatch

1. Install **LSPatch** and the SPD Labs APK.
2. In LSPatch, patch the Shattered Pixel Dungeon app and include SPD Labs as a module
   (in "integrated" mode the module is built into the patched app).
3. Uninstall the original Shattered Pixel Dungeon, then install the patched one LSPatch made.

Because the patched app is signed differently, the original has to be uninstalled first, and that
deletes the original's saves on the phone.

#### Without either: launcher mode (like Canvas)

Open **SPD Labs**: it goes straight into your installed Shattered Pixel Dungeon, running inside
SPD Labs with the LABS button on top, and every hero unlocked from the start. This is how
Canvas runs Sky. Saves and unlocks made this way are separate from the official app's (whose own
progress is never touched) (Sky keeps its progress online, so Canvas doesn't have that
problem; Shattered Pixel Dungeon keeps its saves on the phone).

To choose a different game or read the setup notes, long-press the SPD Labs icon and pick
**Settings**. That screen also opens by itself if the game can't start, with what went wrong.

## Things to know

- Labs is experimental. Odd combinations (a boss layout on a normal floor, a boss placed on floor 1)
  can behave strangely; going to another floor puts things right.
- The menu only changes the game while your hero is waiting for you to act, like the game's own
  buttons do. If you tap something mid-turn, it happens a moment later.
- If the game ever crashes in launcher mode, SPD Labs shows what went wrong the next time you
  open it. A screenshot of that screen helps fix it.

- The Labs window is written for v4.0.2 of the game. A later version that renames things inside the
  game may stop it from opening.
- It also works with the "Shattered PD Custom" APK.

## How it works

- The Labs window itself (`labs/src/com/spdlabs`) is written against the game's own classes and
  compiled to `src/main/assets/labs.dex`. At run time `LabsLoader` loads it with the game's class
  loader as its parent, so the window is a real game window (`WndTabbed`) shown with
  `GameScene.show`, and placing things uses the game's own tile picker.
- As a module, `xposed/ModEntry` is loaded into the game's own process by LSPosed or LSPatch. It
  hooks the game's `AndroidLauncher.onCreate` and attaches `ModMenu` (the LABS button) to the
  game's activity.
- In launcher mode, `GameLoader` loads the installed game's APK(s) in a class loader of its own,
  `CanvasComponentFactory` creates the game's own activity in place of `GameActivity`, and
  `CanvasApp` gives it the game's assets (through Android 11's `ResourcesLoader`) before attaching
  the same button.

## Building

```sh
./gradlew assembleRelease
```

`src/main/assets/labs.dex` is checked in. To rebuild it after changing `labs/src`, run
`labs/build-labs.sh` with `GAME_CLASSES` set to the compiled core and SPD-classes jars of
Shattered Pixel Dungeon v4.0.2 and `GDX_JAR` to libGDX 1.14.0. With `OFFICIAL_APK` set to the
official APK it also checks that everything Labs uses exists in that build.

Release signing reads the keystore from the `SPD_KEYSTORE` and `SPD_KEYSTORE_PASS` environment
variables (key alias `spdcustom`). Needs JDK 17+ and the Android SDK (platform 36). The Xposed API (`de.robv.android.xposed:api:82`)
is only used for compiling, from https://api.xposed.info/.
