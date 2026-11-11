# Warm Start: the long description

The front page is kept short. This is what it said in full until 2026-10-12, when it was cut down: what the mod
does at length, what is good to know, and what was tried on each system. Nothing was lost in the cutting, and
what came after (0.3.0 to 0.5.0) is here too.

Kerbal Space Program starts in less than half the time, because what it works out afresh at every start
is kept from the last one.

![From starting the game to its main menu: 55 seconds as the game ships, 21 with Warm Start (measured)](img/warm-start.gif)

![Where the seconds of a start go, as the game ships and with Warm Start](https://github.com/IshiakiZ/ksp-warm-start/blob/main/src/WarmStart/img/warm-start.svg)

For Kerbal Space Program 1.12.x. Needs [Keystone](https://github.com/IshiakiZ/ksp-keystone), a separate download ([its page on SpaceDock](https://spacedock.info/mod/4665/Keystone)): this mod does not load without it.

Three things take most of a start, and each comes out the same every time:

* **The expansions' files.** Making History and Breaking Ground keep their models and scenes in three
  files that the game unpacks whole, into memory, at every start. A copy of each is kept that needs no
  unpacking.
* **Textures.** Every PNG picture is unpacked and squeezed into the graphics card's own format, every
  time. What the game makes of each is kept, and handed back. The DDS pictures, which are finished
  already, are read by several threads at once.
* **The small bundles.** The game opens each of a couple of hundred small bundles (its manual's pages,
  mostly) to read a short description out of it. The descriptions are kept.

None of this changes the game's code, and what the game ends up with is what it makes by itself: that was
checked texture by texture and description by description.

## Since 0.3.0

Later versions do more. Most of it shows in the start after a change to the mods, or on an install with thousands
of parts.

* **The parts' drag cubes (0.3.0).** A part's drag cubes say how much of it the air meets from each side. Whenever
  a mod is added, updated or taken out, ModuleManager throws the game's record of them away, and the start that
  follows makes every part's cubes again: half a minute for a thousand parts. Now the cubes of every part that is
  exactly what it was are handed back, and only the parts that changed are made again. Here, after such a change,
  15.2 s of parts came down to 3.2 s, and the main menu came after 21.3 s instead of 33.9. A few parts are left to
  the game each time and compared with what was kept.
* **The models, one after another (0.5.0).** The game waits a frame after every model it reads. Now they are read
  one after another: the models' stretch of a start 0.9 s instead of 1.6 s here (642 models), the main menu 1.3 s
  sooner.

With the Harmony mod (HarmonyKSP) installed, which Warm Start does not need, four more things are done by changing
a little of the game's code. Each checks itself against the game's own way, and stands aside where the two differ.

* **Look-ups by table (0.3.0).** The game finds a model, a picture, a sound or a part's record by going through the
  whole list of them. With this each is found by name in a table. Nothing that can be measured with the game alone;
  on a made-up install of 4,755 parts, seven to eight seconds of every start, a tenth of it.
* **Icons made without waking (0.4.0).** The game makes each part's icon by copying the whole part, awake, and then
  taking most of it out again. Here the copy is made asleep, and only what is left ever wakes: 0.71 s of icons came
  down to 0.44 s, with 474 parts. From 0.5.0 what the checks learn is kept from one start to the next (33 parts
  checked instead of 87).
* **Words looked up once (0.5.0).** Every part module's names and descriptions are looked up hundreds of thousands
  of times at a start (430,734 here), the same few thousand words. The answers are kept while the game loads and
  let go at the main menu: a tenth of a second here, a second or so on the made-up install.
* **The asks for a flight (0.5.0, with the look-ups by table).** Every part asks three times whether a flight is
  going on, and on the loading screen each ask was a search through everything loaded, longer with every part. Now
  they are answered at once while the game loads: on the made-up install 37 s of parts came down to 14 s, and the
  main menu came after 52.6 s instead of 75.2; here, a few tenths of a second.

## Install

Install [Keystone](https://github.com/IshiakiZ/ksp-keystone) first: it is a download of its own, and its `Keystone` folder goes into your KSP
`GameData`. Then copy the `WarmStart` folder from this mod's download into `GameData` beside it.

The first start after that is as slow as ever, and at its main menu some twenty seconds of work go on in the
background (a line at the foot of the screen says so). From the second start on it is fast.

## What it costs

About a gigabyte of disk, in `GameData/WarmStart/PluginData`: three quarters of it the expansions' copies,
the rest the textures. Deleting that folder loses nothing but the time to make it again.

It costs no memory. With it the game used 1.2 GB *less* here (7.0 GB against 8.2), because the
expansions' files are no longer unpacked into memory whole.

## Settings

In the Keystone window (the keystone button on the game's toolbar, or Option-K on a Mac, Alt-K elsewhere).
Each part can be switched off by itself; what is kept stays on the disk.

With Keystone 0.11.0 the page has a Simple view and an Advanced one, which adds the two marked *Advanced* below (with an
older Keystone they are on the page with the rest). Each as installed is the start as it was before them.
Both are read as the game loads, so a change takes from the next start.

| Setting | Installed as | |
| --- | --- | --- |
| Warm start | on | off: the game starts as it always has |
| Do not wait on the loading screen | on | the loader does not slow down while one loading picture fades into the next |
| Load at any frame rate | on | the game's frame-rate limit is lifted until the main menu is there |
| Models without a frame between them | on | the game's models read one after another, not one a frame (0.5.0) |
| Models read in a frame for | 160 ms | *Advanced*: how long the game reads models in one frame before the loading screen is drawn again, 20 to 1000 ms. Longer: a little faster, and a loading screen that moves in jumps |
| Textures, ready made | on | PNG pictures kept as the game made them, DDS pictures read ahead |
| Textures read ahead | 128 MB | *Advanced*: how much of the textures' files is read ahead of the game taking them, 32 to 512 MB. More: fewer waits on the disk, and more memory held while the game loads |
| What is in the small bundles, kept | on | the descriptions the game reads out of its small bundles |
| The expansions' files, unpacked | on | the copies that need no unpacking (most of the disk) |
| The parts' drag cubes, kept | on | each part's drag cubes, handed back after a change to the mods unless the part changed (0.3.0) |
| Look-ups by table | on | models, pictures, sounds and parts' records found by name in a table; and the asks for a flight answered at once while the game loads (0.3.0; the asks 0.5.0) |
| Icons made without waking | on | each part's icon made from a copy that does not wake (0.4.0) |
| Words looked up once | on | the localiser's answers kept while the game loads, and let go at the main menu (0.5.0) |

The last three need the Harmony mod (HarmonyKSP), which Warm Start itself does not: without it they do nothing,
and the page says so.

The page also says how long this start took, and the last one without anything kept. And (from 0.2.0) where the
start went, mod by mod: which mods' parts, models, pictures and sounds the seconds were spent on, so that with
hundreds of mods one can see which are worth their wait.

## Good to know

* When a file changes (a mod updated, added or taken out), only what was kept of that file is made
  again, in the start that follows.
* It does not make everything faster. The game's own start before any mod runs, its parts, and its
  planets and space centre take 17 of the 21 seconds that are left on the Mac. The first and the last are left
  alone; what is done about the parts is under "Since 0.3.0", above.
* With **KSP Community Fixes** installed, which loads the game its own, faster way, Warm Start leaves the
  loading to it, and keeps only what of Warm Start's KSP Community Fixes does not do. From 0.5.0 the parts' drag
  cubes across changes to the mods: tried with KSP Community Fixes 1.41.1, the cubes of 431 parts were handed back
  after a change, and the 31 parts it changes were made again. From 0.6.0 the expansions' files unpacked: KSP
  Community Fixes loads them from their packed files at every start (its ExpansionBundlePreload), and the main menu
  waits on that; Warm Start holds it back, the way KSP Community Fixes itself holds a patch back, while it hands its
  copies over. On Windows with both installed: the main menu after 18.1 to 18.4 s, against 26.3 to 27.1 before
  (and 17.4 to 17.7 with Warm Start alone). It needs the Harmony mod, which KSP Community Fixes needs anyway.

## Where it works

| System | |
| --- | --- |
| Mac | Made and measured here (Apple silicon, the game under Rosetta, OpenGL, 2026-10-08): 55 s to the main menu as the game ships, 21 s with it. |
| Windows | Tried on Windows 11 (KSP 1.12.5, Direct3D 11, 2026-10-09), the game on an SSD: 47 s to the main menu with it switched off, 17 to 18.5 s with it; 18.3 s with the game started on OpenGL (`-force-glcore`). What 0.3.0 and 0.4.0 add ran there too (21 s to the main menu), and (2026-10-24) what 0.5.0 and 0.6.0 add: 17.4 to 17.7 s, 18.1 to 18.4 beside KSP Community Fixes 1.41.1. |
| Linux | **Never run.** It is plain C# with nothing of one system's in it. |

More: [how it works, what was measured and what was tried](How-it-works).
