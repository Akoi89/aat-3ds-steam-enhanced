# Release Notes

This patch ports the character art, the repainted backgrounds and the evidence icons from Capcom's Steam release of the Ace Attorney Trilogy to the US 3DS version, and restores most of the animation frames the 3DS release cut. It is an xdelta patch for your own copy of the game, with an optional LayeredFS zip for Luma3DS. The dialogue, the music and your saves are unchanged.

## <a name="what-this-build-does"></a>Graphical changes

### Characters

Nearly every character's sprites are replaced with Capcom's redrawn versions from the PC trilogy, across all three games. They are scaled down to the 3DS's native resolution, so this isn't HD. The gain is cleaner outlines and the shading and colors of the redraw.

### Animation

The 3DS release dropped many of the in-between frames that the PC version has, such as the half-closed eye in the middle of a blink or the middle step of a gesture. Most of them are restored, so movement is less stiff. Sounds that play during an animation still land on the same moments as before.

### Backgrounds

Capcom repainted only some of the backgrounds for Steam, and I ported those: the courtroom views, the court lobby, the judge's bench, the sepia-toned courtroom shots and a few others. Where Steam tints an image while the game runs, I recreated the 3DS version's tint on the Steam painting, so those scenes keep their mood. Every other background stays exactly as it was.

### Evidence

The Court Record images and their small thumbnails use the Steam art wherever it looks clearly different from the 3DS copy. They are cleaner, and the colors are graded differently. In the first game, for example, the attorney's badge is gold instead of bronze. Icons that already matched were left alone.

### Captions and lettering

The 3DS stores some Court Record captions as images, and a handful were misspelled. I corrected those using the game's own letters. The lettering on some book-cover icons was redone from the 3DS cover's own pixels.

## Version history

### v1.0.3

- Repairs one character in the third game whose sprite was drawn in pieces, with eyes missing.
- Uses Steam art for the body in the face close-ups, so it matches the redrawn face.
- Uses Steam art for the small figures in the wide courtroom shot, the judge's gavel, all but one of the first game's lunch boxes, one background and two evidence icons.
- Repairs an arm, a fist and a coat that were cut off, the smeared sides of one courtroom image, images that stopped short of the bottom of the screen, and transparent lines in sprites.
- Corrects two animations at the wrong height and a gesture that didn't repeat.

There was no public v1.0.2.

### v1.0.1

- Corrects poses that showed the wrong version of a character, and animations that ran too fast or too slow. Both now follow the original game.
- Adds the LayeredFS zip.

### v1.0

The first public release. Earlier builds were private test builds.

## <a name="what-has-been-tested"></a>Testing

I installed v1.0.3 on an original 3DS and played the first game for a few minutes, and ran the opening of all 14 episodes in the Azahar emulator. Later parts of the episodes haven't been played on this version, or on a real 3DS in any version. The LayeredFS zip hasn't been started on a real 3DS. [TESTING.md](TESTING.md) has the details.

To report a problem, [open an issue](https://github.com/Akoi89/aat-3ds-steam-enhanced/issues) with the game, the case and roughly where you were. A photo of the screen helps more than a description does.

## <a name="known-problems"></a>Known issues

- A few animations keep some of the original 3DS art. In those spots the Steam image has a gap, or no part that lines up with the 3DS sprite, so I used the original pixels.
- The ID card and newspaper icons are as hard to read as the 3DS ones. None of my attempts made them clearer, so they stay as they were.
- One character's cup has a faint gap in its outline. Filling it would erase the outline itself, so I left it.

## Files

The xdelta patch, a zip with the same patch and a Windows patcher, an optional LayeredFS zip, and the [README](README.md) with the steps, sizes and hashes.

## Credits

- Capcom, for the game and the Steam trilogy art this patch is built from.
- GrouchoGlasses42, for the earlier Ace Attorney Trilogy 3DS Missing Frame Restoration Mod. Comparing my results with it helped me work out how to line up the Steam art on the 3DS. This patch was built separately and uses no files or code from it.
- The tools are credited in the [README](README.md#credits).

## AI assistance

The tooling was written with LLM assistance (Claude, through Claude Code). I directed the work and decided which changes to include.
