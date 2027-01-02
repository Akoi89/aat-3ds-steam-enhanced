# Install guide

The short version is in the [README](README.md#installation). This page covers dumping in detail, the other installation methods and more fixes.

- [Getting the right dump](#getting-the-right-dump)
- [Getting the original back](#getting-the-original-back)
- [Patching by hand](#patching-by-hand)
- [Checking the result](#checking-the-result)
- [Luma folder](#luma-folder)
- [More fixes](#more-fixes)

## Getting the right dump

The patch turns a **decrypted `.cci`** of the US game into the patched `.cia`. It's strict about the source, and a file of the right size isn't necessarily the right file.

- In GodMode9, press HOME, choose Title manager and the SD card, press A on the game, then Manage Title, then **Build CIA (legit)**. The `.cia` ends up in `gm9/out` on the SD card.
- Don't pick **Build CIA (standard)**. That one decrypts while it builds.
- Don't decrypt or trim the file in GodMode9. You'd get a file of exactly the right size with different bytes, and running the PC decryptor on it afterwards doesn't fix it.
- Don't dump while a patched version is installed. See [Getting the original back](#getting-the-original-back).

Then decrypt it on the PC:

1. Check that the dumped `.cia` is **385,205,248 bytes** (right click, Properties, the byte count on the Size line, not Size on disk). If it isn't, dump it again before you spend time decrypting.
2. Get [Batch CIA 3DS Decryptor](https://gbatemp.net/download/batch-cia-3ds-decryptor.35098/download?version=35152) and extract it to a new folder.
3. Put the `.cia` in that folder and run `Batch CIA 3DS Decryptor.bat`.
4. It writes `<your file name>-decrypted.cci` next to it, **385,191,936 bytes**. Don't rebuild, trim or re-pack it. Keep it, because you need the same file for updates.

Your `.cci` won't have the same hash as mine, and that's fine. The decryptor writes random bytes into a small area of the file header (44 bytes), and the patch ignores that area. Everything else has to match. Check the hash of the patched `.cia` at the end instead.

## Getting the original back

If you're updating and no longer have the original `.cci`, back up your save, delete the patched game, download the original again from the eShop, and dump that. Restore your save after you've installed the new patched `.cia`.

## Patching by hand

You need the decrypted `.cci` and either of these tools. `xdelta3.exe` is in the RHDN zip, and the plain patch is `AAT-steam-enhanced-v1.0.3.xdelta` on the [release page](https://github.com/Akoi89/aat-3ds-steam-enhanced/releases/latest).

**With xdelta UI,** a small window for xdelta:

1. Go to the Patch tab.
2. Source file: your decrypted `.cci`. Patch: `AAT-steam-enhanced-v1.0.3.xdelta`.
3. Choose where to save the output, and name it `AAT-steam-enhanced-v1.0.3.cia`.
4. Press Patch.

**With xdelta3,** in Windows PowerShell, in the folder that holds the files. Put the real name of your file in place of `your-game.cci`:

```powershell
.\xdelta3.exe -d -s "your-game.cci" "AAT-steam-enhanced-v1.0.3.xdelta" "AAT-steam-enhanced-v1.0.3.cia"
```

If the source is wrong, xdelta3 stops with an error. Then [check the result](#checking-the-result).

## Checking the result

`apply_patch.bat` does this for you. If you patched by hand, run this in Windows PowerShell, in the folder that holds the new `.cia`:

```powershell
Get-FileHash "AAT-steam-enhanced-v1.0.3.cia" -Algorithm SHA256
```

It has to be this one, and the file has to be 386,208,768 bytes:

```
47279297b1bcbfd53beb38616c3fade74ff942078f5b431c1ea8232233a44252
```

If it isn't, don't install the file. See [More fixes](#more-fixes).

## Luma folder

This way skips dumping, decrypting and patching. Luma3DS loads two replacement files from your SD card when the game starts. The zip is about 115 MB, against 18 MB for the patch, because it holds a whole modified copy of the game's graphics archive and not just the differences. It only works on top of the installed US game. I have run it in an emulator, not on a real 3DS.

1. Have the original US game installed. If you already installed the patched `.cia`, you don't need this.
2. In Luma3DS, turn on **Enable game patching**: hold Select while the console boots, tick it, and press Start to save.
3. Download `AAT-steam-enhanced-v1.0.3-LayeredFS.zip` from the [release page](https://github.com/Akoi89/aat-3ds-steam-enhanced/releases/latest) and extract it.
4. Copy its `luma` folder to the root of your SD card, merging it with the `luma` folder that's already there. **Don't replace that folder.** It holds your other Luma files. You should end up with `luma/titles/0004000000138F00/romfs/pack.dat` and `pack.inc`.
5. Start the game. The title screen should say **Steam Enhanced v1.0.3**.

To update, copy the new `pack.dat` and `pack.inc` over the old ones. To go back to the original game, delete `pack.dat` and `pack.inc` from `luma/titles/0004000000138F00/romfs` and leave anything else there. Your saves aren't touched either way. The hashes of both files are in the zip's `README.txt`.

## More fixes

- "Target window checksum mismatch": the source isn't the file the patch was made from. Usually GodMode9 decrypted or trimmed the dump, or it was built with Build CIA (standard), or a patched version was installed when you dumped. [Dump it again](#getting-the-right-dump).
- The output has the right size but the wrong hash: don't install it. Check that you hashed the new file, and that the patch matches the [hash in the README](README.md#files). If both are right, the source is the problem.
- xdelta UI reports an error: check that the source and patch are the right files and that you can write to the output folder.
- The decryptor gave me a different file name, or no `.cci`: the name doesn't matter. If there's no `.cci` at all, check that you dumped the US eShop game, title ID `0004000000138F00`, as a CIA.
- The title screen doesn't say v1.0.3: check that the install finished and that you started the US trilogy, and, if you installed the patched `.cia`, rename any `luma/titles/0004000000138F00` folder, since its files load over the patched ones.
- The Luma folder does nothing: check that Enable game patching is on, that the folder is spelled exactly `luma/titles/0004000000138F00/romfs`, and that both `pack.dat` and `pack.inc` are in it.

Still stuck? Open an [issue](https://github.com/Akoi89/aat-3ds-steam-enhanced/issues) and tell me how you dumped the game and what the error said.
