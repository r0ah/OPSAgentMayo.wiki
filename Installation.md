## Requirements ##

* This mod requires the latest patch per version. The US requires **Patch 1.22** while the JP version requires **Patch 1.23** and the **ENPatch** (see [[Downloads]]).

* [rePatch](https://github.com/dots-tb/rePatch-reDux0/releases/latest)

## US ##

To install simply extract archive using WinRAR or 7Zip and copy the extracted files to `ux0:rePatch/PCSA00147/**patch_v0121**`.

## JP ##

* First you have to download the ENPatch. Check the [[Downloads]] for the link.

* Extract ENPatch using WinRAR or 7Zip

* Copy the extracted files to `ux0:rePatch/PCSC00054/**patch_v0120**`

* Once copying is finished, delete the following files from `ux0:rePatch/PCSC00054/`:

    * `patch_v0120_cmn.eaf`

    * `patch_v0120_jpn.eaf`

    * `patch_v0120_rgn_japan.eaf`

* Next is to install the OPSAgentMayo mod, extract and copy the mod files to the same location `ux0:rePatch/PCSC00054/**patch_v0120**`. It is very important that you overwrite the existing files.

> **Note** Installation for the JP version is a bit complicated compared to the US version. To install the mod you first have to download the ENPatch or it wouldn't work simply because the game will always prioritize the EAF (archived file) over the loose files which this mod is composed of. The latest patch for JP is 1.23 and the folder **patch_v0120** contained a file called **cmn.eaf**. A CMN is like a master file so pasting the mod file into that folder won't work. Like I said, the game will always load the EAF file (if the file exist in the archive) over the loose file. For those wondering why the need to delete the 3 EAF file. The answer is, all the files contained within the 3 EAFs have been extracted and compiled as one big loose files. Sorry if this is not coherent, english is not my first language.	

## EU ##

I don't know about EU. I don't have that version so I can't test it. The game will always prioritize the EAF files over the loose files so unless I can check the EU file structure I can't say for certain that this mod will work.
