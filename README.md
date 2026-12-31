# Banjo-Tooie ReCaged

**Tap F4 to switch between original and ReCaged graphics while playing.**

Banjo gets the grin. Kazooie gets the scream. The scenery gets both, plus two more expressions. One mod now handles the character models and the texture pack.

**Private beta · v0.3.0 · Windows x64 · 57 MB**

## Installation

Set up [Banjo-Tooie: Recompiled](https://github.com/Vidanox/BanjoTooieRecompiled/releases) with your own US 1.0 ROM. Testing used version 1.0.2 of the port.

1. In the launcher, choose **Mods → Open Mods Folder**. Keep that folder open and close the game.
2. Download **Banjo-Tooie-ReCaged-v0.3.0-Windows.zip** from [Releases](../../releases). Extract its contents directly into the mods folder. You should see `Banjo-Tooie-ReCaged.nrm` and `ReCagedLive.dll` side by side. Installing the NRM alone will fail.
3. Run **Enable-F4.cmd** once with both games closed. It backs up the adjacent `graphics.json` before enabling developer shortcuts. For manual setup, set `"developer_mode": true` in that file instead. This also enables RT64's other developer shortcuts, including F1 for the inspector.
4. Restart the launcher, enable **Banjo-Tooie: ReCaged** in Mods, and start playing. Tap **F4** with the game focused. The first press restores original graphics. Press again to bring back ReCaged. The game starts in ReCaged mode each session.

**Upgrading from an early build?** Close the game first. Move both `Tooie-Heads.nrm` and `Tooie-ReCaged.nrm` out of the mods folder. The combined mod replaces both. Running the old heads mod alongside it can cause conflicts. Keep a backup if you want to roll back. Replace any earlier copy of `Banjo-Tooie-ReCaged.nrm` too.

F4 controls all RT64 texture packs. Disable other visual mods for a clean comparison. Use the dedicated F4 key or Fn+F4 on media keyboards. Avoid Alt+F4, which closes the game. If F4 does nothing, check developer_mode with the game closed and restart. To undo setup, remove both mod files and restore your previous developer_mode value.

## Settings

Change these in the mod menu and restart the game.

- **Custom Cage heads** replaces the heads on supported Banjo and Kazooie models. Turn it off to keep the texture pack alone.
- **HD textures** enables scenery and high-resolution face textures. Turn it off to keep the custom heads with their fallback textures.

## Troubleshooting

If the mod is missing, confirm you installed the file for Banjo-Tooie and restart the launcher. If graphics look wrong, try disabling other texture and character mods. Tap F4 to compare in place. To unload the mod entirely, disable it and restart.

Some textures stretch on curved surfaces. Some models and transformations retain their original geometry. Testing covered startup and selected scenes. Full playthrough testing is still pending.

Report issues with the game area, port version and steps to reproduce. Please leave ROMs and game files out of reports.

[Release notes](CHANGELOG.md) · [SHA-256 checksum](SHA256SUMS.txt)

Unofficial fan parody using AI-generated portraits. No affiliation with or endorsement by Nicolas Cage, Rare, Nintendo or Microsoft. No ROM, game executable or soundtrack included.
