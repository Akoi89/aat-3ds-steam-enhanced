# Ace Attorney Trilogy 3DS: Steam Enhanced

The Steam release of *Phoenix Wright: Ace Attorney Trilogy* has redrawn characters and repainted courtrooms that the 3DS version never received. This patch ports that artwork to the US 3DS version and restores most of the animation frames the 3DS release cut. It covers all three games and keeps the original dialogue, music and saves.

> [!IMPORTANT]
> **US eShop version only**, title ID `0004000000138F00`. There is no European build. You need your own copy of the game.

<a name="-download-v103"></a>**[Download v1.0.3](https://github.com/Akoi89/aat-3ds-steam-enhanced/releases/latest)** | [Installation](#installation) | [Changelog](RELEASE_NOTES.md#version-history) | [Report a bug](https://github.com/Akoi89/aat-3ds-steam-enhanced/issues)

## <a name="what-you-get"></a>Graphical improvements

### Characters

| Original 3DS | Steam Enhanced |
|---|---|
| <img src="images/lobby-before.png" width="400" alt="Mia in the court lobby in the original 3DS version, with heavy outlines and a high-contrast background"> | <img src="images/lobby-after.png" width="400" alt="The same moment in v1.0.3, with the redrawn Mia and the repainted lobby"> |
| <img src="images/phoenix-before.png" width="400" alt="Phoenix at the defense bench in the original 3DS version, with black outlines on the wood behind him"> | <img src="images/phoenix-after.png" width="400" alt="The same moment in v1.0.3, with redrawn shading on Phoenix and softer wood behind him"> |
| <img src="images/judge-before.png" width="400" alt="The judge in the third game, in the original 3DS version, with washed-out columns and window frames behind him"> | <img src="images/judge-after.png" width="400" alt="The same moment in v1.0.3, with a redrawn beard and clearly drawn columns"> |
| <img src="images/payne-before.png" width="400" alt="Payne at the prosecution bench in the second game, in the original 3DS version"> | <img src="images/payne-after.png" width="400" alt="The same moment in v1.0.3, with the redrawn Payne and repainted bench"> |

Mia and Phoenix are from the first game, the judge is from the third and Payne is from the second. Look at the shading on Phoenix's jacket, the judge's beard and the columns behind him.

Nearly every character in *Ace Attorney*, *Justice for All* and *Trials and Tribulations* uses the redrawn Steam sprites, with cleaner outlines and new shading and colors.

The 3DS release left steps out of many animations. In Edgeworth's blink, for example, his eyes go straight from open to closed, while the Steam version has a half-closed step in between. Most of the missing steps are back, and sounds tied to an animation still play at the same moments as before.

| Original 3DS | Steam Enhanced |
|---|---|
| <img src="images/blink-before.png" width="400" alt="The two pictures in Edgeworth's blink in the original 3DS version: eyes open and closed"> | <img src="images/blink-after.png" width="400" alt="The three pictures in v1.0.3: eyes open, half closed and closed"> |

These close-ups are taken from the game files and enlarged.

### Backgrounds

| Original 3DS | Steam Enhanced |
|---|---|
| <img src="images/courtroom-before.png" width="400" alt="The wide courtroom view in the original 3DS version, with bright, blurry woodwork and windows"> | <img src="images/courtroom-after.png" width="400" alt="The same view in v1.0.3, with the repainted woodwork, floor tiles and gallery"> |

The courtroom views, the judge's bench, the court lobby shown above and a few other locations use the repainted Steam versions. Capcom repainted only some backgrounds for Steam, and the rest keep their 3DS art.

### Evidence

| Original 3DS | Steam Enhanced |
|---|---|
| <img src="images/badge-before.png" width="400" alt="The attorney's badge in the Court Record in the original 3DS version, in bronze"> | <img src="images/badge-after.png" width="400" alt="The same icon in v1.0.3, in gold"> |

Court Record icons use the Steam art wherever it differs clearly from the original. In the first game, for example, the attorney's badge is gold instead of bronze. I also corrected a handful of misspelled captions that the game stores as images.

### Resolution

The artwork is scaled down to the 3DS's native resolution, so this is not an HD patch.

## New in v1.0.3

- Uses Steam art for the characters' bodies in the face close-ups, the small courtroom figures and nearly all of the first game's lunch boxes.
- Repairs sprites that were cut off or had missing or misplaced parts.

The [release notes](RELEASE_NOTES.md#version-history) have the full list.

## <a name="what-you-need"></a>Requirements

You need the US eShop version of the game on a modded 3DS, and one of these two methods. Don't use both at the same time.

| | Patched `.cia` | <a name="layeredfs-option-luma3ds"></a>Luma folder (the LayeredFS zip) |
|---|---|---|
| How it works | You patch a dump of your game on a PC and install the result over the original | Luma3DS loads two files from the SD card over the installed game |
| Download | about 18 MB | about 115 MB |
| Needs | GodMode9, FBI, a Windows PC, [Batch CIA 3DS Decryptor](https://gbatemp.net/download/batch-cia-3ds-decryptor.35098/download?version=35152) and about 800 MB free on the SD card | Luma3DS with Enable game patching on |
| Run on | an original 3DS and Azahar | Azahar only, not yet a real 3DS |
| Steps | [Installation](#installation) | [Luma folder](INSTALL.md#luma-folder) |

The 800 MB covers the `.cia` you copy over and the installed game. You can delete the `.cia` afterwards. Checkpoint or JKSM is needed to back up your save.

> [!IMPORTANT]
> **Dump the game as an encrypted CIA and decrypt it on the PC, not in GodMode9.** A file that GodMode9 decrypted or trimmed has the right size but different bytes, and the patch will refuse it.

## <a name="apply-the-patch-windows"></a><a name="install"></a>Installation

These steps make and install the patched `.cia`. Already playing an older version? Read [Updating](#updating) first.

1. In GodMode9, press HOME, choose Title manager, then the SD card, press A on the game, then Manage Title, then **Build CIA (legit)**. Don't pick Build CIA (standard), which decrypts the game. The file ends up in `gm9/out` on the SD card.
2. Copy it to your PC and check its size. It must be 385,205,248 bytes (right click, Properties, the byte count on the Size line, not Size on disk). If it isn't, stop and see [Getting the right dump](INSTALL.md#getting-the-right-dump). Once it's on your PC you can delete the copy in `gm9/out`.
3. Extract Batch CIA 3DS Decryptor to a new folder, put the `.cia` in it and run `Batch CIA 3DS Decryptor.bat`. It creates a file ending in `-decrypted.cci`, which must be 385,191,936 bytes. If it isn't, see [Getting the right dump](INSTALL.md#getting-the-right-dump). Keep this file, because you need it again for updates.
4. Download `AAT-steam-enhanced-v1.0.3-RHDN.zip`, listed under Assets on the [latest release](https://github.com/Akoi89/aat-3ds-steam-enhanced/releases/latest), and extract all of it to another new folder. You don't need the other downloads for this method.
5. Drag the `-decrypted.cci` onto `apply_patch.bat` in that folder. It creates `AAT-steam-enhanced-v1.0.3.cia` in the same folder and checks its hash. Only continue if it says the hash matches. If it doesn't, see [More fixes](INSTALL.md#more-fixes).
6. Copy `AAT-steam-enhanced-v1.0.3.cia` anywhere on your SD card. If the card has a folder called `luma/titles/0004000000138F00`, rename it, because its files would load over the patch.
7. Back up your save with Checkpoint or JKSM. Then open FBI, find `AAT-steam-enhanced-v1.0.3.cia` and install it over the game. Don't delete the game first.
8. Start the game. The bottom right of the title screen should say **Steam Enhanced v1.0.3**:

   <img src="images/title.png" width="400" alt="The title screen with Steam Enhanced v1.0.3 in the bottom right corner">

## <a name="updating-from-an-older-version"></a>Updating

Back up your save first, and don't delete the game. Then repeat steps 4 to 8 of the [installation](#installation) with the original `-decrypted.cci` you used last time.

An already patched `.cia` won't work as the source, and neither will a dump taken while a patched version is installed. If you no longer have the original, see [Getting the original back](INSTALL.md#getting-the-original-back).

With the Luma folder, copy `pack.dat` and `pack.inc` from the new LayeredFS zip over the old ones in `luma/titles/0004000000138F00/romfs`. Your saves carry over either way.

## Other ways to install and play

- Run xdelta yourself: the plain `.xdelta` is on the release page, and the commands are in [Patching by hand](INSTALL.md#patching-by-hand).
- Play in Azahar: the patched `.cia` runs there as well.

## <a name="if-something-goes-wrong"></a>Troubleshooting

- "Target window checksum mismatch", or the patch is refused: the dump is almost always the cause. See [Getting the right dump](INSTALL.md#getting-the-right-dump).
- The title screen doesn't say v1.0.3: check that the install finished, and that you started the US trilogy. With the patched `.cia`, also check that there's no leftover Luma folder for this game.
- The Luma folder does nothing: check that Enable game patching is on in the Luma3DS settings (hold Select while the console boots), and that `pack.dat` and `pack.inc` are in `luma/titles/0004000000138F00/romfs`.

[More fixes](INSTALL.md#more-fixes) covers the remaining cases.

## <a name="known-problems"></a>Known issues

- A few animations keep some of the original 3DS art, where the Steam image has a gap or no part that lines up with the 3DS sprite.
- The ID card and newspaper icons are as hard to read as in the original.
- One character's cup has a faint gap in its outline.

## <a name="what-has-been-tested"></a><a name="testing-and-reports"></a>Testing

I installed v1.0.3 on an original 3DS and played the first game for a few minutes. My save was still there after a restart. In the Azahar emulator I ran the opening of all 14 episodes, and started the game with the Luma folder.

Later parts of the episodes haven't been played on this version, or on a real 3DS in any version. The Luma folder hasn't been run on a real 3DS. [TESTING.md](TESTING.md) has the details.

To report a problem, open an [issue](https://github.com/Akoi89/aat-3ds-steam-enhanced/issues) with the game, the case and roughly where you were. A photo of the screen helps most.

## <a name="files"></a><a name="file-sizes-and-hashes"></a>Files and hashes

Your dump and the decrypted file should have these sizes. The hash of the `.cci` differs from one dump to the next, so only the size is listed, and a matching size alone doesn't prove the file is right.

| Source | Size (bytes) |
|---|---:|
| Your encrypted dump (`.cia`) | 385,205,248 |
| Once decrypted (`.cci`) | 385,191,936 |

The first three files are the downloads. The last is the `.cia` that the patch creates on your PC, which isn't part of the release; the hash lets you check yours.

| File | Size (bytes) | SHA-256 |
|---|---:|---|
| `AAT-steam-enhanced-v1.0.3-RHDN.zip` | 18,500,494 | c77b1c34100aa3fd8b50bd4534c2dc65feed38ba394b33cb7dca8a6e31d54a32 |
| `AAT-steam-enhanced-v1.0.3.xdelta` | 18,360,917 | cb728e9f82ee5ed8a9c533cf43ddc1cd9f161983021dbeefc136191fcb38a26d |
| `AAT-steam-enhanced-v1.0.3-LayeredFS.zip` | 115,419,832 | 12aea7cf37b6900c73002e6e0c1a4d4883176b69127c2381e0a9599efe9ddb24 |
| `AAT-steam-enhanced-v1.0.3.cia` | 386,208,768 | 47279297b1bcbfd53beb38616c3fade74ff942078f5b431c1ea8232233a44252 |

## <a name="all-the-documents"></a>Documentation

- [INSTALL.md](INSTALL.md): the longer install guide, with the Luma folder, patching by hand and more fixes
- [RELEASE_NOTES.md](RELEASE_NOTES.md): what the patch does and what each version changed
- [TESTING.md](TESTING.md): test coverage for v1.0.3 and earlier builds

## Credits

- Capcom, for the game and the Steam trilogy art this patch is built from.
- GrouchoGlasses42, for the earlier Ace Attorney Trilogy 3DS Missing Frame Restoration Mod. Comparing my results with it helped me work out how to line up the Steam art on the 3DS. This patch was built separately and uses no files or code from it.
- xdelta3 (Joshua MacDonald), makerom, 3dstool, etcpak, Luma3DS and Azahar.
- LaMa, an image inpainting model used to extend a few backgrounds where the Steam image doesn't cover the whole 3DS screen.

## AI assistance

The tooling was written with LLM assistance (Claude, through Claude Code). I directed the work and decided which changes to include.

*Phoenix Wright: Ace Attorney Trilogy* is © Capcom. This is an unofficial fan patch and isn't affiliated with or endorsed by Capcom.
