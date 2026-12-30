# Testing

What has been checked on version 1.0 and what hasn't. Install steps are in the [README](README.md#install).

## Finished

- **On a real console:** on my original 3DS with a DS Pico flashcart, I've played the first battle of version 1.0, and everything looked and sounded right. Saving and loading worked too. I also played a match on an earlier test version, with no crashes and nothing odd. Since then, only some lines, names, item descriptions and two pictures have changed.
- **Version 1.0 on the melonDS emulator:**
  - a new game from the title screen: the opening, the first scene, walking around, saving, and loading that save again
  - the Rival Teams pages in the Player Binder
  - a won battle with its results, and a match up to half time
  - For the Player Binder and the matches I jumped to that point in the story. The new game was run just before the last two pictures were fixed, and the Rival Teams pages just before the last of those two.
- **Earlier test versions, also in melonDS:**
  - the opening talk of chapters 2 to 10, box by box, with no Spanish, cut-off text or freezes
  - a full 11-a-side match, with the half time and full time results
  - shops, saving, loading, scouting, recruiting, formation, trading moves, the Player Binder, the Football Blog and the Wi-Fi setup
  - I opened many of these screens and scenes directly, instead of playing up to them.
- **The files:** the finished game was taken apart again and compared with the Spanish version. A search through all the text found no Spanish left, and only the planned files differ.
- **The patch:** both forms of the English dump give the same finished file with xdelta, and that file matches the hash in the [README](README.md#file-sizes-and-hashes). I also made version 1.0 in Rom Patcher JS, from dump type 1, and the result was identical.

## Not finished

- Nobody has played the English version from start to finish yet.
- The ending and staff roll haven't been seen in normal play. I looked at their pictures and opened the staff roll on its own.
- Wireless play and trading need two consoles, so they haven't been tried.
- It hasn't been run on a DS or DS Lite, or with a flashcart other than the DS Pico.
- Most of the large move names have only been checked as pictures, not in a match.
- I haven't tried a save from the Spanish version, so please start a new game.

## Reports

If something looks wrong, [open an issue](https://github.com/Akoi89/inazuma-eleven-origins-english/issues) and say where in the game it was. A photo or screenshot helps most. You don't need to check whether I know already.

These are the most useful ones:

- a crash or a freeze, with the chapter and what you did just before
- Spanish text that's still there, or a line that doesn't make sense
- text that runs out of its box or gets cut off
- a sentence that sounds wrong, if you know the Spanish version
