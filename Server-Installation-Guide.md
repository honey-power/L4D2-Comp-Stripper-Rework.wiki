[<- (Previous) Setup Guide](https://github.com/Derpduck/L4D2-Comp-Stripper-Rework/wiki/Setup-Guide) |
 [Stripper:Source Guide - Basics (Next) ->](https://github.com/Derpduck/L4D2-Comp-Stripper-Rework/wiki/Stripper:Source-Guide-(Basics))

## Global Changes
Some files in the Stripper rework apply global changes that are not config dependent as they are not gameplay related, as such the following files can replace the existing files on your server:
* `addons/sourcemod/configs/saferoominfo.txt`
* All files in: `scripts/vscripts/`

## Installing Stripper Rework Globally
This section will cover how to install the Stripper rework as the default Stripper config that always loads on your server. If you are looking for instructions to add the Stripper rework to your config see the **[next](https://github.com/Derpduck/L4D2-Comp-Stripper-Rework/wiki/Server-Installation-Guide#adding-stripper-rework-to-configs)** section.<br>
If your server always auto-loads a config that is set up through **[SirPlease/L4D2-Competitive-Rework](https://github.com/SirPlease/L4D2-Competitive-Rework)**, see the next section also.

### cfg/cfgogl/
Depending on how your server loads confogl you will need to place the `mapinfo.txt` file found in this folder in one of the following locations, replacing the existing `mapinfo.txt` file if it exists:
* `addons/sourcemod/configs/confogl/`
* `addons/sourcemod/configs/l4d2lib/`
* **OR** wherever you previously loaded `mapinfo.txt` from

The `boss_spawns.cfg` and `spit_block.cfg` files found in `cfg/cfgogl/` are loaded by adding the following commands to your server's config files:
* `exec cfgogl/boss_spawns`
* `exec cfgogl/spit_block`

### cfg/stripper/
Add the files located in `cfg/stripper/` on this repo to `left4dead2/addons/stripper/`.


## Adding Stripper Rework To Configs
This section will cover adding the Stripper rework to your competitive config.

The files found in this repo are already located in the correct folders for integration with competitive configs, however to get the changes to load with a config the files need to be within that config's folders.

### cfg/cfgogl/
Create a folder for your config within `cfg/cfgogl/` and add the `mapinfo.txt` file found on this repo to the folder, overwriting the existing file.<br>
For example: `cfg/cfgogl/zonemod/`<br>
This file defines the map distance points and tank spawn blocking values.

The `boss_spawns.cfg` and `spit_block.cfg` files found in `cfg/cfgogl/` are loaded by replacing the relevant sections in your config's `shared_settings.cfg` file with:
* `exec cfgogl/boss_spawns`
* `exec cfgogl/spit_block`

This allows these fixes to be applied universally to all configs as a set of map changes, rather than config specific modifications.\
For configs that want to use different settings, add a copy of these files to your config's folder and load them through the same method in the `shared_settings.cfg` file with the corrected file path.

### cfg/stripper/
Create a folder for your config within `cfg/stripper/` and add the `global_filters.cfg` file found on this repo to it.<br>
For example: `cfg/stripper/zonemod/`

Add the `cfg/stripper/maps/` folder found on this repo to the same folder.<br>
For example: `cfg/stripper/zonemod/maps/`