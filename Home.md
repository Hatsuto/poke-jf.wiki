# About `poke-jf`

This is my personal repository for my solo ROMhack project. Currently in the process of importing progress over from a less maintained version of the project, to be cleaned up for properly maintaining this long-term alongside pret and rh-hideout's development progress. More details to come!

# Base branch alterations to pokeemerald-expansion
The base branch does not include content specific to this game (maps, scripts, etc.) with the exception of fakemon and other custom graphics. The intention of the base branch is that it can be reused wholesale for a completely new script and setting, with all my QoL and custom changes included in the final hack.

## Major changes
- Vanilla emerald sprites swapped for FRLG-style
- Mugshot routine manually altered to allow for customized full-res portraits. Support for this also added to trainerproc
- Custom fakemon data (stats, dex entries, etc.) and new graphical assets (trainers, tilesets) added

## Minor adjustments
- porymap compile tools added to make
- Added a few common movement routines and specials
- Some tilesets altered to make better use of free metatiles
- New trainer battle type `trainerbattle_no_whiteout` customized a bit from `trainerbattle_earlyrival`

# Repo organization

```
 [rh-hideout/pokeemerald-expansion]
 ⠀⠀        ⠀⠀⠀⠀⠀│
 ⠀⠀        ⠀⠀⠀ master
 ⠀⠀        ⠀⠀⠀⠀⠀│
 ⠀⠀        ⠀⠀⠀⠀base
 ⠀        ⠀⠀⠀⠀⠀⠀├────────┬──────────────┐
 ⠀⠀⠀        ⠀⠀⠀⠀│⠀⠀⠀⠀feature/X⠀⠀⠀⠀asset/Y
 ⠀⠀        ⠀⠀⠀⠀⠀│
 ⠀⠀⠀        ⠀⠀⠀main
 ⠀⠀⠀        ⠀⠀⠀⠀│
 ⠀⠀⠀        ⠀release/x.y.z
 ⠀⠀        ⠀⠀⠀⠀⠀├───────────┐
 ⠀⠀⠀        ⠀⠀x.y.z/X⠀⠀⠀x.y.z/Y
 ```
 
> - __**master**__: direct fork, local snapshot of `rh-hideout/pokeemerald-expansion` used for updating
> - __**base**__: branched off `master`, mainly a vanilla emerald expansion ROM with additional custom assets and scripts
> - __**feature/xx**__ and __**asset/xx**__: development branches on individual baseline changes on top of the base ROM
> - __**main**__: Contains the most up-to-date development version of the ROM, with all game content (story, gameplay, etc.) altered from the original Emerald ROM
> - __**release/x.y.z**__: stable release "versions" just to track changes or break up a release logically. Major `x` versions reserved for "demo" releases, while minor `y` versions contain significant changes within a release.

# Additional Credits
### ghoulslash
- [Custom Battle Mugshots tutorial](https://github.com/pret/pokeemerald/wiki/Custom-Battle-Mugshots)
### Various Pokecommunity
- [FRLG-style RSE overworld sprites](https://www.pokecommunity.com/threads/gen-3-ow-r-s-e-overworlds-to-fr-lg-style-conversions-and-etc.436714/#post-10408255) by Poffin_Case
- [Accurate Fire Red Overworld Sprites](https://www.pokecommunity.com/threads/fire-red-overworld-sprite-resource.407124/) by various (compiled by kalarie)
- [Nurse trainer sprite](https://www.pokecommunity.com/threads/the-ds-style-64x64-trainer-sprite-resource.308798/page-3#post-10350075) edited from BW by tdit
- [Character customization resources](https://www.pokecommunity.com/threads/character-customization-resources.421381/) templates by Coffee Cup