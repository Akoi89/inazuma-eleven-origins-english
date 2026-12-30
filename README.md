# Inazuma Eleven Origins, English version (DS)

An English version of [Inazuma Eleven Origins](https://www.youtube.com/watch?v=XAYj8OjURhI), the Spanish fan-made game that AdriSylver and their team built on the first Inazuma Eleven for DS. It has its own story over ten chapters, with new players, teams and special moves. The game is theirs. With AdriSylver's permission, this one patch contains their mod, already in English.

### [⬇ Download version 1.0](https://github.com/Akoi89/inazuma-eleven-origins-english/releases/latest)

You need your own copy of the **English** Inazuma Eleven for DS. It's one patch, and the [steps](#install) are below.

<p>
<img src="images/title.png" width="200" alt="The Inazuma Eleven Origins title screen with New Game on the lower screen">
<img src="images/match.png" width="200" alt="A match between Raimon and Caribbean, with God Hand written in English as the keeper uses the move">
<img src="images/moves.png" width="200" alt="David Evans's special moves page, with God Hand described in English">
<img src="images/shop.png" width="200" alt="The sports shop, with boots, gloves and kits listed in English">
</p>

| Spanish version | English version |
|---|---|
| <img src="images/line-es.png" width="256" alt="A line of the first conversation in Spanish"> | <img src="images/line-en.png" width="256" alt="The same line in English"> |
| <img src="images/moves-es.png" width="256" alt="The special moves page in Spanish"> | <img src="images/moves-en.png" width="256" alt="The same special moves page in English"> |

## What you get

- **The story in English.** All ten chapters, the side scenes, and what players say during matches.
- **Menus and descriptions.** Items, special moves, player profiles and objectives.
- **A few corrections.** Four special move manuals named the wrong move in the Spanish version, and some old names from the original game were still around. [The details are here](DETAILS.md#things-i-corrected).
- **The pictures too.** Chapter titles, shop signs, team names and button labels.
- **The names you know.** Characters, moves and places from the first game use their official English names. New ones are written to match.
- **English voices,** for the clips the mod keeps from the original game. The [story cutscenes are silent](#what-to-expect), as in the mod.

The [release notes](RELEASE_NOTES.md) sum up this version, and the [details page](DETAILS.md) says exactly what was changed.

## What you need

- A full `.nds` dump (268,435,456 bytes, not trimmed to save space) of the **English** version of the first Inazuma Eleven for DS, the one sold in Europe, from your own cartridge. The Spanish cartridge and the 3DS eShop version won't work with this patch. If yours is in a zip, extract it first.
- `Inazuma-Eleven-Origins-English-v1.0.xdelta` from the [latest release](https://github.com/Akoi89/inazuma-eleven-origins-english/releases/latest), about 22.5 MB.
- A computer with a web browser. [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) applies the patch, and there's nothing to install.
- About 600 MB of free space while you patch.
- A DS flashcart, or an emulator such as melonDS, to play it on.

You don't need to download the Spanish version of the mod, because the mod is already in this patch. If you'd like to play Origins in Spanish, get it from [AdriSylver's video](https://www.youtube.com/watch?v=XAYj8OjURhI).

## Install

1. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) and choose your English game as the **ROM file**. Look at the CRC32 it shows. It should be `c18c1468` or `e2b56897`.
2. Choose `Inazuma-Eleven-Origins-English-v1.0.xdelta` as the **Patch file**, press **Apply patch** and save the new file. It usually lands in your Downloads folder. Rename it to `origins-english.nds`. If your computer hides file endings like `.nds`, leave the ending out when you rename it.
3. Reload the page and choose `origins-english.nds` as the **ROM file**. If its CRC32 is `11eb13b0`, it worked.
4. Copy it to your flashcart, or open it in your emulator.

If you'd rather use xdelta on your own computer for step 2, download [xdelta3](https://github.com/jmacd/xdelta-gpl/releases). On Windows, extract the zip and rename the program inside to `xdelta3.exe`. Rename your game to `inazuma-english.nds`. If file endings are hidden, leave out `.exe` and `.nds` here too. Put both in one folder with the patch, open that folder, click its address bar, type `powershell` and press Enter. Then run this:

```
.\xdelta3 -d -s "inazuma-english.nds" "Inazuma-Eleven-Origins-English-v1.0.xdelta" "origins-english.nds"
```

Then check the result as in step 3. On Mac or Linux, open a terminal in the folder instead. Replace `.\xdelta3` with `xdelta3` if it's installed, or with `./xdelta3` if the program is in the folder.

## If something goes wrong

- **The first CRC32 is something else.** The dump is a different version of the game, or it was trimmed or already patched. Start again from a clean dump of the English cartridge.
- **The patch is refused, or the last CRC32 is wrong.** Check that you picked the English game and not the Spanish one. If you did, download the patch again.
- **The page runs out of memory.** The game is 256 MB, so close other tabs or use a computer, not a phone. You can also use the xdelta command above instead.

## What to expect

- The opening song is sung in Spanish, as in the mod, with English subtitles.
- The story cutscenes that had voices in the original game are silent. The mod is like that too.
- A few Japanese signs in the background are still there, and some team crests have Japanese letters on them. The signs are the same in the official English game. The opening video also shows a Japanese move name for a moment.
- The drinks shop's sign also keeps its Spanish name, "Almacén".
- The list of tactics in the team menu is empty, and a few long names are cut short during battles. The Spanish version does the same.
- I haven't tried a save from the Spanish version, so please start a new game.

## Testing and reports

- **On a real console:** on my original 3DS with a DS Pico flashcart, I've played the first battle of version 1.0, and everything looked and sounded right. Saving and loading worked too. I also played a match on an earlier test version, with no crashes, and only some lines, names, item descriptions and two pictures have changed since.
- **On the melonDS emulator:** on version 1.0 I checked a won battle and a match up to half time. The start of the game, saving and loading were checked just before the last two pictures were fixed. The start of every chapter, a full match, shops, scouting and the main menus were checked on earlier test versions.
- **Not tested yet:** the whole game from start to finish, the ending in normal play, wireless features, a DS or DS Lite, and other flashcarts.
- **The patch:** both forms of the English dump in the table below give the same finished file with xdelta. I also made version 1.0 in Rom Patcher JS, from dump type 1, and the result was identical.

[TESTING.md](TESTING.md) has the details.

Found a mistake, Spanish text or something that doesn't fit? [Open an issue](https://github.com/Akoi89/inazuma-eleven-origins-english/issues) and say where in the game it was. A photo or screenshot helps.

## File sizes and hashes

Every game file here is 268,435,456 bytes.

| File | CRC32 | SHA-256 |
|---|---|---|
| English game, dump type 1 | `c18c1468` | d838f2d2744bdc50c52b4e2f639b28ad1064a11d5a0a8da9dff8e4087b89c57c |
| English game, dump type 2 | `e2b56897` | 333ef7602d4ca99dffd9e37ea9812cfeb3475ffcf763ce4991a0e547cc495abc |
| **English Origins 1.0** | `11eb13b0` | 5c19e1c17a71069eddbd32fa115d5a59ee043df60c281a105c3de3fd2db3283a |

The two dumps only differ in a small area the game doesn't use, so either one is fine. The patch is 23,611,703 bytes, SHA-256 `91cc865e1f8c6fcb7dc21d2d2e85555a9a1e143f452f1df35b97892843e205ce`.

## All the documents

- [RELEASE_NOTES.md](RELEASE_NOTES.md): what's in this version
- [TESTING.md](TESTING.md): what's been tested and what hasn't
- [DETAILS.md](DETAILS.md): what was changed, the new move names, what isn't in English and how it was made. It has no story spoilers.

## Credits

**Inazuma Eleven Origins** is by AdriSylver (project leader) and their team. These are the names in the game's staff roll. AdriSylver worked on most of these parts too.

- Story: Keitaro
- Maps: AndresCup, Cyber
- Kits: AndresCup, v1n1
- Special moves: Migueleven, v1n1
- Artwork: Daniel, JimenaTwins
- 3D models: Alex 2103, AtsuyaFroste, Mika, Njord Froste, Omega, Tukaman
- Sprites: Cyber, InaDark, Mr.Golden, Raypol, Sxnc
- Opening and cutscenes: InaDark, TAMER
- Modding support: AndresCup, Migueleven, Prince
- Testing: Gaman, Raypol, Sagee

Thank you to the whole team for making it, and to AdriSylver for letting me publish this as a single patch that includes the mod.

**English version** by Akoi89. Where the mod keeps a line, name or voice from the first game, I used the official English release.

The tooling was written with LLM assistance (Claude, through Claude Code). Claude translated the mod's new text from Spanish, using the official English wording where it existed. Gemini and Codex reviewed the text. I'm fluent in Spanish, and I corrected some lines myself. The words in the pictures were redrawn with scripts to match the mod's own lettering. I directed the work and decided what went in.

## Legal

This is a free fan project. It isn't connected to LEVEL-5 or Nintendo, and the patch doesn't work without your own copy of the game. Please don't sell it or share a patched game.
