# Battle Dimensions quest editor

A small editor for quests, NPC dialogue and quest-giving NPCs in Battle Dimensions Cobblemon. It runs on your own computer and opens in your browser. What you make goes into a datapack, so nothing needs to be built: save, run `/reload` in game, and it's there.

## What you need

- Battle Dimensions Cobblemon in your Minecraft instance, so the editor can list the mod's own quests and dialogue.
- Either the program, **bdcobblemon-editor.exe** (Windows, nothing else needed), or this folder with [Node.js](https://nodejs.org) installed (any recent version; works on Mac and Linux too).

## Starting it

Open **bdcobblemon-editor.exe**, or **Edit a datapack.cmd** if you use Node.js. The editor opens in your browser and lists the worlds it finds in your CurseForge, Modrinth, Prism, MultiMC, ATLauncher and Minecraft Launcher instances. Click a datapack to edit it, or type a name and press **New datapack** to make one in that world. A datapack somewhere else can be opened by pasting its folder. Close the black window to stop the editor.

The first time you open the program, Windows may say it "protected your PC" because the program isn't signed. Click **More info**, then **Run anyway**.

Recent datapacks are listed at the top of the picker, and **Change datapack** in the editor goes back to it. You can also drag a datapack folder straight onto **Edit a datapack.cmd** to skip the picker.

The datapack goes in a world's `datapacks` folder:

```
<instance>\saves\<world>\datapacks\my_quests
```

The folder doesn't need to exist yet: the editor makes it, with its `pack.mcmeta`, the first time you save. When the datapack is inside an instance like this, the editor finds the mod in `<instance>\mods` by itself. Otherwise start it from a terminal with the jar's path:

```
node server.js --pack "<datapack folder>" --jar "<path to bdcobblemon jar>"
```

## Using it

- **Dialogue**, **Quests** and **NPCs** tabs list everything. Your own files are marked "(yours)"; the mod's are marked "(mod)" and greyed.
- **New** makes a file in your datapack. Its id is `<your namespace>:<path>`; the namespace comes from the datapack's folder name.
- **Changing one of the mod's files** saves a copy into your datapack that replaces the mod's in game. "Remove my copy" brings the mod's version back.
- Text is written straight into your files, so you don't need a resource pack.
- **Quest map** shows every quest as a chart: arrows for quests that must come first, plus who offers it, what it needs, its goals and where it is handed in. Click one to open it.
- **Node graph** (Dialogue tab, next to Save) shows the open dialogue as a chart: start rules and events on the left, each node with its first line and actions, arrows for choices and "then". Click a node to jump to it.
- Both charts open in windows you can move by the title bar, resize from the corner, zoom (buttons or Ctrl + mouse wheel) and pan by dragging. They stay open while you edit and follow your changes. Esc closes the top one.
- In the Dialogue tab, a list on the left jumps to the start rules, any event or any node. Node cards fold to one line (a dialogue with more than 4 nodes opens folded), and → beside a node picker jumps to that node. On a wide screen a node's lines and its choices sit side by side.
- **Reference** opens a panel beside what you edit: every field, goal type, condition and action, with examples and a search. It stays open while you work, and the "(what can go here?)" links jump to the part you need.
- **Rewards** lists the reward tables (loot tables in a `rewards` folder) and edits them as rows: each pick gives one item with a count (a number, or a range like 2-3); a pick with several items gives one at random by weight, "nothing" can be one of them, and a pick can happen only some of the time. Item ids are suggested from the loot tables and from Cobblemon's jar in your `mods` folder. A table using other loot table features opens as JSON. On a quest, the Reward box shows what its table gives, with **Edit** to open it and **New…** to make one for the quest.
- **Conditions** ("when", "requires") are built as rows: pick a condition, then its value, and the editor says what it means. Appearances are cards with a box for each field. "(edit as JSON)" switches either one to the raw text.
- An NPC's skin can be any of the mod's skins (pick one from the list, with a preview beside it), or your own: **Import skin…** takes a 64x64 PNG player skin. Minecraft can't load textures from a datapack, so imported skins go in a resource pack called " skins", made in the instance's `resourcepacks` folder (or next to the datapack if it isn't in an instance). Turn it on under Options, Resource Packs. On a server, every player needs it too.

After saving, run `/reload` in game. Place an NPC with `/bdcobblemon npc spawn <id>`, or give it `appears` rules so it shows up by itself. `/bdcobblemon quests` lists every quest the game loaded; a quest with a mistake is left out and the reason is written to `logs/latest.log`.

# Adding your own battle themes

The mod has slots for battle music but comes with no tracks. You add your own through a resource pack.

## 1. Get the template

Download `bdcobblemon-battle-music-template.zip` from the mod's Files page. Unzip it into your instance's `resourcepacks` folder.

## 2. Convert your tracks to .ogg

Minecraft only plays `.ogg` files. In Audacity, use File > Export > Export as OGG. With ffmpeg:

```
ffmpeg -i "Champion Theme.mp3" -c:a libvorbis -q:a 5 champion.ogg
```

Use lowercase file names with no spaces.

## 3. Put them in the right place

Mod themes go in `assets/bdcobblemon/sounds/music/`:

| File | Plays during |
| --- | --- |
| `trainer.ogg` | Wandering trainers |
| `gym_leader.ogg` | Gym leaders |
| `gym_leader_rematch.ogg` | Gym leader rematches |
| `elite_four.ogg` | Elite Four |
| `champion.ogg` | The Champion |
| `rocket.ogg` | Team Rocket |

Cobblemon's own themes go in `assets/cobblemon/sounds/music/`: `wild_battle.ogg`, `trainer_battle.ogg` and `player_battle.ogg`.

The pack's `README.md` lists every slot, including legendary battles, the League hall, the Hall of Fame and the badge jingle.

## 4. Remove the slots you didn't fill

Open `assets/bdcobblemon/sounds.json` and delete the entry for each track you don't have (for example the whole `"battle.pvn.rocket": { ... }` block). Those battles then use Cobblemon's trainer theme instead of playing nothing. Do the same in `assets/cobblemon/sounds.json`.

## 5. Turn it on

In game, go to Options > Resource Packs and enable "Battle music for Cobblemon and Battle Dimensions Cobblemon".

## A theme for one trainer

To give one trainer their own theme, for example Cynthia:

1. Put `cynthia.ogg` in `assets/bdcobblemon/sounds/music/`.
2. Add this entry to `assets/bdcobblemon/sounds.json`:

   ```json
   "battle.pvn.cynthia": {
     "replace": true,
     "sounds": [{ "name": "bdcobblemon:music/cynthia", "stream": true }]
   }
   ```

3. In a datapack, copy that trainer's team file and add `"battleTheme": "bdcobblemon:battle.pvn.cynthia"` to it.
