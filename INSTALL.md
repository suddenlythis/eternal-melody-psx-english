# Installing Eternal Melody, the English translation (v1.0)

The download contains only the changes to the game's files, not the game. You need your own copy of
**Eternal Melody (Japan)** (SLPS-00584), the Redump version.

## What you need

- The Japanese game as in the Redump version. The file that gets patched must be exactly:

  | File | Size | SHA-1 |
  |---|---|---|
  | `Eternal Melody (Japan) (Track 1).bin` | 482,378,736 bytes | `f974eaec0acaed3714cac25b70c64dea4cf274df` |

  Your file may have another name. What matters is the size and the checksum. With any other file
  the patch refuses to apply.
- xdelta3, or a front end for it such as Delta Patcher or xdelta UI. Rom Patcher JS in a web browser also applies `.xdelta` files. The download does not include a patching program.
- A PlayStation emulator such as DuckStation, or a console that runs disc images. Only Track 1 is patched. Put Eternal Melody (English).cue from the zip next to the patched file and your untouched Tracks 2, 3 and 4, named as the cue names them, and open that cue.

## What is in the zip

| File | What it is |
|---|---|
| `EternalMelody-EN-v1.0.xdelta` | The patch |
| `Eternal Melody (English).cue` | Goes next to the patched file |
| `README.txt` | The release notes, with these steps |

## How to apply

### With Delta Patcher

1. Original file = your `Eternal Melody (Japan) (Track 1).bin`
2. XDelta patch = `EternalMelody-EN-v1.0.xdelta`
3. Tick "Backup original file" in the settings, then Apply patch.
4. Rename the patched file to `Eternal Melody (English) (Track 1).bin`.

### With the command line

```
xdelta3 -d -s "Eternal Melody (Japan) (Track 1).bin" "EternalMelody-EN-v1.0.xdelta" "Eternal Melody (English) (Track 1).bin"
```

To check the result, the patched file must be:

| File | Size | SHA-1 |
|---|---|---|
| `Eternal Melody (English) (Track 1).bin` | 485,212,896 bytes | `4bfdfdd14436f3675f3c9e39a81ee957bd384866` |

## After patching

- A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## Problems

- "The patch does not apply" or a checksum error: your file is not the Redump version, or it was already
  patched. Start again from an untouched copy.
- The game shows Japanese text after loading a save state: the state was made with the Japanese game.
  Boot the game fresh.

If something else goes wrong, open an issue on the project page and say which file you patched and what
happened.
