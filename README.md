<div align="center">

# Banjo-Tooie · ReCaged

**Nicolas Cage returns as Banjo and Kazooie. This time he also plays the Isle o’ Hags.**

[**Download the Windows ZIP · v0.3.0 · 57 MB**](https://github.com/mcd77/Banjo-Tooie-ReCaged/releases/download/v0.3.0/Banjo-Tooie-ReCaged-v0.3.0-Windows.zip) · [Release notes](CHANGELOG.md) · [Checksums](SHA256SUMS.txt)

![The original title screen on the left and a hillside covered in Cage portraits on the right](comparison.jpg)

<kbd>F4</kbd> **Original ⇄ ReCaged** · Same save, same scene, no restart.

</div>

The mod adds custom 3D heads for Banjo and Kazooie and four HD portraits across the world. It leaves your ROM unchanged.

## Before you install

You’ll need **Windows x64**, your own **Banjo-Tooie US 1.0 ROM**, and [Banjo-Tooie: Recompiled v1.0.2](https://github.com/Vidanox/BanjoTooieRecompiled/releases/tag/v1.0.2). That’s the port version we tested. If you’re starting from scratch, extract `BanjoTooieRecompiled-windows-x64.zip` into its own folder, launch the port, select your ROM, and confirm the unmodded game starts.

> [!IMPORTANT]
> Get **`Banjo-Tooie-ReCaged-v0.3.0-Windows.zip`** from the [release assets](https://github.com/mcd77/Banjo-Tooie-ReCaged/releases/tag/v0.3.0). GitHub’s **Source code** archives don’t include the playable mod. The ZIP includes an unsigned native Windows DLL that runs inside the game. To verify your download, run `Get-FileHash .\Banjo-Tooie-ReCaged-v0.3.0-Windows.zip -Algorithm SHA256` in PowerShell from your download folder and compare the result with the ZIP entry in [SHA256SUMS.txt](SHA256SUMS.txt).

## Install in four steps

1. **Find the right folder.** Open **Mods → Open Mods Folder** in the Banjo-Tooie launcher. Leave that folder open in Explorer and close both Banjo games and launchers.
2. **Extract all four files** directly into that `mods` folder. If you’re upgrading, back up the old files outside `mods` first. Move both `Tooie-Heads.nrm` and `Tooie-ReCaged.nrm` out of the folder. The current mod combines both features. Replace any older copy of `Banjo-Tooie-ReCaged.nrm` and `ReCagedLive.dll` together.
3. **Enable F4.** Double-click `Enable-F4.cmd` in `mods`. Look for **F4 enabled** or **F4 is already enabled**. This game has its own settings, so repeat setup even if you’ve installed the other ReCaged mod.
4. **Start playing.** Reopen the launcher, go to **Mods**, enable **Banjo-Tooie: ReCaged**, and choose **Start Game**.

Your folder should look like this. The game creates `graphics.json` **one level above** `mods`.

```text
Game settings folder
├── graphics.json
└── mods/
    ├── Banjo-Tooie-ReCaged.nrm
    ├── ReCagedLive.dll
    ├── Enable-F4.cmd
    └── INSTALL.txt
```

Keep the `.nrm` intact and the DLL beside it. Installing only the `.nrm` through the launcher or leaving the files inside an extra ZIP-named folder will break loading.

<details>
<summary><strong>What the setup script changes · Manual setup</strong></summary>

The script backs up `graphics.json` before changing `developer_mode` to `true`. If it’s already enabled, the script leaves the file alone. This enables RT64’s other developer shortcuts too, including **F1** for the inspector.

Prefer to skip the script? Close the games, back up `graphics.json`, open it in a text editor, and change `"developer_mode": false` to `"developer_mode": true`. Keep the existing comma if there is one. Save and relaunch.

</details>

## Try the switch

Start a game with the default options. Find a spot where you can see Banjo and the scenery together.

| Action | What you should see |
| --- | --- |
| Start the game | ReCaged heads and scenery on supported models |
| Tap <kbd>F4</kbd> | Original heads and textures in the same scene |
| Tap <kbd>F4</kbd> again | Cage returns |

On some laptops use <kbd>Fn</kbd> + <kbd>F4</kbd>. **Alt + F4 closes the game.** F4 switches all RT64 texture packs, so disable other visual mods for a clean comparison.

## Customize the mod

Open **Mods → Banjo-Tooie: ReCaged**. Restart after changing settings. The live F4 switch works without a restart.

| Setting | Default | What it does |
| --- | --- | --- |
| Custom Cage heads | On | Replaces Banjo’s and Kazooie’s heads on supported models. Turn this off for textures alone. |
| HD textures | On | Loads scenery and high-resolution portraits. Turn this off to keep the heads with lower-resolution textures. |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| The mod is missing | Reopen **Open Mods Folder** from the correct game. Check the folder layout above, then restart the launcher. |
| Missing DLL or load error | Extract the matching `.nrm` and `ReCagedLive.dll` from the same Windows ZIP. Check for duplicate versions. |
| Setup can’t find `graphics.json` | Run the unmodded game once, close it, and check the parent of the launcher’s `mods` folder. |
| F4 does nothing | Focus the game window, try Fn + F4, and verify `developer_mode` in this game’s settings with the game closed. Restart after editing. |
| Only some graphics change | Check the head and HD settings above. Disable other character and texture mods. Some transformations retain their original geometry. |

**To uninstall**, disable ReCaged, close the game, and remove the mod’s `.nrm` and DLL. Remove the setup script and install notes if you no longer need them. Restore your previous `developer_mode` value if you changed it.

**Found a bug?** [Open a report](https://github.com/mcd77/Banjo-Tooie-ReCaged/issues/new?template=bug.yml) with the area, port version, active mods, and steps to reproduce it. Please leave ROMs and game files out of reports. Testing covered selected scenes and live switching. A full playthrough is still pending.

---

## Disclaimer

**Banjo-Tooie ReCaged is a free, noncommercial fan parody.** We make no money from this mod. It uses AI-generated portraits of Nicolas Cage for comedic effect.

We claim no rights to Nicolas Cage’s name, image, or likeness. We claim no ownership of the original game, its characters, artwork, music, logos, or trademarks. Those rights remain with their respective owners.

This project is independent. Nicolas Cage, Rare, Nintendo, and Microsoft are not affiliated with it and have not sponsored or endorsed it.

The download includes no ROM, game executable, or soundtrack. You’ll need your own copy of the game to play.
