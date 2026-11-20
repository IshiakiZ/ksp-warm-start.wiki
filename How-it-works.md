# How it works

## Where a start goes

The game writes a log as it starts, with the time on every line, and names each file as it begins on it.
So a start can be taken apart from its log. This is one start of Kerbal Space Program 1.12.5 with both
expansions, Scatterer, EVE, TUFX, Waterfall and a few small mods (1677 texture files, 642 models, 489
parts), on an Apple-silicon Mac, with every file already in the operating system's memory:

| What the game is doing | As it ships | With Warm Start |
| --- | ---: | ---: |
| Starting, loading its plugins, their first frame | 5.1 s | 5.2 s |
| Sounds (131 files) | 0.9 | 0.9 |
| **Textures** (667 PNG, 972 DDS, 38 others) | **10.7** | **1.0** |
| Models (642) | 1.6 | 1.4 |
| **The small bundles' descriptions** (228 bundles) | **5.0** | **0.1** |
| Configs and patches | 0.7 | 0.7 |
| Parts (489) | 3.2 | 3.1 |
| **The expansions' files** (3) | **18.3** | **0.2** |
| Planets and space centre | 8.5 | 7.9 |
| The main menu itself | 0.9 | 0.9 |
| **From the log's first line to the main menu** | **54.9** | **21.4** |

(ModuleManager, which most installs have, counts a start its own way and says 53.1 and 19.7 seconds for
the same two.) The three lines in bold are 34 of the 55 seconds, and all three are the game working out
something that comes out the same every time.

## The four things, and how the game is handed each

Nothing of the game's code is changed or patched. Each part uses a door the game already has.

### The expansions' files

Making History and Breaking Ground keep their models, scenes and launch sites in three "asset bundles":
`makinghistory_assets` (133 MB), `makinghistory_scene` (34 MB) and `serenity_assets` (288 MB). Each is
packed as *one* block of LZMA, which packs small and cannot be read in part: to use anything in it, all
of it has to be unpacked. The game does that at every start. It reads each file whole into memory, takes
its checksum, and has Unity unpack it there: 1.2 GB comes out of 455 MB.

Unity can also keep a bundle in blocks of LZ4, which are read straight off the disk a block at a time, as
each thing in the bundle is wanted: opening such a bundle takes no time to speak of. And Unity will make
that kind from the other (`AssetBundle.RecompressAssetBundleAsync`). So a copy of each of the three is
made that way, once, in the background at the main menu, and kept (740 MB).

*The door:* the game's loader keeps a list of the bundles it has loaded
(`Expansions.BundleLoader.loadedBundles`, with each one's checksum) and skips any that is on it already:
"already loaded - skipping...", its log says. The list is open to mods. So at the very start the copies
are opened and put on that list, each with the checksum of the game's *own* file, taken when the copy was
made. The game then checks that checksum against the publisher's signature exactly as it always does, so
an expansion whose files are not the genuine ones is turned away as before.

This is also why the game uses less memory with the mod than without (7.0 GB against 8.2 here, in flight
on the launch pad): the files are no longer unpacked whole into memory.

### Textures

The game loads its textures one file at a time, each from start to finish before the next, all on the one
thread that also draws the screen:

| | Files | On disk | Time | Each |
| --- | ---: | ---: | ---: | ---: |
| DDS | 972 | 1.3 GB | 2.2 s | 2 ms: read, and handed to the graphics card as it is |
| PNG | 667 | 130 MB | 8.0 s | 12 ms: unpacked, squeezed into the card's own format (DXT), every time |

A tenth of the data takes four fifths of the time. So what the game makes of each PNG is kept, as the
finished pixels the card takes, in one file (220 MB), from the first start on; at later starts those are
read back and given to the card as they are. DDS files need no keeping, but they are read by several
threads at once, ahead of the game's own thread, which then only hands over: 1639 textures, 1.5 GB, in
0.9 seconds.

*The door:* for every texture file the game first asks its own list (`GameDatabase.databaseTexture`)
whether a texture of that name is there already and whether the file is newer than the last loading; if
it is there and not newer, the file is passed over. That is how the game reloads only what has changed
when asked to reload, and the list is open to mods. So just before the game reaches its textures they are
put on the list, each as the game's own loader would have left it. Each file that was seen to is given,
for as long as the game is going through them, the date the game itself gives a file whose date it
cannot read (the year 1, newer than nothing), and has its own date back afterwards. That date is the one
thing reached into that is not public: a private field, set through reflection.

What the game would have done is kept to in the corners:

* Where two files make the same name the game ends up with the later one. (Squad ships such a pair: a
  PNG and a DDS of one dust particle.) So does this.
* Where a mod brings its own loader for PNG or DDS files, the game would run that as well as its own.
  Files of that kind are then left to the game.
* The few PNG pictures the game treats as normal maps (names ending `NRM`) it makes unreadable, so they
  cannot be taken down afterwards; those are made again from the file, by the game's own rule.
* The list ends in the order the game would have made it in.
* TGA, JPG, MBM pictures, and DDS files in formats the game itself refuses, are left to the game.

### The small bundles' descriptions

The game ships a couple of hundred small bundles (the pages of its manual, the KSPedia, mostly) and mods
may add more. Each holds a short description of what is in it, and at every start the game opens every
one of them only to read that description, and closes it again. They are LZMA too, so opening one means
unpacking all of it: 228 bundles, 68 MB, 5.0 seconds, of which one bundle of 29 MB takes 1.7. Nothing else
is done with them while the game loads; the pages are opened again one at a time when read.

So after a start in which the game read them itself, every description is written down (100 KB) beside
the size and date of its file. At later starts, while every file is as it was, the game is given the
descriptions and opens nothing.

*The door:* the game's reader of these bundles (`KSPAssets.Loaders.AssetLoader.LoadDefinitionsAsync`)
writes a line in the log as the first thing it does, and another as the last but one. A mod may listen
to the log, and is called while the line is being written: in the middle of whatever wrote it. Between
its two lines the reader lists the files whose names end in `ksp` (an ending it holds in a field), opens
each, and puts what it reads on a list; then it names each description after its file, ties each to those
it depends on, and lists the assets.

* At the first line, if every file the game is about to open is as it was, that field is given an ending
  no file has. The game finds no files and opens none.
* At the second line the ending is put back, the kept descriptions go on the reader's list in the order
  of the files the game would have opened, the reader's list of files is made what it would have been,
  and the reader's own two last steps are run over the list. The game then goes on as always.

If anything is not as it was, nothing is touched: the game reads its bundles itself, and what it read is
kept afresh. That start is also when it is checked that this mod lists the files in the order the game
does; only while it does is anything handed over.

### Two small things about frames

The game's loader does a slice of work and then lets a frame be drawn. Two of its habits cost time for
nothing: while one loading picture fades into the next it does a single file per frame, to keep the fade
smooth; and it holds its frame rate to the limit in its settings even while loading, so that whatever
waits a frame for a file waits longer. Both are held off until the main menu is there. Together they
were worth 1.5 seconds before the rest was done, and less since.

## When a file changes

Each kept thing is good while the file it came from has the size and the date it had. Where only the
date is different, what is *in* the file decides (a checksum of it is kept too): so a mod put back in
place, or a game checked over by its shop, costs a moment and not a slow start. The game itself writes
two of its small bundles out afresh every time it reads them, with the same contents; that is the case
this was first needed for.

When a file really has changed, been added or gone: for textures, only that file is made again, by the
game, in the start that follows. For the small bundles, all of them are read by the game once more. For
an expansion's file, the game loads its own and a new copy is made at the main menu.

## How it was checked

A mod that hands the game ready-made things could quietly hand it the wrong ones. So the mod can write
down everything the game ended up with (see [Building](Building)), and that was compared between a
start with the mod off and starts with it on:

* **Textures:** all 1674, in the order of the game's list: name, size, format, number of smaller copies,
  wrap, filter, and what the game notes of each; and for the 695 whose pixels can be read (every one
  that came from a PNG among them), a sum of the pixels. Identical, byte for byte, in the first start
  (DDS read ahead, PNG made by the game and kept) and in later ones (everything handed over).
* **Descriptions:** all 226, with their 505 assets, what each depends on and the game's list of bundle
  files. Identical.
* The game's manual opens and shows its pages; the expansions' launch sites are where they were.
* The log has no more warnings or errors with the mod than without.

Also tried: a kept picture whose file's date changed (kept), whose file was replaced (made again, that one
only), and taken away; a start with the mod off in between (the two bundles the game rewrites are
recognised by their contents); each part switched off by itself.

## What is left, and why

Of the 21 seconds that remain here:

* **5 seconds** pass before any mod can do anything, or belong to other mods starting up.
* **8 seconds** are the game building its planets and space centre after everything is loaded: two long
  waits inside Unity (3.6 and 2.0 seconds), and a pause of two seconds that the game asks for by name
  (`WaitForSeconds(2)`, in `PSystemSetup.SetupLaunchSites`) so that terrain is there before a launch site
  of Making History is set down on it. That pause could be shortened only by running the game's clock
  fast, and what it protects is where a launch site ends up; it is left alone.
* **3 seconds** are parts, **1.4** models, **0.9** sounds, and **0.9** is this mod handing over textures.

## With hundreds of mods (looked at 2026-10-11; 0.2.0)

The user: "I want it to load faster, especially for people who have hundreds of mods." What a start costs for each
thing a mod brings, from the table at the top of this page:

| Each | As the game ships | With Warm Start |
| --- | ---: | ---: |
| part | 6.5 ms (the middle one 5 ms; none of it waiting) | the same |
| model | 2.3 ms | the same |
| PNG picture | 12 ms | under 1 ms |
| DDS picture | 2 ms | about 0.6 ms |
| sound | 7 ms | the same |

So an install with 5,000 parts, 6,000 models and 15,000 pictures spends about half a minute on parts and a quarter
of a minute on models whatever is kept, besides ModuleManager's own work on the configs (its log says how long) and
each mod's own program starting. Parts are compiled by the game one after another, on its one thread, with nothing
between them to take out (the loader draws a frame only every half second already); a kept copy of a compiled part is
not something the game can be handed. Models could go the way the pictures go (read ahead by other threads and handed
over through the game's own list): not done yet. And most installs that large have KSP Community Fixes, which loads
the game its own way and beside which this mod then stood aside altogether. (From 0.5.0 it leaves the loading to that
mod and keeps only the parts' drag cubes across changes to the mods beside it, the one thing that mod does not do: see
Beside KSP Community Fixes, below.)

**What 0.2.0 does about it: it says where the start went.** The game names in its log each part, model, picture and
sound as it begins on it, with its folder. Warm Start listens to those lines as they are written (it changes nothing),
notes the moment of each, and at the main menu adds the time up by mod: on its page in the Keystone window and in the
log, for example "3.3 s on 489 parts, 1.5 on 642 models ... By mod: Squad 5.4 s; SquadExpansion 1.2 s (parts) ...".
Its own handing over of kept pictures is not charged to whatever the game began on last. It also runs where KSP
Community Fixes is installed (there it sees what that mod's loader still says in the log: the parts). What it cannot
see: a mod's own program starting up, and ModuleManager.

**To do, in this order:** models read ahead and handed over as the pictures are (for installs without KSP Community
Fixes); what of Warm Start can run beside KSP Community Fixes without getting in its way (the expansions' kept copies
against its loading them in the background while parts compile; the small bundles' descriptions), each timed with and
without; and the part compiling itself (the user's word came that evening: "Yeah, go for it"; see the next section).

**Looked at again on a made-up install of 4,755 parts (2026-10-20).** `tools/dev/big_install.py make 9`: nine copies of every
part of the game's own, each under a name of its own (4,755 parts and 3,396 models in all; removed again after), timed with
the probe build. The first start with them took 193.5 s to the main menu, most of it the game making the drag cubes of the
4,266 new parts (152 s on parts); every later start 76.9 to 78.5 s, against 28.5 s for this install's 474 parts:
* 36 s on parts (2.7 s for 474). The look-ups by table answered 29,719 look-ups (116 checked, all the same); the icons, 4,410
  of 4,740 made without waking; the words looked up once, 2,343,250 of 2,415,074 asks (a second or so at this size).
* **A part's compiling grows with the parts compiled before it:** each of the nine copies is the same 474 parts, and each
  took longer than the one before, 2.4 ms a part in the first and 4.6 ms in the ninth, some 5 s in all at this size, growing
  as the square of an install. It is in none of the steps timed: each of the part loader's own methods, the drag cubes',
  the part's own set-up, its modules', the reading of its config, the localiser's, the collector's runs (four in 4,000
  parts). Nor in the game's parenting of every part it makes under its loader's one object: timed alone (the development
  build's `SmoothRunning.Running.Hierarchy`), parenting 5,000 copies of 60 pieces one by one into one object cost 4 to 7
  thousandths of a millisecond each, 37 to 54 with a collider and a cube on every piece, barely more for the last than the
  first. **Found and mended (0.5.0):** the game asking, three times for every part, whether a flight is going on; see the
  asks for a flight while loading, below.
* The end of the loading, after the game says "Loading Systems: Elapsed time is ...": one frame of 7.3 s (3.1 s for 474
  parts): the game's and Unity's clean-up before the next scene, going through every object loaded.
* ModuleManager: some 3 s more on the configs than with 474 parts, and 3.4 s of its own tests.

## The asks for a flight while loading (0.5.0, 2026-10-20)

What made a part's compiling grow with the parts before it. The probe build was made to time every call
`PartLoader.ParsePart` makes, where it makes it (Unity's own included), by every 500 parts, on the large install. One
call grew and nothing else did: `FlightGlobals.fetch`, 0.34 ms a part in the first 500 parts and 2.46 ms in the last. It
is the game asking whether a flight is going on, and on the loading screen there is none: the game's getter then looks
for one through every object loaded (`FindObjectOfType`), each search longer than the last as the models and parts pile
up. Counting who asks (the probe build again, every eighth ask's callers): every part asks three times, once in
`ParsePart` and twice in the loop around it (`PartLoader.CompileParts`); 1,446 asks in a start of this install, 14,244 in
one of the large install.

With the look-ups by table on, those asks are now answered at once while the game loads, with what the search finds
there: no flight. One in 64 is checked against the game's own search; if that ever found a flight, the game would search
for itself from then on. At the first scene after the loading screen (the main menu) the game's getter is put back as it
was, so in play nothing of Warm Start's is in it.

| The large install (4,755 parts), the probe build both times | Before | After |
| --- | ---: | ---: |
| to the main menu | 75.2 s | 52.6 s |
| the game's own "Loading Systems" | 60.3 s | 37.5 s |
| on parts | 37 s | 14 s |
| `ParsePart`, ms a part: the first tenth of the parts, the last | 3.66, 4.81 | 3.21, 1.93 |

After the first tenth (slower either way: the models are read for the first parts) every part now takes about as long as
the one before it, 1.7 to 2.0 ms. On this install (474 parts, 642 models) it is a few tenths of a second: the parts'
stretch of a start 2.6 to 2.7 s before (three starts with the probe build), 2.1 to 2.5 after (two ordinary starts and one
with the probe), the main menu in 25.0 s.

## The first start's minute (looked at 2026-10-20)

A first start made up: Warm Start's kept files moved aside, the game started (73.2 s to the main menu, nothing handed over)
and left at the main menu for two minutes while each second's frames were counted, then everything put back as it was.
What the first start keeps is now mostly kept while the game loads: the pictures (667, 221 MB) and the small bundles'
descriptions before the main menu, the drag cubes at it (8 ms). At the main menu only the expansions' copies are made: the
three in 18 s, 740 MB, while the menu drew at about 240 frames a second throughout (4.0 to 4.3 ms a frame; its first second,
the menu itself settling, 370 ms a frame). Nothing to cut: the minute is a quarter of one now, and not felt.

## The parts' drag cubes, kept across mod changes (0.3.0, 2026-10-12)

The user, having allowed it the day before ("May Warmstart change the game's own part compiling code? Yeah, go for it.
You can also formulate your own ways to compile to make it better"), asked that night whether it had been done. It had
not. So first the game's own compiling was timed, method by method (a measuring tool wrapped 76 of its methods in
stopwatches through Harmony for one start, and was taken out again), on this install: 489 parts, 642 models, 1,674
pictures.

**Where compiling a part goes** (thousandths of a second for all 474 parts that are compiled from their descriptions;
"own" is with what it calls taken off):

| The game's method | Calls | With what it calls | Own |
| --- | ---: | ---: | ---: |
| `PartLoader.ParsePart` (a part, whole) | 474 | 2,270 | 366 |
| `Part.AddModule` (its modules) | 1,937 | 693 | |
| `PartLoader.CreatePartIcon` (the copy shown in the editor's list) | 474 | 682 | 404 |
| `PartModule.Awake` | 5,448 | 649 | 277 |
| `BaseFieldList.CreateList` (each module's fields, by reflection) | 7,067 | 432 | 319 |
| `PartLoader.CompilePartInfo` (what the editor says of the part) | 474 | 297 | 113 |
| `PartLoader.CreatePart` | 474 | 251 | 127 |
| `Localizer.Format(string)` | 713,588 | 220 | 220 |
| `PartLoader.CompileModel` | 557 | 179 | 54 |
| `Debug.Log` | 4,191 | 107 | 107 |
| `GameDatabase.ExistsModel` | 642 | 88 | 88 |
| `GameDatabase.GetModelPrefab` | 497 | 79 | 79 |
| `PartLoader.GetDatabaseConfig` (a part's record) | 895 | 56 | 37 |

Two things in it grow with the square of an install's size, and one is not in the table at all:

* **Looking a model up walks the whole list of models**: 177 millionths of a second for the last of 642, nothing for
  the first. With ten times the models each look-up costs ten times as much, and there are ten times as many parts
  asking. (A picture: 5.6 millionths for the last of 1,674. A part's record in the game's own part database is found
  the same way, by walking it.) At 6,000 parts and 8,000 models that is most of a minute at every start.
* **The drag cubes.** A part's drag cube says how much of it the air meets from each of six sides. The game makes one
  by taking pictures of the part and measuring them: about 30 thousandths of a second a part, with frames drawn in
  between, and none of it shows in the table because it happens between the methods. The game keeps the cubes in
  `PartDatabase.cfg` and looks there first. **ModuleManager deletes that file whenever anything about the mods has
  changed** (a mod added, updated, taken out; a config edited): a patch might have changed a part's shape. The start
  that follows makes every cube of every part again. Here: 412 cubes, and the parts took 15.2 seconds instead of 3.2.
  With thousands of parts it is minutes, after every mod update.

**What 0.3.0 does about the second.** Each part's cubes are kept (in `PluginData/cubes.txt`) beside a mark of what the
part was made from: its whole description as the game has it after every patch, the dates of its description's file
and of its model files, and which build of which library its class and each of its modules come from. Before the game
compiles its parts, the cubes of every part whose mark is what it was are put back into the game's own
`PartDatabase.cfg`, and the game finds them there. A part whose description, models or code changed has another mark,
and the game makes its cubes again, as it would have. None of the game's code is changed: the door is the game's list
of loaders, where this mod puts one of its own directly before the parts' (and after ModuleManager's, which is the one
that deletes the file; the game's list here read FontLoader, GameDatabase, PostPatchLoader, PartLoader,
ExpansionsLoader).

**It checks itself.** A few of the parts whose cubes could have been handed back are left to the game each time (4;
12 where any library has come, gone or been built anew since the cubes were kept), and what the game makes is set
beside what was kept, number by number, within a fiftieth. If one differs, everything kept is thrown away and the
game's record with it, and the next start makes every cube afresh. (Why a fiftieth and not to the last figure: the
game itself, making every cube twice in two starts with nothing changed, gave 8 lines in some 600 that differed, all
of parts that move, by half a hundredth at most. A part made a tenth larger differs by a fifth.)

**Seen** (2026-10-12, a Mac, the game's release build, each a start of its own):

| What was done before the start | ModuleManager's cache | Cubes handed back | Cubes the game made | Parts took | Main menu after |
| --- | --- | ---: | ---: | ---: | ---: |
| a config added that changes nothing (0.2.0, and 0.3.0's first start) | rebuilt | none | 412 | 15.2 s | 33.9 s |
| the same again, with the cubes kept | rebuilt | 470 | 3 (the check: 4 parts) | 3.2 s | 21.3 s |
| a patch making one pod a quarter larger | rebuilt | 469 | 5 (the pod, and the check) | 3.2 s | |
| the patch taken out | rebuilt | 461 | 13 (the pod, and the check: 12) | 3.4 s | |
| nothing | used | none needed | 0 | 3.1 s | 21.0 s |

The pod's cubes came out a quarter larger in each direction with the patch (areas 1.058 to 1.653, which is 1.25
squared) and as they had been without it; every check agreed.

**Three things found on the way**, each of which cost a start: the mark has to be made before the game compiles the
part, because the game takes a dozen values out of a part's description as it compiles it (name, title, cost, what
it says of itself); the game's first loader is a font loader, not its files' one; and the game never writes the file
dates its own record was meant to carry (it sets a value that is not there, which does nothing), so the game itself
never notices a changed model: ModuleManager's deleting the file is all that ever made it look again.

**What a mark cannot see:** a module whose shape depends on something outside the part's own description (a setting of
the mod's own, read while the part is made), and a mod that changes how the game makes every cube (KSP Community
Fixes does: until 0.5.0 this mod did nothing at all beside it; from 0.5.0 the cubes are handed back beside it too, and
the 12 parts left as the check, made its faster way, came out as they were kept: see Beside KSP Community Fixes,
below). The check is the guard against both, and the switch.

**Run on Windows** with the rest of what 0.3.0 and 0.4.0 add: 21 s to the main menu. **Not tried:** Linux (it is
plain C# and file names the game itself uses). On an install made large for
the test (the next section) the cubes of 4,736 parts were handed back in 0.19 s after a change to the mods, and the
parts took 40.6 s where making 3,712 cubes had taken them to 148.5 s.

## The look-ups by table (0.3.0, 2026-10-12): the one part that changes the game's code

The game finds a model, a sound or a picture by its name by going through the whole list of them and comparing names
(for a model and a sound it asks Unity for each name on the way, which makes a new piece of text every time). A
part's record in the game's own part database is found the same way. Every part asks several times while it is
compiled, so the cost grows with the square of an install's size.

With the Harmony mod (HarmonyKSP) installed, a companion library of Warm Start's (`WarmStartCompanion.dll`, which the
game loads only where Harmony is) puts a table beside each list, name to place, and answers from it: thirteen of the
game's methods (`GameDatabase.ExistsModel`, `GetModelPrefab`, `GetModelPrefabIn`, `GetModel`, `GetModelIn`,
`GetModelFile`, `ExistsTexture`, `GetTextureInfo`, `GetTexture`, `ExistsAudioClip`, `GetAudioClip`, `GetAudioFile`,
and `PartLoader.GetDatabaseConfig`). The answer is what the walk would have given: the first of that name; pictures
without regard to capitals, and through the game's table of flags that stand for one another, as the game does. (From
0.5.0 a fourteenth while the game loads, `FlightGlobals.fetch`: see the asks for a flight while loading, above.)

**Kept true.** A table is good only for the very list it was made from, as that list was: the list's own count of the
changes made to it says so. Where things were only added at the end since (as while the game loads), they are added
to the table; anything else, and the table is made again. A hit is looked at before it is given (is that still its
name?).

**It checks itself.** One look-up in 256 the game's own walk is run as well and the two answers are compared. At the
first difference every table is put away for the rest of the session, the game doing its own look-ups as it always
has, and the mod's page and the log say so. (For trying it out, `tablecheck = all` in the mod's settings file checks
every one: 5,620 look-ups from the game's start to a rocket on the pad, all the same.)

**What it is worth.** On the game alone, nothing that can be measured (0.2 s of look-ups in a start of 21). So an
install was made large for the test: nine copies of every part of the game's own and of its models, under names of
their own (4,755 parts and 3,396 models in all), each start a start of its own on a Mac, the copies taken out again
afterwards:

| The large install | To the main menu | Of it, parts | Of it, the game's files |
| --- | ---: | ---: | ---: |
| its first start: 3,712 new parts' drag cubes to make | 179.3 s | 148.5 s | 19.5 s |
| a config changed (ModuleManager rebuilds), the cubes of 4,736 parts handed back in 0.19 s | 71.5 s | 40.6 s | 19.6 s |
| an ordinary start, look-ups by table off | 78.3 s | 45.4 s | 21.5 s |
| an ordinary start, look-ups by table on (two starts) | 70.9 s, 70.5 s | 40.5 s, 40.2 s | 19.0 s, 19.3 s |

So at that size the tables are worth seven to eight seconds of every start, a tenth of it, and the kept cubes a
hundred and eight seconds of every start that follows a change to the mods. The test understates the tables: most of
the copied parts name the game's own models, which stand at the head of the list and are found at once by the walk
too; an install of real mods has its models all down the list.

**What it cannot see:** something already in a list being given another name without the list being touched. Nothing
in the game does that; a mod that did would be found by the check sooner or later, not at once.

**Run on Windows** with the rest of what 0.3.0 and 0.4.0 add: 21 s to the main menu. **Not tried:** Linux; beside
mods that put things into those lists while the game runs (the tables follow
a list that grows, and are made again when it is changed otherwise: seen only with the game's own loading). Beside
KSP Community Fixes, which has tables of its own, this is not put in at all.

**What is left of a part's nine thousandths of a second** at that size (it is six and a half on the game alone, so
something else still grows with the install): to be measured the same way, on the large install.

## The parts' icons, made without waking (0.4.0, 2026-10-17)

The user, 2026-10-17: "can you improve warm start and smooth running, do necessary research". The game's own
compiling was timed method by method again (the same Harmony stopwatches as for 0.3.0, put in for a few starts and
taken out), on the same install: a part took 4.6 thousandths of a second, and the biggest piece of it was the part's
icon, the little model that turns in the editor's list: 1.5 thousandths, 710 for all 474 parts.

**How the game makes an icon** (`PartLoader.CreatePartIcon`): it copies the whole part, awake, so that the part and
every one of its modules set themselves up in the copy as they would on a craft; tells each module the icon is being
made (no module of the game's own does anything then); takes out of the copy the part, its modules, effects,
colliders, lights, particles and animations, and the meshes tagged to be hidden in icons; measures what is left and
gives it the editor's materials. Timed step by step: the copy 0.57 thousandths, the waking 0.67, the taking out 0.26.
And of the copying alone nine tenths is the part and its modules: what is below the part's root (its model, mostly)
copies in a ninth of the time of the whole.

**What 0.4.0 does.** Where everything on a part's root is of the kinds the game takes out (the part, its modules, its
sounds and effects) or the highlighter the icon keeps, and nothing below the root refers to anything outside its own
child (a skinned mesh's bones, a renderer's probe anchor), only what is below the root is copied, one child at a time,
under a new root named, placed and switched as the game's copy's would be, with a new highlighter (which keeps no saved
state of its own). Anywhere else the whole part is copied. Either way the copy is made inside a holder that is switched
off, so nothing in it wakes; what the game would take out is found as its helpers find it (everything of that kind
that would be awake) and taken out with the same calls; and only then is the copy let out, for what is left to wake.
From there it is the game's own steps, its own measuring and materials called as it calls them. With the game's 474
parts, 383 were made this way, all of them copying only what is below the root.

**Kept true.** A module or component with code of its own that runs as it wakes could make the game's icon differ from
this one: the game wakes it in the copy before taking things out, this way never does. Every kind of module and
component is looked at once (does it, or anything between it and the game's own base, have a method Unity calls as a
thing wakes or goes, or `OnAwake`?), and every kind that does is tried before it is trusted: the first part with it is
made both ways and the two icons compared, every object (name, switch, layer, tag, place, size), every component and
its kind, every mesh, every material (name, shader, keywords, picture, colour), every renderer's settings, every
skinned mesh's bones by where they are. Where they differ, parts with that kind are left to the game for the rest of the
session, and the log says why. Trusted kinds are tried again one part in 16, and where a comparison is made the game's
own icon is the one kept. A difference in a part whose kinds were all trusted puts the whole thing away for the session.
With the game's parts: 87 compared (the first part of each new kind), 4 left to the game.

What the comparisons found, with every part made both ways (`iconcheck = all` in the mod's settings file):

* **The part variants** (`ModulePartVariants`) make their own copy of each of the model's materials as they wake
  (`renderer.material`), so the game's icons of 161 parts have materials named "... (Instance) (Instance)", where the
  first copy made this way had "... (Instance)". The game's editor reads those names (it cuts them at "(Instance"; the
  variants compare them), so this way does what the variants do, renderer for renderer, and their icons came out the
  same.
* **The drills' dust** (`KSPParticleEmitter`, in the drills) puts back, as it wakes, the particle system the game
  has just taken out. Woken after the taking out, it would leave one in the icon that the game's has not: parts with it
  are left to the game.

Every other one of the 474 parts came out the same both ways. What this way does not do that the game did: tell the
game's listeners that the copy's part was destroyed (the game says so for every icon it makes; nothing listens for
that while the game loads).

**Measured** (the same Mac, three starts each): the icons took 438 thousandths in all instead of 710, a part 4.1
thousandths instead of 4.6. Most of what is left is the 87 parts made both ways, which also pay for the first run of
each kind's own code. With a large install the saving grows with the parts: about a thousandth for every part made this
way.

**What is learnt is kept (0.5.0).** Every kind with code of its own for waking was tried afresh at every start: the
first part with it made both ways and compared, 87 parts of the game's 474, which was most of what the icons still
took. Now what was learnt is kept for the next start, in this mod's own folder (`icon-kinds.txt`, a line a kind): the
kinds that came out the same, and those that did not, each with the size and date of the library it is in, so that a
mod updated, or any library changed, has its kinds tried again. The one part in sixteen tried again among trusted
kinds goes on as before, and anything that comes out different where it was trusted puts the icons away for the
session and throws what was kept away. Measured (the same Mac, three starts each way): 33 parts made both ways
instead of 87, and the parts compiled in 2.7 to 2.8 seconds instead of 3.0 to 3.2.

## The models, without a frame between them (0.5.0, 2026-10-17)

The game's loader hands each model to its loader for .mu files as a coroutine of its own and waits for it to end;
that loader never waits for anything, but Unity lets the game's loader go on only at the next frame, so the models
come in one a frame. Measured with the start probe (the game's reader timed method by method): reading all 642
models in the game's own reader took 0.9 seconds; the models' stretch of the start was 1.6 seconds and more, the
rest frames drawn between them (with a busy loading screen as much as 3.8).

Now, as soon as the game has begun on its first model, the rest are read by the game's own reader (so any mod's
changes to it apply), in slices of a sixth of a second a frame so that the loading screen still moves, each set up
as the game's loader sets it up: named by its path, under the game's database, switched off, put on its two lists in
the order of the files, and the game's own line for it written to the log. Coming to a model it already has, the game
passes over it, as it does the textures handed over (their files dated the year 1 for it until the main menu). A
model the game is already on is left to it: it puts each on its list only at the frame after the line it writes for
it, and read here in between, five came out twice on the list at the first try; those lines are listened for. A
model its reader cannot make is left to the game, which tries it and says so in its log as ever; where a mod has a
loader of its own for .mu files, the models are all left to the game.

Measured (the same install, starts compared stage by stage from the log): the models' stretch 0.9 seconds instead of
1.6; the game's assets loaded 0.8 seconds sooner, and the main menu 1.3 seconds sooner (21.9 seconds after the log
began, against 23.2); 642 model lines in the log, each once, as before.

## A save's load and the way to flight (measured 2026-10-19)

Timed with the probe build (`SceneProbe.cs`, made with WSPROBE only: never in the installed library): from the main menu to
the space centre 7.2 s to settle (its ready event at 3.2 s), 1.47 s of it the home world's terrain started from nothing; the
space centre to flight 7.0 s at a launch, of it the terrain 1.35 s and the craft's building 1.2 s. The start itself: the
main menu 23.8 s after the log began (ModuleManager's cache made again that time); its parts 3.6 s (474 parts); on the way
from the loading screen to the main menu one frame of 8.85 s, 8.0 s of it a mod's own Start (Natural Weather's clouds,
made ready ahead of the first flight: the first start after their shaders changed; at the next start, 0.4 s). The first flight after a start holds a frame of 11.7 s with nothing logged and no
timed step in it; a native sample through it found the main thread computing in the engine's or the game's own code, not
in the graphics driver. The next look: every one of the game's own behaviours' Awake and Start timed.

## Looked at again (2026-10-20): a save's load, the first flight, a launch

The probe build again, on the release builds, a fresh start: the main menu to the space centre settled at 7.6 s (its ready
event at 3.6 s), 1.40 s of it the home world's terrain started from nothing, every other step of the game's 131 ms or less
(the save's own load 131 ms, the game's start 114, the scenarios' loads 80), Natural Weather's driver 87 ms; and Natural
Light reading its floodlights' model and pictures at the first space centre of every game, 0.44 s: since Natural Light
0.12.0 it keeps what it makes of the two pictures, and reads them back in 14 ms (the fixture 29 ms in all). The first flight after the start settled at 11.3 s (its
ready event at 4.7 s), its longest frame 3.6 s, the terrain's start in it; no frame of 11.7 s, here or in the development
build traced the same way: what held the first flight on 2026-10-19 has not come back. And a launch built the home world's
terrain twice, the second time for nothing: Smooth Running (0.3.0) leaves it out, a launch a second sooner.

The terrain's start is the largest step of every scene change, and it is the game's own: it builds the whole sphere round
the craft or the space centre at once (482 squares, the worlds' heights at 108,450 points) before the scene shows. Built
over frames instead, the ground would be seen filling in round the craft, and EVE's clouds, Scatterer and the space
centre's buildings start with it. Left as it is.

## Words looked up once (0.5.0, 2026-10-20)

**Measured** (the probe build, 474 parts): while the parts are compiled the game asks its localiser for words 430,734 times.
Every field, event and action of every part module has its name looked up as it is made, some 220 a module, and every
module's description for the editor is put together from looked-up words with numbers put in. Each ask looks the tag up and
unescapes the answer into a new piece of text, and one with something to put in also goes through the grammar library: 48
thousandths of a millisecond each, 154 ms for 3,234 of them; the plain ones 155 ms.

**Here** (with the Harmony mod): while the game loads, on its own thread, each answer is kept by what was asked (the tag, and
what was put into it) and given again; all of it is let go at the main menu, and in play the localiser answers for itself.
Not while the localiser shows its keys or logs the ones it lacks, nor after the language changes. It checks itself: one
answer in 256 is asked of the localiser as well and the two compared; at the first difference everything kept is thrown
away and the localiser answers for itself from then on.

A start with it and one without, the same day: the asks with something put in 154 ms without, 70 with; every module's
description 214 ms without, 144 with; the plain asks 155 and 130 to 139 (most of their time is the asking itself). 374,556
of 430,734 asks answered from what was kept, 54,689 kept, 1,489 checked and all the same. A tenth of a second of a start
here (the main menu came at 28.2 s without and 28.5 and 28.8 with: the start varies by more than that), more with more
parts. The rest of a part module's setting up (240 thousandths of a millisecond each, half a second for this install's
1,978) is the game's own making of its lists of fields, events and actions and each module's own, made afresh for every
part and nothing in them the same from one part to the next: left as it is.

## Tried, and not kept

* **All the sound files asked for at once.** The game asks for one, waits, asks for the next; Unity reads
  each on another thread. Asking for all 131 at once does away with the waiting, and the result was the
  same list of sounds. But most of the time is in taking each finished sound from Unity, which has to be
  done on the game's own thread either way, and the start was no faster (20.0 seconds with and without).
* **The sounds asked for together and handed over as each came (2026-10-17)**, as the models are: all of them asked
  for in the game's own way, two dozen at a time, each put on the game's lists as it came and passed over by the game.
  It worked (125 of the 131 handed over in 0.8 seconds, the game loading the first six itself, none twice), and the
  start was no shorter: the sounds' stretch ended at 7.4 seconds instead of 7.7. That stretch is not the sounds': the
  game loads them while the textures are read ahead by eight threads, and it ends when the textures are handed over,
  which happened at 6.6 seconds both ways. The sounds come in meanwhile at no cost.
* **Unity's own loading settings turned up** (how much of each frame it gives to loading in the
  background, how big a buffer it sends textures to the card through). Once the three things above are
  kept, nothing is loaded that way during a start; seven starts with and three without differed by less
  than they differ among themselves.
* **A bundle with nothing in it**, for the small bundles: the game was to be kept busy opening it for a
  frame while the descriptions were put on its list. The game got through it before the next frame began.
  The log's two lines are exact, where a frame is not.

## Beside KSP Community Fixes

[KSP Community Fixes](https://github.com/KSPModdingLibs/KSPCommunityFixes) has a faster loader of its own
among the many things it does, by another road: it replaces the game's loading loop (with Harmony),
reads files on other threads and keeps PNG pictures squeezed. Version 1.41.1 took 31 seconds for the
start above on the same Mac, and 313 for the first one, in which it made its own kept pictures. The two
are not meant to be used together: where it is installed, Warm Start leaves the loading to it.

What it does of Warm Start's (read from its own code, 1.41.1): the textures, the models, the sounds and the
loader's pace (its FastLoader), the small bundles' descriptions (the same), the look-ups by name (GameDatabasePerf),
the icons (PartParsingPerf), the expansions' files (loaded in the background while the parts compile:
ExpansionBundlePreload), and the making of drag cubes (faster: DragCubeGeneration). What it does not do is keep
the drag cubes across the times ModuleManager throws the game's record of them away. So from 0.5.0 that one part
of Warm Start runs beside it. It still runs the game's own list of loaders and reads the game's own record of the
cubes, so Warm Start's loader puts the kept cubes into that record before the parts as ever, and its faster
making makes the rest. Tried in a copy of the game with KSP Community Fixes 1.41.1 put in (which changes some
parts, and so throws the record away, as adding a mod does): the cubes of 431 parts handed back, the 31 parts it
changes made again, and the 12 parts left for the game to make as the check (made by its own way) came out as
they were kept; at the next start, with nothing changed, nothing to hand back. The expansions' files handed over
unpacked were tried beside it as well: no faster (11.3 seconds against 12.0), since its own loader for them reads
and checks each expansion's file itself and does not look at what is loaded already; not kept then (with that loader
of its in place: below).

**The expansions beside it (0.6.0, 2026-10-24, on the PC).** Asked for as this mod taking the loading back from KSP
Community Fixes. Measured first, on Windows 11 (KSP 1.12.5, Direct3D 11, KSP Community Fixes 1.41.1 and this
workspace's other mods), seconds to the main menu by this mod's own line:

| | to the main menu |
| --- | --- |
| Warm Start alone | 19.2, 17.5, 17.7 |
| both, KSP Community Fixes loading (0.5.0) | 26.7, 26.3, 26.7 |
| both, its loader put aside, Warm Start loading | 27.6, 27.6 |
| both, KSP Community Fixes loading, its loading of the expansions held back and the copies handed over (0.6.0) | 18.4, 18.3, 18.1 (20.8 at the start that made the drag cubes again) |
| both, its loader put aside as well | 19.2, 19.5, 19.3 |

Its loader was no slower than this mod's way; the expansions were what cost the time. Its ExpansionBundlePreload
replaces the game's ExpansionsLoader.StartLoad and loads each expansion from its packed file, whatever is on the
game's list of loaded bundles, and the main menu waited on it: the expansions ready 18.3 s into the log, against 9.0
with the copies handed over, and the main menu at 24.3 against 15.3. So now, where the copies are handed over, that
patch is held back by the companion (`src/WarmStartCompanion/Aside.cs`), the way KSP Community Fixes itself holds a
patch back: its CanApplyPatch says no, and it writes "Patch ExpansionBundlePreload not applied (Warm Start has handed
the game its unpacked copies of the expansions' files)". The game's own loader then passes over the copies ("already
loaded - skipping"): the expansions loaded in 0.27 s instead of 8.6, the same 483 parts and 1,927 modules compiled.
Where no copy is handed over (the first start, or an expansion's file changed) the patch goes in as ever, and the
copies are made at the main menu as without it (tried: made beside it with its own loading of them done, handed over
at the next start). The companion that holds it back needs the Harmony mod, which KSP Community Fixes needs as well.

Putting its whole loader aside (every patch of its fast loader, and its look-ups by name, taken out by Harmony; the
game loading its own way, with everything this mod keeps) was tried on the way, and is not kept: a second slower, and
far more of another mod's insides touched. Filmed on the pad with every frame, both ways (the copies handed over, and
not): no flicker, flash or jump in either, frame times the same (14.1 and 14.2 ms the median).

## On Windows and Linux

Everything here is plain C# and Unity calls that are the same on every platform, and the kept formats are
the ones every desktop graphics card takes.

**Windows** (2026-10-09): Windows 11, KSP 1.12.5 from Steam on Direct3D 11, an NVIDIA GeForce RTX 4080
SUPER, a copy of the game with Keystone, Smooth Portraits, Kerbal Skins, Volumetric Explosions and the AI
Bridge in it, measured by the mod's own line in the log:

| Where the game was | Warm Start off | Warm Start on, everything kept handed over |
| --- | --- | --- |
| an NVMe SSD | 47.2 s | 16.7 and 18.5 s |
| a hard disk | not measured | 54.1 s (the first start, which keeps everything, took 94.1) |

Every part was handed over: 3 expansion bundles in 51 to 85 ms, 1,568 textures (1,431 MB) in about a
second (13 on the hard disk, most of it waiting for the disk), 226 descriptions of what is in 230 bundles.
The copies of the expansions' files were made at the first start's main menu in 20 s (740 MB). The copy of
the game was then moved from the hard disk to the SSD: its first start there handed over the textures and
the expansions' copies, found two bundles more than before (230 against 228) and so let the game read the
bundles' descriptions itself that once (28.2 s), and kept them again for the next. The log had nothing else
from it.

On 2026-10-10, with every mod of this family in the copy but Natural Weather: 17.5 s to the main menu on
Direct3D, and 18.3 s with the game started on OpenGL (`-force-glcore`, OpenGL 4.5), where the textures kept on
Direct3D were handed over as they were (1,568 of them in 1.1 s, none to keep again).

**Linux:** never run.
