# Details

Where the English text came from, what was corrected and what's still in Spanish or Japanese. This page names some of the mod's special moves, but nothing from the story.

- [Translation](#translation)
  - [Text](#text)
  - [Graphics and lettering](#graphics-and-lettering)
  - [Voices and the song](#voices-and-the-song)
  - [Corrections](#corrections)
- [New move names](#new-move-names)
- [Remaining Spanish and Japanese text](#remaining-spanish-and-japanese-text)
- [How the patch is built](#how-the-patch-is-built)

## <a name="what-was-done"></a>Translation

### <a name="the-text"></a>Text

The mod's own writing is newly translated from Spanish: about 3,400 lines of story over ten chapters, 130 lines in side scenes, 500 match lines and 361 player profiles, plus the objectives, new items and new moves.

Anything the mod keeps from the first game uses the official English version, sold in Europe. That covers old lines, nearly all the menus, characters, places, items and most special moves. Where a move or a nickname comes from a later game, I used the official English from that game when I could find it.

The wording is British, as in the official game: "football", "club room" and "Mr" without a full stop.

The hero is David, as in the mod. The original game's captain is Mark, and the lines the mod reuses from it call him David here.

### <a name="pictures-and-lettering"></a>Graphics and lettering

Words that are part of an image had to be redrawn: the chapter titles, notices, shop signs, team names, button labels, the newspaper, the staff roll and the large move names that fill the screen in a match. 244 of those move names were redrawn in the mod's own jagged style.

### Voices and the song

The voices the mod keeps from the original game are the official English ones here. The opening song is the mod's Spanish version with English subtitles. The story cutscenes that had voices in the original are silent in the mod, so they're silent here too.

### <a name="things-i-corrected"></a>Corrections

- Corrected four manuals. In the Spanish version, the manuals for Fire Tornado, Dynamite Shot, Phantom Shot and Phantom Cyclone each name a different move from the one they're linked to. The names and descriptions match the moves here.
- Corrected one item description that still used a move's old name.
- Replaced names left over from the original game in some of the "is going with you" messages, the connections screen, the player search, a list of schools and the descriptions of four formations. They now use the mod's own names.
- Translated some lines from the Spanish where the official English no longer fitted. In some match lines, side scenes and boots, it mentioned the old teams or characters, or joked about farms, cats or robots, and the Spanish doesn't.

Matches, stats, prices and maps are unchanged from the mod.

## <a name="move-names-made-for-this-version"></a>New move names

These 39 moves are new in the mod, and I didn't find an official English name for them. If you know one, or have a better idea, [open an issue](https://github.com/Akoi89/inazuma-eleven-origins-english/issues).

| Spanish | English | | Spanish | English |
|---|---|---|---|---|
| Reactor nuclear | Nuclear Reactor | | Disparo colorido | Colourful Shot |
| Tornado tropical | Tropical Tornado | | Furia dragón | Dragon Fury |
| Torbellino fantasma | Phantom Cyclone | | Flecha infernal | Infernal Arrow |
| Burbuja venenosa | Venom Bubble | | Paso de las sombras | Shadow Step |
| Golpes de boxeo | Boxing Combo | | Corriente marítima | Ocean Current |
| El Everest | Everest | | Danza afilada | Blade Dance |
| Misil humano | Human Missile | | Agujero binario | Binary Hole |
| Dardo pasional | Dart of Passion | | Fuerza divina | Divine Force |
| Impulso de soga | Rope Swing | | Carga eléctrica | Electric Charge |
| Dragón explosivo | Explosive Dragon | | Brecha maligna | Evil Rift |
| Bola de nieve | Snowball | | Bola selvática | Jungle Ball |
| Lava cortante | Lava Slash | | Trampa de osos | Bear Trap |
| Tormenta oscura | Dark Storm | | Atracción magnética | Magnetic Pull |
| Esfera rocosa | Rock Sphere | | Protección helada | Ice Guard |
| Remate hoja | Leaf Shot | | Divinidad eterna | Eternal Divinity |
| Pingüino emperador | Emperor Penguin | | Pingüinos duales | Twin Penguins |
| El Apocalipsis | Apocalypse | | Poder cósmico | Cosmic Power |
| Onda vital | Kamehameha | | La perdición | Doom |
| Disparo Inazuma | Inazuma Shot | | Llamas negras | Black Flames |
| Campo amoroso | Field of Love | | | |

## <a name="not-in-english-or-a-little-odd"></a>Remaining Spanish and Japanese text

- The opening song is sung in Spanish, with English subtitles.
- A few Japanese signs in the streets are still there, the same as in the official English game. Some team crests have Japanese text on them too, and the opening video briefly shows a Japanese move name.
- "Almacén" stays on one shop sign, because it's the shop's name in the mod. The sign says DRINKS SHOP underneath.

The list of tactics in the team menu is empty, and a few long names are cut short during battles. Both are the same in the Spanish version.

## <a name="how-it-was-made"></a>How the patch is built

Scripts extract the text and graphics from the mod, insert the English and build the game again. The build stops if a line doesn't fit its box, if a line is missing, or if anything reads back differently from what was put in. After each build I compared it with the Spanish version, file by file, to be sure that only the planned parts had changed.

The translation was made with AI help, and the [credits](README.md#ai-assistance) say how.
