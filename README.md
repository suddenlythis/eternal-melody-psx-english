# Eternal Melody (PS1) English translation v1.0

An unofficial fan translation patch for **Eternal Melody** (Eternal Melody / エターナルメロディ).
It contains only the changes to the game's files, not the game. You need your own copy of
**Eternal Melody (Japan)** (SLPS-00584), the Redump version.

Eternal Melody is an adventure game from Starlight Marry, published by MediaWorks in Japan in 1996 for the PlayStation. A young man from today's Japan wakes up in a fantasy world and gathers a party of three girls to race two rival teams for the five Mystic Treasures. The story is told in voiced scenes with a comic touch, the weeks are planned on a schedule, and the treasure hunts are board games with a roulette, traps and fights. This release has the full game in English.

A young man of today's Japan, named by the player, is nearly flattened by falling steel beams and wakes up on top of the fairy Filly in another world. The bard Roxane tells him that the Mystic Treasures grant one wish to whoever brings them together. So he gathers three companions out of nine girls and sets out to find the five treasures before two rival parties do: the self-styled villain Kyle, who wants to revive the Great Demon King, and the runaway princess Lemit with her maid Iris. Each girl has her own chain of events, her own confession and her own endings.

**[Download the patch (v1.0)](https://github.com/suddenlythis/eternal-melody-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The title screen, with the English credit on the copyright line.">
</p>

## Progress

Version 1.0: the whole game in English, from the 488 event scripts and the endings to the menus, the board game, the profiles, the opening credits and the staff roll.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional English font with a one-pixel shadow, two letters per character code, so a text box holds three lines of about 50 letters |
| Story | Done | All 488 event scripts, every route, the confessions and the endings |
| Menus and system text | Done | The planner, help, jobs, battles, the board game, towns, spells, options, save and load, memory card messages |
| Profiles and sheets | Done | Character profiles, the pay slip and the status sheets, drawn cell by cell |
| Pictures with text | Done | Name entry signs, the system screen, status labels, the Filly Team logo and the staff roll |
| Opening movie | Done | The 14 voice credits redrawn in English in the movie frames |
| Tested on | DuckStation | |

## About the game

| | |
|---|---|
| Released | 22 November 1996, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | MediaWorks |
| Developer | Starlight Marry |
| Platform | PS1 |
| Product code | SLPS-00584 |

It was never released outside Japan.

A young man of today's Japan, named by the player, is nearly flattened by falling steel beams and wakes up on top of the fairy Filly in another world. The bard Roxane tells him that the Mystic Treasures grant one wish to whoever brings them together. So he gathers three companions out of nine girls and sets out to find the five treasures before two rival parties do: the self-styled villain Kyle, who wants to revive the Great Demon King, and the runaway princess Lemit with her maid Iris. Each girl has her own chain of events, her own confession and her own endings.

## Screenshots

| | |
|---|---|
| ![Name entry, in English letters.](screenshots/02_name_entry.png) | ![Setting the hero's abilities before the adventure.](screenshots/03_abilities.png) |
| ![The first line of the game, on the way home from school.](screenshots/04_first_line.png) | ![The fairy Filly, the hero's guide and sharpest critic.](screenshots/05_filly.png) |
| ![Meeting a girl in the town of Parlia.](screenshots/06_town_meeting.png) | ![Lemit, the runaway princess, has strong opinions.](screenshots/07_lemit.png) |
| ![Choosing the companions for the party.](screenshots/08_party_select.png) | ![The planner, where the party's week is scheduled.](screenshots/09_planner.png) |
| ![The status screen and the party's mood.](screenshots/10_status.png) | ![The system screen.](screenshots/11_system.png) |
| ![The load screen, with a save.](screenshots/12_load.png) |   |

## How to patch

Short version: patch your `Eternal Melody (Japan) (Track 1).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images. Only Track 1 is patched. Put Eternal Melody (English).cue from the zip next to the patched file and your untouched Tracks 2, 3 and 4, named as the cue names them, and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- The script keeps the tone of the original, a comic fantasy with real feeling under the jokes. Every character keeps a voice of their own.
- The voice acting is kept. The English follows what the actors say, line by line.
- There are no Japanese honorifics. The relationships are carried by the wording instead.
- Names follow the game's own spellings where it gives them, such as Filly, Roxane and Kyle Ishvarn. The rest use plain readings.
- Staff and cast names in the staff roll are romanised from kanji. The game gives no readings, so some may differ from how the person writes them.

## What is in English

- All 488 event scripts, 14,454 lines and choices, every route and every ending.
- Menus, help, jobs, battles, the board game, the names of towns and spells.
- Memory card and system messages.
- Character profiles, the pay slip and the status sheets.
- Name entry in English letters, 8 for the player and 12 for the party.
- Name entry signs, the system screen, status labels and the Filly Team logo.
- The voice credits in the opening movie and the staff roll.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- A proportional English font sits in the unused kanji part of the game's font file, with code that draws two letters per character code.
- The English script is larger than the Japanese one, so it was moved to the end of the data track. Track 1 is a little longer than the original.
- The katakana reading under the title logo was removed, on the title screen and in the opening movie.
- The pictures with text listed above were redrawn in English in the style of the original.
- The title screen has the English credit on the copyright line, to the right of the copyright.

## Not translated

- The voices. The spoken lines stay in Japanese, with the English in the text window.
- Shop curtains and scrolls that are part of a background picture.
- The small speech bubble next to the microphone icon while a line is spoken, which is part of the icon.
- The opening and ending songs, which have no subtitles, as in the original.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-24 | First release. The whole game in English. |

---

This is an unofficial, non-commercial fan work. Eternal Melody and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
