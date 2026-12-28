# Release Notes

This patch brings the character art, the repainted backgrounds and the evidence icons from Capcom's Steam release of the Ace Attorney Trilogy onto the US 3DS version, and puts back many of the animation frames the 3DS release cut. It's an xdelta patch you apply to your own copy of the game, with an optional LayeredFS zip for Luma3DS, and it leaves the dialogue, the music and your saves alone.

## What this build does

- **Characters use the Steam art.** Nearly every character's sprites are replaced with Capcom's redrawn versions from the PC trilogy, across all three games. They're scaled down to the 3DS's own resolution, because the 3DS screen still draws at its own size, so this isn't HD. What you get is cleaner outlines and the shading and colours of the redraw instead of the older art.
- **Cut animation frames are back.** The 3DS release dropped a lot of the in-between frames that the PC version has: the half-closed eye in the middle of a blink, the in-between steps of a gesture. Most of them are restored, so people move less stiffly. Sounds that play during an animation still land on the same moments as before.
- **The repainted backgrounds.** Steam repainted only some of its backgrounds, and I ported those: the courtroom views, the court lobby, the judge's bench, the sepia-toned courtroom shots and a few others. Where Steam tints a picture while the game runs, I recreated the 3DS version's tint on Steam's painting, so those scenes keep their mood. Every background Steam didn't repaint stays exactly as it was.
- **Evidence icons.** The Court Record pictures and their small thumbnails use Steam's art wherever it looks clearly different from the 3DS copy. They're cleaner, and the colours are graded differently. In the first game, for example, the attorney's badge is gold instead of bronze. Icons that already matched were left alone.
- **A few small picture fixes.** The 3DS stores some Court Record captions as pictures, and a handful were misspelled. I fixed those using the game's own letters, so they look like they were always there. The lettering on some book-cover icons was redone from the 3DS cover's own pixels.

## Version history

- **v1.0.3**: one character in the third game was drawn in pieces, with eyes missing, and is whole again. The body in the face close-ups now matches the redrawn face. The small figures in the wide courtroom shot, the judge's gavel, all but one of the first game's lunch boxes, one background and two evidence icons are Steam's art too. I also repaired an arm, a fist and a coat that were cut off, the smeared sides of one courtroom picture, pictures that stopped short of the bottom of the screen, see-through lines, two animations at the wrong height and a gesture that didn't repeat. There was no public v1.0.2.
- **v1.0.1**: some poses showed the wrong version of a character, and some animations ran too fast or too slow. Both now follow the original game. The LayeredFS zip was added.
- **v1.0**: the first public release. Earlier builds were private test builds.

## What has been tested

Finished:

- v1.0.3 on an original 3DS: I installed the `.cia`, the title screen shows v1.0.3, I played the first game for a few minutes, and my save was still there after a restart.
- v1.0.3 on the Azahar emulator: I ran the opening of all 14 episodes without a crash or a picture fault from the patch.
- The face close-ups and the lunch boxes in v1.0.3 were checked by swapping them into an early scene. The rest of the new and repaired pictures were compared with the originals outside the game.
- Earlier builds, on the same 3DS: I played the start of each game's first trial on v0.13, and started v1.0.
- Existing saves load. In the earlier builds where I compared the save files, a run on the emulator didn't change them.
- The LayeredFS zip: the original game starts on Azahar with only its two files loaded, and the title screen shows v1.0.3.

Not finished:

- The LayeredFS zip hasn't been started on a real 3DS yet.
- Later parts of the episodes haven't been played on v1.0.3 at all, and late-game scenes haven't been played on a real 3DS with any version.
- Some of the character files are larger than the ones they replace. Every character I brought on screen in the emulator or on the console loaded without a crash. Characters I didn't bring on screen haven't been checked that way.

If something looks wrong, please [open an issue](https://github.com/Akoi89/aat-3ds-steam-enhanced/issues) on this repository. Tell me which game and case you were in, and roughly where. A photo of the screen helps more than a description does.

## Known problems

- **A few animations keep some of the original 3DS art.** In those spots Steam's picture has a gap, or nothing that lines up with the 3DS version, so I used the original pixels. It affects a small number of animations, and the rest of the characters are unaffected.
- **The ID card and newspaper icons are as hard to read as the 3DS ones.** I tried to improve them and nothing I made was any clearer, so they stay as they were.
- **One character's cup has a faint thin line in its outline.** Closing the line would erase the outline itself, so I left it.

## Files

The xdelta patch, a zip with the same patch and a Windows patcher, an optional LayeredFS zip, and the [README](README.md) with the steps, sizes and hashes.

## Credits

- **Capcom**: the game, and the Steam trilogy art this patch is built from.
- The tools I used are credited in the [README](README.md).

Thanks to GrouchoGlasses42 for their earlier Ace Attorney Trilogy 3DS Missing Frame Restoration Mod. Comparing my results with it helped me work out how to line Steam's art up on the 3DS. This patch was built separately and uses no files or code from it.

The tooling was written with LLM assistance (Claude, through Claude Code). Every change was checked against the shipped files, and many of them on screen too.
