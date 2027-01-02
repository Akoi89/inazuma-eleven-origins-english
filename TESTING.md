# Testing

What has been checked on version 1.0 and what hasn't. Installation steps are in the [README](README.md#installation).

## <a name="finished"></a>Tested

### Original 3DS with a DS Pico flashcart

- I played the first battle in version 1.0. Everything looked and sounded right, and saving and loading worked.
- On an earlier test version, I played a match with no crashes and nothing odd. Since then, only some lines, names, item descriptions and two graphics have changed.

### <a name="version-10-in-the-melonds-emulator"></a>Version 1.0 and the last test builds in melonDS

- A new game from the title screen: the opening, the first scene, walking around, saving, and loading that save again
- The Rival Teams pages in the Player Binder
- A battle through to the results screen, and a match up to half time

For the Player Binder and the matches I jumped to that point in the story. The new game was run just before the last two graphics were corrected, and the Rival Teams pages just before the last of those two.

### Earlier test versions in melonDS

- The opening dialogue of chapters 2 to 10, box by box, with no Spanish, cut-off text or freezes
- A full 11-a-side match, with the half time and full time results
- Shops, saving, loading, scouting, recruiting, formation, trading moves, the Player Binder, the Football Blog and the Wi-Fi setup

I opened many of these screens and scenes directly, instead of playing up to them.

### Files and patch

- I took the finished game apart again and compared it with the Spanish version. A search through all the text found no Spanish left, and only the planned files differ.
- Both English dumps give the same finished file with xdelta3, and that file matches the hash in the [README](README.md#file-sizes-and-hashes).
- I also made version 1.0 in Rom Patcher JS, from dump type 1, and the result was identical.

## <a name="not-finished"></a>Not tested

- I haven't played the translation from start to finish yet.
- The ending and staff roll haven't been seen in normal play. I looked at their graphics and opened the staff roll on its own.
- Wireless play and trading need two consoles, so they haven't been tried.
- It hasn't been run on a DS or DS Lite, or with a flashcart other than the DS Pico.
- Most of the large move names have only been checked as image files, not in a match.
- I haven't tried a save from the Spanish version, so start a new game.

## Reports

If something looks wrong, [open an issue](https://github.com/Akoi89/inazuma-eleven-origins-english/issues) and say where in the game it was. A photo or screenshot helps most.

These are the most useful reports:

- A crash or a freeze, with the chapter and what you did just before
- Leftover Spanish text, or a line that doesn't make sense
- Text that runs out of its box or gets cut off
- A sentence that sounds wrong, if you know the Spanish version
