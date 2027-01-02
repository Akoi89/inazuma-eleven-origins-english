# Inazuma Eleven Origins - English Patch

Inazuma Eleven Origins is a Spanish fan-made game by AdriSylver and their team, built on the first Inazuma Eleven for Nintendo DS. It follows a young David Evans, a legendary goalkeeper in that game's history, through its own ten-chapter story with new players, teams and special moves.

This patch contains the whole mod with its English translation, and is published with AdriSylver's permission.

**You need the English version of Inazuma Eleven for DS,** the one sold in Europe. The Spanish cartridge and the 3DS eShop version won't work with this patch.

<a name="inazuma-eleven-origins-english-version-ds"></a><a name="-download-version-10"></a>**[Download v1.0](https://github.com/Akoi89/inazuma-eleven-origins-english/releases/latest)** | [Installation](#installation) | [Changelog](RELEASE_NOTES.md) | [Report a bug](https://github.com/Akoi89/inazuma-eleven-origins-english/issues)

**Original game:** [AdriSylver's video of Inazuma Eleven Origins](https://www.youtube.com/watch?v=XAYj8OjURhI), which also links to the Spanish version.

<p>
<img src="images/title.png" width="200" alt="The Inazuma Eleven Origins title screen with New Game on the lower screen">
<img src="images/match.png" width="200" alt="A match between Raimon and Caribbean, with God Hand written in English as the keeper uses the move">
<img src="images/moves.png" width="200" alt="David Evans's special moves page, with God Hand described in English">
<img src="images/shop.png" width="200" alt="The sports shop, with boots, gloves and kits listed in English">
</p>

## The game

David has just moved to Inazuma Town, and nobody at his new school, Raimon Junior High, wants to play football. Then the school threatens to close the students' club room unless a proper club uses it. David wants to make it a football club, and sets out to find enough players for a team.

AdriSylver and their team made:

- An original story over ten chapters, with its own side scenes and objectives
- New characters to play with and against
- New rival teams, such as Caribbean
- New special moves such as Tropical Tornado, Rope Swing and Kamehameha, plus a few from later games in the series
- Maps, kits, artwork, sprites and 3D models
- An opening video with its own song

## <a name="what-you-get"></a>English translation

| Spanish version | English version |
|---|---|
| <img src="images/line-es.png" width="256" alt="A line of the first conversation in Spanish"> | <img src="images/line-en.png" width="256" alt="The same line in English"> |
| <img src="images/moves-es.png" width="256" alt="The special moves page in Spanish"> | <img src="images/moves-en.png" width="256" alt="The same special moves page in English"> |

- Translated all ten chapters, the side scenes and the match dialogue.
- Translated the menus, items, special moves, player profiles and objectives.
- Redrew the chapter titles, shop signs, team names and button labels in English. The 244 large move names shown in matches were redrawn in the mod's own jagged style.
- Used the official English names for characters, moves and places from the first game, and its official dialogue where the mod keeps it and it still fits the story. New names and lines are in British English, like the official version.
- Used the official English voices for the clips the mod keeps from the original game, and added English subtitles to the opening song.
- Corrected four special move manuals. In the Spanish version, the names of the Fire Tornado and Dynamite Shot manuals are swapped, and so are those of Phantom Shot and Phantom Cyclone.
- Replaced some names left over from the original game with the mod's own. [DETAILS.md](DETAILS.md#corrections) lists the corrections.

Matches, stats, prices and maps are unchanged from the Spanish version. [DETAILS.md](DETAILS.md) also has the full list of new move names in Spanish and English.

## <a name="what-you-need"></a>Requirements

- A full `.nds` dump (268,435,456 bytes, not trimmed) of the **English** version of the first Inazuma Eleven for DS (game code YEEP), from your own European cartridge. If yours is in a zip, extract it first.
- `Inazuma-Eleven-Origins-English-v1.0.xdelta` from the [latest release](https://github.com/Akoi89/inazuma-eleven-origins-english/releases/latest), about 22.5 MB.
- A desktop or laptop computer with a web browser. [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) applies the patch without installing anything.
- About 600 MB of free space while you patch.
- A DS flashcart, or an emulator such as melonDS.

You don't need to download the Spanish version of the mod first.

## <a name="install"></a>Installation

1. Open [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) and choose your English game as the **ROM file**. The CRC32 it shows should be `c18c1468` or `e2b56897`. If it isn't, stop and see [Troubleshooting](#troubleshooting).
2. Choose `Inazuma-Eleven-Origins-English-v1.0.xdelta` as the **Patch file**, press **Apply patch** and save the new file. It usually lands in your Downloads folder. Rename it to `origins-english.nds`, or just `origins-english` if your computer hides file extensions like `.nds`. Keep your original game file.
3. Reload the page and choose `origins-english.nds` as the **ROM file**. If its CRC32 is `11eb13b0`, the patch worked. If not, see [Troubleshooting](#troubleshooting).
4. Copy it to your flashcart, or open it in your emulator. Start a new game, because I haven't tried a save from the Spanish version.

<details>
<summary>Patching with xdelta3 instead</summary>

Check your game's CRC32 in step 1 above first, then do this instead of step 2.

1. Download [xdelta3](https://github.com/jmacd/xdelta-gpl/releases). On Windows, extract the zip and rename the program inside to `xdelta3.exe`, or just `xdelta3` if file extensions are hidden.
2. Rename your original English game to `inazuma-english.nds`, or just `inazuma-english` if file extensions are hidden.
3. Put the program, the game and the patch in one folder.
4. On Windows, open that folder in File Explorer, click the address bar, type `powershell` and press Enter. Then run:

```
.\xdelta3 -d -s "inazuma-english.nds" "Inazuma-Eleven-Origins-English-v1.0.xdelta" "origins-english.nds"
```

On Mac or Linux, open a terminal in the folder instead. Replace `.\xdelta3` with `xdelta3` if it's installed, or with `./xdelta3` if the program is in the folder.

Then check the CRC32 of `origins-english.nds` in Rom Patcher JS, as in step 3 of the main instructions.

</details>

## <a name="if-something-goes-wrong"></a>Troubleshooting

- If your original game's CRC32 matches neither value, the file is a different version of the game, or it was trimmed, damaged or already patched. Start again from a clean dump of the English cartridge.
- If the patcher shows an error or the finished game's CRC32 is wrong, check your original game's CRC32 again. If it matches one of the two values, download the patch again and reapply it to that file.
- If the page runs out of memory, close other tabs and try again, or use the xdelta3 command above. The game is 256 MB.

## <a name="what-to-expect"></a>Known issues

- Story cutscenes that had voices in the original game are silent, as in the Spanish version.
- The opening song is sung in Spanish, with English subtitles.
- The list of tactics in the team menu is empty, and a few long names are cut short during battles. The Spanish version does the same.
- The drinks shop's sign keeps its name from the mod, "Almacén", with DRINKS SHOP underneath.
- A few background signs are still in Japanese, as in the official English game.
- Some team crests have Japanese text on them, and the opening video briefly shows a Japanese move name.

## <a name="testing-and-reports"></a>Testing

- On my original 3DS with a DS Pico flashcart, I played the first battle in version 1.0. Everything looked and sounded right, and saving and loading worked. I also played a match on an earlier test version, with no crashes.
- In the melonDS emulator, I tested a battle and a match up to half time in version 1.0. On earlier test versions, I checked the start of the game, saving and loading, the start of every chapter, a full match, shops, scouting and the main menus.
- Both English dumps listed below give the same finished file with xdelta3. Rom Patcher JS gave an identical file from dump type 1.

I haven't played the translation from start to finish yet. The ending in normal play, wireless features, a DS or DS Lite and other flashcarts are also untested. [TESTING.md](TESTING.md) has the details.

If you find a mistake, leftover Spanish or text that doesn't fit, [open an issue](https://github.com/Akoi89/inazuma-eleven-origins-english/issues) and say where in the game it was. A photo or screenshot helps.

## File sizes and hashes

Every game file here is 268,435,456 bytes.

| File | CRC32 | SHA-256 |
|---|---|---|
| English game, dump type 1 | `c18c1468` | d838f2d2744bdc50c52b4e2f639b28ad1064a11d5a0a8da9dff8e4087b89c57c |
| English game, dump type 2 | `e2b56897` | 333ef7602d4ca99dffd9e37ea9812cfeb3475ffcf763ce4991a0e547cc495abc |
| **English Origins 1.0** | `11eb13b0` | 5c19e1c17a71069eddbd32fa115d5a59ee043df60c281a105c3de3fd2db3283a |

The two dumps differ only in a small area the game doesn't use. The patch is 23,611,703 bytes, SHA-256 `91cc865e1f8c6fcb7dc21d2d2e85555a9a1e143f452f1df35b97892843e205ce`.

## <a name="all-the-documents"></a>Documentation

- [RELEASE_NOTES.md](RELEASE_NOTES.md): changelog
- [TESTING.md](TESTING.md): what's been tested and what hasn't
- [DETAILS.md](DETAILS.md): translation sources, corrections, the new move names and how the patch is built. It has no story spoilers.

## Credits

### Inazuma Eleven Origins

By AdriSylver (project leader) and their team. These are the names in the game's staff roll. AdriSylver worked on most of these areas too.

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

Thank you to the whole team for making it, and to AdriSylver for letting me publish the mod and the translation as a single patch.

### English version

By Akoi89. The names and voices the mod keeps from the first game come from the official English release, and so do its lines where they still fit the story.

### AI assistance

The tooling was written with LLM assistance (Claude, through Claude Code). Claude translated the mod's new text from Spanish, using the official English wording where it existed. Gemini and Codex reviewed the text. I'm fluent in Spanish, and I corrected some lines myself. The lettering in the graphics was redrawn with scripts to match the mod's own. I directed the work and decided which changes to include.

## Legal

This is a free fan project. It isn't connected to LEVEL-5 or Nintendo, and the patch doesn't work without your own copy of the game. Please don't sell it or share a patched game.
