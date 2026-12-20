# Wild Arms Alter Code: F Voice Restoration Patch

The Wild Arms Alter Code: F Voice Restoration patch restores the in-game field and battle voices that were present in the Japanese release of the game. Although the voices were cut when the game was localized for North America, all of the voice data was left in the game files. The patch simply re-enables playback of the voice data. In addition, the patch restores the Voice option in the System menu (which allows for toggling voices for individual characters) and all 10 Ex. File voice collections. As a result of the voice collections being restored, the patch also re-arranges the entries in the Ex. File illustration galleries to match the Japanese release.

This patch does not restore the songs that had their vocals removed. However, it is compatible with the copypaste-kyun's [Restored Vocal Songs patch](https://archive.org/details/wild_arms_acf_restored_vocals_patch) if you wish to restore both the song vocals and in-game voices. 

## Requirements

- Your own copy of the original, unmodified game ISO.
- A xdelta patching tool such as [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher).

## ISO Information

The patch must be applied to an unmodified game ISO matching the following checksum:

- **Game:** Wild Arms Alter Code: F
- **Region:** NTSC-U
- **MD5:** `5F6ADDCE3C0AD231FD2AD410ED7DDCB9`
- **SHA-1:** `060F0E437B4E5A63C78A59C242227327D0A4EBA8`

## Installation

There are two versions of the voice restoration xdelta patch file. You only need to apply one of them. The xdelta file you choose depends on whether or not you also want to restore the song vocals using copypaste-kyun's patch. **Follow one of the two instructions below.**

### If you want to restore ONLY the in-game voices:
You only need to apply the voice restoration patch.
1. Download `Wild_Arms_Alter_Code_F_Voice_Restoration_For_Original_ISO.xdelta` from the [Releases](../../releases/latest) page. 
2. Apply this xdelta file to the unmodified game ISO using your xdelta patching tool.

### If you want to restore BOTH the song vocals and in-game voices:
You will need to apply the song vocals patch first, followed by the voice restoration patch second.
1. Download `Wild Arms Alter Code - F (U) Restored Vocal Songs.xdelta` by copypaste-kyun from the [Internet Archive](https://archive.org/details/wild_arms_acf_restored_vocals_patch).
2. Apply this xdelta file to the unmodified game ISO using your xdelta patching tool.
3. Download `Wild_Arms_Alter_Code_F_Voice_Restoration_For_Songs_Patched_ISO.xdelta` from the [Releases](../../releases/latest) page. 
4. Apply this xdelta file to the patched game ISO produced in step 2.
