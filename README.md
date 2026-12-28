# Ace Attorney Trilogy 3DS: Steam Enhanced

**Capcom's redrawn character art, repainted courtrooms and cleaner evidence icons from the
Steam release of the Ace Attorney Trilogy, carried onto the US 3DS game, with most of the
animation frames the 3DS version cut put back.**

The 3DS trilogy (*Phoenix Wright: Ace Attorney*, *Justice for All* and *Trials and
Tribulations*) uses the older art. The Steam release redrew the characters and repainted some
of the backgrounds. This patch moves that art into the 3DS game. The 3DS still draws at its
own resolution, so this is not an HD patch: the Steam art is scaled down to fit. The script,
the music and your saves are left alone.

What the patch changes is listed in [RELEASE_NOTES.md](RELEASE_NOTES.md). This
README is the instructions.

There are two ways to get it onto your 3DS. The main one is an xdelta patch you apply to your
own dump of the game. The other is a LayeredFS zip for Luma3DS, which skips the dump and the
patching but is much bigger. The LayeredFS steps are in
[their own section](#layeredfs-option-luma3ds).

Both ways need a 3DS with custom firmware. The xdelta steps are written for a Windows PC.

> **You need your own copy of the game.** The xdelta patch contains no game files, only the
> differences. The LayeredFS zip is different: it holds the game's changed graphics archive,
> a whole modified copy of one of the game's files, and only works on top of the installed
> game. Both apply to the **US eShop** version (title ID `0004000000138F00`). There is no EU
> build.

---

## Before you start: the source file has to be exactly right

The patch turns a **decrypted `.cci`** of the US game into the patched `.cia`. It's strict
about the source, and a file of the right size isn't necessarily the right file.

> **Dump the game encrypted, then decrypt it on your PC.**
> - In GodMode9, press HOME, choose Title manager and the SD card, press A on the game, then
>   Manage Title, then **Build CIA (legit)**. Don't pick Build CIA (standard): that one decrypts
>   while it builds. The `.cia` ends up in `gm9/out` on the SD card.
> - GodMode9's own decrypt or trim gives you a file of exactly the right size with different
>   bytes, and the patch refuses it. Running the PC decryptor on that file afterwards doesn't
>   fix it. A matching size is only a first check; the hash of the patched `.cia` at the end
>   is the real proof.

An older patched `.cia` won't work as the source, and neither will a dump taken while a patched
version is installed. Use the original `.cci` you patched last time. If you no longer have it, back
up your save, delete the patched game and download the original again from the eShop before you dump.

Then decrypt it on the PC:

1. Check the dumped `.cia` is **385,205,248 bytes** (right-click it, Properties, Size). If it
   isn't, redo the dump before you
   spend time decrypting.
2. Get [Batch CIA 3DS Decryptor](https://gbatemp.net/download/batch-cia-3ds-decryptor.35098/download?version=35152)
   and extract it to a new folder.
3. Put the dumped `.cia` in that folder and run `Batch CIA 3DS Decryptor.bat`.
4. It writes `<your file name>-decrypted.cci` next to it, **385,191,936 bytes**. That `.cci`
   is the source for the patch. Don't rebuild, trim or re-pack it.

Your `.cci` won't hash the same as mine, and that's fine. The decryptor writes random bytes
into a small area of the file header (44 bytes), and the patch is built to ignore that area.
Everything else in the file has to match.

## Files

The downloads are on the [Releases page](https://github.com/Akoi89/aat-3ds-steam-enhanced/releases/latest).
You only need one of them. The RHDN zip is the easiest on Windows.

| file | size (bytes) | SHA-256 |
|---|---:|---|
| `AAT-steam-enhanced-v1.0.3.xdelta` (the patch) | 18,360,917 | `cb728e9f82ee5ed8a9c533cf43ddc1cd9f161983021dbeefc136191fcb38a26d` |
| the patched `.cia` you'll make | 386,208,768 | `47279297b1bcbfd53beb38616c3fade74ff942078f5b431c1ea8232233a44252` |
| `AAT-steam-enhanced-v1.0.3-LayeredFS.zip` (optional, for Luma3DS) | 115,419,832 | `12aea7cf37b6900c73002e6e0c1a4d4883176b69127c2381e0a9599efe9ddb24` |
| `AAT-steam-enhanced-v1.0.3-RHDN.zip` (the same patch with a Windows patcher) | 18,500,494 | `c77b1c34100aa3fd8b50bd4534c2dc65feed38ba394b33cb7dca8a6e31d54a32` |

The RHDN zip holds the same patch together with xdelta3 and a drag-and-drop patcher.

The `.cia` isn't posted anywhere. You make it from your own copy with the patch, then check
its SHA-256 against the table. The LayeredFS zip is posted as it is, with nothing to build.

## Apply the patch (Windows)

The easy way: extract the RHDN zip to a new folder and drag your decrypted `.cci` onto
`apply_patch.bat`. It writes `AAT-steam-enhanced-v1.0.3.cia` next to itself and checks the hash
for you. If it says the hash matches, go straight to [Install](#install).

To do it by hand you need the decrypted `.cci` from the section above and one of these two tools.
`xdelta3.exe` is in the RHDN zip.

**With xdelta UI** (a small window for xdelta):

1. Open xdelta UI and go to the Patch tab.
2. Source file: your decrypted `.cci`. Patch: `AAT-steam-enhanced-v1.0.3.xdelta`.
3. Choose where to save the output, and name it `AAT-steam-enhanced-v1.0.3.cia`.
4. Press Patch. It writes a file of 386,208,768 bytes.

**With the xdelta3 command line**, in Windows PowerShell, in the folder that holds the files:

```powershell
.\xdelta3.exe -d -s "your-game.cci" "AAT-steam-enhanced-v1.0.3.xdelta" "AAT-steam-enhanced-v1.0.3.cia"
```

Put the real name of your `.cci` in place of `your-game.cci`. If the patch is applied
against the wrong source, xdelta3 stops with an error.

## Check the result

In Windows PowerShell, in the folder that holds the new `.cia`:

```powershell
Get-FileHash "AAT-steam-enhanced-v1.0.3.cia" -Algorithm SHA256
```

The hash has to be this one:

```
47279297b1bcbfd53beb38616c3fade74ff942078f5b431c1ea8232233a44252
```

If it is, the source was right and the file is good. If it isn't, don't install it. See
Troubleshooting.

## Install

Back up your saves first. The patch doesn't touch them, but it's a good habit.

Copy the checked `.cia` to your SD card and install it with FBI or another CIA installer. You
don't need to delete the original game or an older version of the patch first: it installs over
them under the same title ID, so your saves stay where they are. Mine were still there after I
installed v0.13 over the original.

If you use the patched `.cia` and you have a LayeredFS mods folder for this game (Luma's
`luma/titles/0004000000138F00`), remove or disable it. Files in that folder are loaded instead
of the game's own and would hide the patch.

**To check it took:** the title screen reads **Steam Enhanced v1.0.3** at the bottom right,
under the end of the TRILOGY bar.

The patched `.cia` also runs on Azahar, which is what I used for most of my testing.

## LayeredFS option (Luma3DS)

This route skips dumping, decrypting and building a `.cia`, and only works with Luma3DS.
Luma3DS loads two replacement files from your SD card when the game starts. The zip is about
115 MB, against 18 MB for the xdelta, because `pack.dat` is the game's whole graphics archive
with the changes already in it, not just the differences.

1. Have the original US game installed. If you already own it, you can download it again from
   the eShop. If you installed the patched `.cia` from the other route, you don't need this zip.
2. In Luma3DS, turn on **Enable game patching**: hold Select while the console boots to open
   the Luma configuration, tick it, and press Start to save.
3. Extract the zip and copy its `luma` folder to the root of your SD card, merging it with the
   `luma` folder that's already there. Don't replace that folder, it holds your other Luma files. You should end up with
   `SD:/luma/titles/0004000000138F00/romfs/pack.dat` and `pack.inc` next to it.
4. Start the game. The title screen reads **Steam Enhanced v1.0.3**, as above.

If you already use an older version of the zip, copy the new `pack.dat` and `pack.inc` over the old ones.

To go back to the original game, delete the `romfs` folder inside
`luma/titles/0004000000138F00`. Your saves aren't touched either way. The hashes of `pack.dat` and
`pack.inc` are in the zip's `README.txt` if you want to check them.

## Troubleshooting

- **"target window checksum mismatch."** The source isn't the file the patch was made from. The
  usual cause is that GodMode9 decrypted or trimmed the dump, or built it with Build CIA
  (standard). A dump taken while a patched version was installed fails the same way. Dump again as
  above, then decrypt on the PC.
- **The output has the right size but the wrong hash.** Don't install it. Check that you
  hashed the new output and that the patch file matches the hash in the table. If both are
  right, the source is the problem: dump again as above.
- **xdelta UI reports an error.** Check that the source and patch are the right files and the
  output folder is writable. A checksum mismatch means the source, as in the first item.
- **The title screen doesn't say Steam Enhanced v1.0.3.** Check that the install finished and
  that you started the US trilogy, and remove or disable any LayeredFS mods folder for this
  game, since its files override the patched ones.
- **The decryptor gave me a different file name or no `.cci`.** The name doesn't matter. If there's
  no `.cci` at all, check that you dumped the US eShop game, title ID `0004000000138F00`, as a CIA.
- **LayeredFS: the title screen doesn't say Steam Enhanced v1.0.3.** Check that Enable game patching
  is on in the Luma configuration, that the folder is spelled exactly
  `luma/titles/0004000000138F00/romfs`, and that both `pack.dat` and `pack.inc` are in it.

## What has been tested

Finished:

- v1.0.3 on an original 3DS: I installed the `.cia`, the title screen shows v1.0.3, and I played
  the first game for a few minutes. After closing and restarting it, my save was still there.
- v1.0.3 on the Azahar emulator: I ran the opening of all 14 episodes without a crash or a
  picture fault from the patch. One character in the third game was drawn in pieces on v1.0.1. In
  the opening of episode 3 they're whole now.
- The face close-ups and the lunch boxes in v1.0.3 were checked by swapping them into an early
  scene. The rest of the new and repaired pictures were compared with the originals outside the game.
- Earlier builds, on the same 3DS: all three games started and I played the start of each game's
  first trial on v0.13. I also started v1.0 there to see the new title screen.
- Earlier builds, on Azahar: I ran early scenes of all three games across many test builds. Late-game
  pictures were checked in the data, and several by swapping them into early scenes.
- Existing saves load. Mine carried over when I installed v0.13 over the original on the console. In
  the earlier builds where I compared the save files, a run on the emulator didn't change them.
- The LayeredFS zip: the original game starts on Azahar with only the zip's two files loaded,
  and the title screen shows v1.0.3.

Not finished:

- The LayeredFS zip hasn't been started on a real 3DS yet.
- Later parts of the episodes haven't been played on v1.0.3 at all, and late-game scenes haven't
  been played on a real 3DS with any version.
- Some character files are larger than the originals. Every character I brought on screen in the emulator or
  on the console loaded without a crash. Characters I didn't bring on screen haven't been
  checked that way.

If anything looks wrong, please [open an issue](https://github.com/Akoi89/aat-3ds-steam-enhanced/issues) on this repository. The game, the case and
roughly where you were is enough, and a photo of the screen helps more than a description.

## Known problems

- **A few animations keep some of the original 3DS art.** Steam's picture has a gap in the
  spot, or nothing that lines up, so the original pixels are used there. It
  affects a small number of animations.
- **The ID card and newspaper icons are as unreadable as the original 3DS ones.** I tried
  to improve them, and nothing I made was any clearer, so they stay as they were.
- **One character's cup has a faint one-pixel line in its outline.** Filling the line would erase the
  outline itself.

## Credits

- **Capcom**: the game, and the Steam trilogy art this patch is built from.
- **xdelta3** (Joshua MacDonald) builds and applies the patch.
- **makerom** and **3dstool** build the installable `.cia`.
- **Luma3DS** loads the LayeredFS files.
- **LaMa**, an image inpainting model, extends a few backgrounds where Steam's picture
  doesn't cover the whole 3DS screen.
- **etcpak** helps pack the finished pictures into the 3DS texture format.
- **Azahar** for emulator testing.

The tooling was written with LLM assistance (Claude, through Claude Code). Every change was checked
against the shipped files, and many of them on screen too.

*Phoenix Wright: Ace Attorney Trilogy* is © Capcom. This is an unofficial fan patch and isn't
affiliated with or endorsed by Capcom.

## Thanks

Thanks to GrouchoGlasses42 for their earlier Ace Attorney Trilogy 3DS Missing Frame Restoration Mod. Comparing my results with it helped me work out how to line Steam's art up on the 3DS. This patch was built separately and uses no files or code from it.
