# Ace Attorney Trilogy 3DS: Steam Enhanced

Capcom's redrawn character art, repainted courtrooms and cleaner evidence icons from the Steam release, carried onto the US 3DS version of *Phoenix Wright: Ace Attorney Trilogy*. Most of the animation frames the 3DS version cut are back too. You need your own copy of the game.

### [⬇ Download v1.0.3](https://github.com/Akoi89/aat-3ds-steam-enhanced/releases/latest)

<p>
  <img src="images/title.png" width="400" alt="The Ace Attorney Trilogy title screen with Steam Enhanced v1.0.3 in the corner">
  <img src="images/courtroom.png" width="400" alt="The wide courtroom view with the judge, both lawyers and the gallery">
</p>

| Original 3DS | Steam Enhanced |
|---|---|
| <img src="images/lobby-before.png" width="400" alt="Mia in the court lobby in the original 3DS version"> | <img src="images/lobby-after.png" width="400" alt="The same moment with the Steam art"> |

## What you get

- **Redrawn characters.** Nearly every character in all three games (*Ace Attorney*, *Justice for All* and *Trials and Tribulations*) uses Capcom's newer art, with cleaner outlines and the redraw's shading and colours.
- **Smoother animation.** Most of the in-between frames the 3DS version dropped are back, like the half-closed eye in the middle of a blink.
- **Repainted backgrounds.** The courtroom views, the court lobby, the judge's bench and a few others. The ones Steam didn't repaint stay as they were.
- **Cleaner evidence pictures** in the Court Record, plus a handful of misspelled captions fixed.

It isn't an HD patch: the 3DS still draws at its own resolution, so the Steam art is scaled down to fit. The dialogue, the music and your saves are left alone.

New in 1.0.3: Steam art for the bodies in the face close-ups, the small courtroom figures and most of the first game's lunch boxes, plus repairs to pictures that were cut off or drawn in pieces. The [release notes](RELEASE_NOTES.md) have the full list.

## What you need

- A modded 3DS with GodMode9 and FBI. You have both if you followed the usual modding guide.
- The **US eShop** version of the game, title ID `0004000000138F00`. There's no European build.
- About 800 MB free on your SD card, for the `.cia` you copy over and the installed game. You can delete the `.cia` afterwards.
- A Windows PC for the main install. The [Luma folder](#layeredfs-option-luma3ds) doesn't need any patching on a PC.
- [Batch CIA 3DS Decryptor](https://gbatemp.net/download/batch-cia-3ds-decryptor.35098/download?version=35152).

> [!IMPORTANT]
> **Dump the game as an encrypted CIA and decrypt it on the PC, not in GodMode9.** GodMode9's own decrypt gives you a file of the right size with different bytes in it, and the patch will refuse it.

## <a name="apply-the-patch-windows"></a>Install

Already playing an older version? Read [Updating](#updating-from-an-older-version) first.

1. In GodMode9, press HOME, choose Title manager, then the SD card, press A on the game, then Manage Title, then **Build CIA (legit)**. Don't pick Build CIA (standard), because that one decrypts. The file ends up in `gm9/out` on the SD card.
2. Copy it to your PC and check its size. It must be 385,205,248 bytes (right click, Properties, the Size line). If it isn't, stop and see [Getting the right dump](INSTALL.md#getting-the-right-dump). Once it's on your PC you can delete the copy in `gm9/out`.
3. Extract Batch CIA 3DS Decryptor to a new folder, put the `.cia` in it and run `Batch CIA 3DS Decryptor.bat`. You should end up with a file ending in `-decrypted.cci`, 385,191,936 bytes.
4. Download `AAT-steam-enhanced-v1.0.3-RHDN.zip`, listed under Assets on the [latest release](https://github.com/Akoi89/aat-3ds-steam-enhanced/releases/latest), and extract it to another new folder. You only need this one file.
5. Drag the `-decrypted.cci` onto `apply_patch.bat` in that folder. It makes `AAT-steam-enhanced-v1.0.3.cia` and says whether the hash matches. If it doesn't, don't install the file, and see [More fixes](INSTALL.md#more-fixes).
6. Copy the new `.cia` anywhere on your SD card. If you have a folder called `luma/titles/0004000000138F00` there, delete or rename it, because its files would hide the patch.
7. Back up your save with Checkpoint or JKSM. The patch doesn't touch it, but it's a good habit. Then open FBI, find the `.cia` and install it. Don't delete the game first. This goes on top of it.
8. Start the game. The bottom right of the title screen should say **Steam Enhanced v1.0.3**.

## <a name="troubleshooting"></a>If something goes wrong

- **"Target window checksum mismatch", or the patch is refused:** it's nearly always the dump, not the patch. See [Getting the right dump](INSTALL.md#getting-the-right-dump).
- **The title screen doesn't say v1.0.3:** check that the install finished, that you started the US trilogy, and that there's no leftover Luma folder for this game.
- **The Luma folder does nothing:** check that Enable game patching is on, and that both files are in `luma/titles/0004000000138F00/romfs`.

[More fixes are here](INSTALL.md#more-fixes).

## Updating from an older version

Patch the same original `.cci` you used last time and install the new `.cia` over the old one. Back up your save first, and don't delete the game. An already patched `.cia` won't work as the source, and neither will a dump taken while a patched version is installed. If you no longer have the original, see [Getting the original back](INSTALL.md#getting-the-original-back).

With the Luma folder, copy the new `pack.dat` and `pack.inc` over the old ones. Your saves carry over either way.

## Other ways to install and play

- <a name="layeredfs-option-luma3ds"></a>**A Luma folder:** Luma3DS loads two files from your SD card over the game you already have. There's no dumping or patching, and deleting the folder undoes it, but the download is bigger. I've only run this one in an emulator so far. [Steps are here](INSTALL.md#luma-folder).
- **Running xdelta yourself:** the plain `.xdelta` is on the release page too, and the commands are in [Patching by hand](INSTALL.md#patching-by-hand).
- **Azahar:** the patched `.cia` runs there as well.

Don't use the Luma folder and the patched `.cia` at the same time.

## Known problems

- **A few animations keep some of the original 3DS art,** where Steam's picture has a gap or nothing that lines up.
- **The ID card and newspaper icons are as hard to read as before.** Nothing I tried made them any clearer, so I left them.
- **One character's cup has a faint thin line in its outline.** Filling it would erase the outline.

## <a name="what-has-been-tested"></a>Testing and reports

I installed v1.0.3 on an original 3DS and played the first game for a few minutes, and my save was still there after a restart. In the Azahar emulator I ran the opening of all 14 episodes. Later parts of the episodes haven't been played on this version, and the Luma folder hasn't been on a real 3DS yet. [TESTING.md](TESTING.md) has the details.

If something looks wrong, open an [issue](https://github.com/Akoi89/aat-3ds-steam-enhanced/issues) and tell me the game, the case and roughly where you were. A photo of the screen helps most.

## <a name="files"></a>File sizes and hashes

Your own files. The hash of the `.cci` differs from one dump to the next, so only the size is listed, and a matching size alone doesn't prove the file is right.

| Source | Size |
|---|---:|
| Your encrypted dump (`.cia`) | 385,205,248 |
| Once decrypted (`.cci`) | 385,191,936 |

The downloads, and the `.cia` the patch should produce. The `.cia` isn't posted anywhere; the hash lets you check yours.

| File | Size | SHA-256 |
|---|---:|---|
| `AAT-steam-enhanced-v1.0.3-RHDN.zip` | 18,500,494 | c77b1c34100aa3fd8b50bd4534c2dc65feed38ba394b33cb7dca8a6e31d54a32 |
| `AAT-steam-enhanced-v1.0.3.xdelta` | 18,360,917 | cb728e9f82ee5ed8a9c533cf43ddc1cd9f161983021dbeefc136191fcb38a26d |
| `AAT-steam-enhanced-v1.0.3-LayeredFS.zip` | 115,419,832 | 12aea7cf37b6900c73002e6e0c1a4d4883176b69127c2381e0a9599efe9ddb24 |
| `AAT-steam-enhanced-v1.0.3.cia` | 386,208,768 | 47279297b1bcbfd53beb38616c3fade74ff942078f5b431c1ea8232233a44252 |

## All the documents

- [INSTALL.md](INSTALL.md): the longer install guide, with the Luma folder, patching by hand and more fixes
- [RELEASE_NOTES.md](RELEASE_NOTES.md): what the patch does and what each version changed
- [TESTING.md](TESTING.md): what's been tested and what hasn't

## Credits

- **Capcom:** the game, and the Steam trilogy art this patch is built from.
- **GrouchoGlasses42,** for the earlier Ace Attorney Trilogy 3DS Missing Frame Restoration Mod. Comparing my results with it helped me work out how to line Steam's art up on the 3DS. This patch was built separately and uses no files or code from it.
- xdelta3 (Joshua MacDonald), makerom, 3dstool, etcpak, Luma3DS and Azahar.
- LaMa, an image inpainting model, extends a few backgrounds where Steam's picture doesn't cover the whole 3DS screen.

The tooling was written with LLM assistance (Claude, through Claude Code). Every change was checked against the shipped files, and many of them on screen too.

*Phoenix Wright: Ace Attorney Trilogy* is © Capcom. This is an unofficial fan patch and isn't affiliated with or endorsed by Capcom.
