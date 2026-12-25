# Rayo & Chispa: World Dance Tour

A homebrew dancing game for the Super Nintendo Entertainment System, for one or
two players, by **Edwin RodMen**.

<img src="world-dance-tour-box-front.png" width="560" alt="Rayo and Chispa: World Dance Tour, box front">

Rayo and Chispa tour the world in a painted bus and put on a show in nine
cities, each with its own dance, outfits and original song. Arrows fall in time
with the music. Hit them on the beat, get the crowd going wild, and collect a
sticker for the bus in every city. When all nine are on it, there is one last
giant concert.

|  |  |  |
|---|---|---|
| ![Title](media/01-title.png) | ![World map](media/02-map.png) | ![Limerick](media/03-limerick.png) |
| ![Zaporizhzhia](media/04-zaporizhzhia.png) | ![Buenos Aires](media/05-buenos-aires.png) | ![Fort Worth](media/06-fort-worth.png) |
| ![Joensuu](media/07-joensuu.png) | ![Seoul](media/08-seoul.png) | ![San Juan](media/09-san-juan.png) |
| ![Santiago, D.R.](media/10-santiago.png) | ![New York](media/11-new-york.png) | ![The tour bus with all nine stickers](media/12-tour-bus.png) |

*The title, the map, the nine cities in the order of the list below, and the
bus with all its stickers.*

## The tour

| City | Dance |
|---|---|
| Limerick | Irish step dance |
| Zaporizhzhia | Hopak |
| Buenos Aires | Tango |
| Fort Worth | Texas two-step |
| Joensuu | Heavy metal, with a surprise in the middle |
| Seoul | K-pop |
| San Juan | Reggaeton |
| Santiago, D.R. | Merengue |
| New York | Salsa |

Every city is open from the start, so go wherever you like first.

## How to play

1. Choose one or two players, pick **Rayo** or **Chispa**, and choose a level.
   If you play alone, the game dances the other part.
2. Drive the bus to a city on the map and press **Start**.
3. Arrows fall down your side of the screen. Press the same direction when an
   arrow reaches its mark at the bottom.
4. **PERFECT** scores most, **GOOD** a little less. 20 hits in a row score
   double, 50 in a row score triple.
5. A miss makes your dancer stumble and cools the crowd. It never stops the
   song: everybody dances to the end, and every finished song earns that city's
   sticker.

Each player gets their own score and up to five stars. Two players share the
crowd, so dance well together and it goes **WILD!**

### Levels

| Level | What to expect |
|---|---|
| **Easy** | Slow arrows, one at a time, on the beat. Forgiving timing |
| **Medium** | Faster, with some arrows between the beats |
| **Hard** | Much faster, with pairs and quick runs. Pressing when there is no arrow costs you. For veterans |

All four arrows are used on every level. With two players, each picks their own
level, so a beginner and an expert can share a show.

## Controls

### During a song

Use the D-pad, the four buttons on the right, or both. What counts is the
**position** of the button, so this works on any controller, whatever letters
are printed on it.

| Arrow | D-pad | Button on the right | On a Super NES controller |
|---|---|---|---|
| Left | Left | the left one | **Y** |
| Down | Down | the bottom one | **B** |
| Up | Up | the top one | **X** |
| Right | Right | the right one | **A** |

**Start** pauses. From there you can continue, restart the song or leave.

### Everywhere else

| Input | Action |
|---|---|
| **D-pad** | Move through menus, drive the bus on the map |
| **Start** or any of the four right-hand buttons | Choose, go on |
| **Select** | On the title: the credits. On the map: back to the title (it asks first) |

## If the arrows feel early or late

Many televisions show the picture a little late, and wireless speakers can delay
the sound. Choose **TV TIMING** in the menu and tap any of the four right-hand
buttons along with the drum, eight times. The game works out the difference and
remembers it. **Left** and **Right** change it by hand.

## Play it

Download [`world-dance-tour.sfc`](https://github.com/VibezZzCoder/World-Dance-Tour-SNES/releases/latest/download/world-dance-tour.sfc). It is an ordinary headerless NTSC Super NES
ROM: 4 MB, LoROM, with 2 KB of battery-backed save memory and no enhancement
chip.

- **Emulator on a computer:** open the file in a Super NES emulator.
- **Delta on iPhone or iPad:** save the file in the Files app, then add it as a
  game in Delta. There is nothing to patch. The arrows come quickly, so a
  Bluetooth controller is nicer than the buttons on the glass.
- **Super NES Classic Edition (SNES Mini):** add the ROM with your usual
  homebrew tool, and set it to two players so the second controller works.
- **Flash cartridge:** copy the file to the card. The cartridge must support
  4 MB games.

Two pictures of the cover are ready for your game library:
[one for Delta](media/cover-delta.png) and
[a small one for the SNES Mini](media/cover-snes-mini.png).

### Saving

The game saves by itself after every finished song: your stickers, your stars and
the best score for each city and level. The TV timing is saved when you leave
its screen. This is a battery save, so it is still there after you close the
emulator or switch the console off.

## Verify your download

```sh
shasum -a 256 -c SHA256SUMS.txt
```

Run it from inside this folder. Every file should report `OK`.

## What is in this package

| File | |
|---|---|
| [`world-dance-tour.sfc`](https://github.com/VibezZzCoder/World-Dance-Tour-SNES/releases/latest/download/world-dance-tour.sfc) | The game |
| `world-dance-tour-box-front.png` | Box front |
| `media/` | Screenshots from the game, and the two small covers |
| `SHA256SUMS.txt` | Checksums for every file |
| `LICENSE` | CC BY-NC-ND 4.0, in full |
| `PERMISSIONS.md` | Extra permissions the author grants on top of it |
| `NOTICE.md` | Authorship, provenance and non-affiliation |
| `THIRD_PARTY_NOTICES.txt` | PVSnesLib, SNESMod, Titan One, Anton and Natural Earth |

## Tested on

The author plays the game on a **Super NES Classic Mini** and in **Delta** on an
iPhone: it runs smoothly on both, with no slowdowns and no sound problems.
Earlier versions were also played in **ares** on a Mac.

Automated tests played every song from start to finish with this exact file in
**Mesen**, **ares** and **Snes9x**, the emulator inside Delta. Original Super NES
hardware, flash cartridges and PAL consoles have not been tried.

## Licence

Released under
**[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/)**: keep
it, play it, and share the whole package for free with credit. Do not sell it,
and do not publish a modified version.

`PERMISSIONS.md` allows more than the licence alone. Getting the ROM onto your
own console or emulator by whatever patching or repacking that takes, sharing
the package for free, and streaming or monetising *video* of the game are all
fine. Full terms are in `LICENSE`, and `NOTICE.md` says plainly which parts are
and are not the author's own work.

An independent, unofficial homebrew project, not affiliated with or endorsed by
Nintendo. "Super Nintendo Entertainment System", "Super NES" and "SNES" are
Nintendo's trademarks, used only to name the hardware this game runs on.

---

**Edwin RodMen** · [erodmen.com](https://erodmen.com) ·
[GitHub](https://github.com/VibezZzCoder/World-Dance-Tour-SNES) ·
[@edwin_rodmen](https://www.instagram.com/edwin_rodmen/)
