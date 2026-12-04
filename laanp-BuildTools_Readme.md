laanp-BuildTools_v1_w261_P.pak
----------------------------------------------------------------------
Mod Version: 1

Compatible with Icarus Version: Rev. 3.0.39.161024 (Week: 261)

## Description:
Mod that provides a tool to transform, rotate, resize Buildables or Deployables in the game. 

## Mod Details:
- This mod works in single player mode, as well as hosted multiplayer & dedicated server environments.
- Mod is accessible in the player crafting menu.
- Place the mod in your quickbar and activate it, then LMB while pointing at any buildable or deployable object to bring up the menu. 
- Enter values or drag the slider positions to change the object's attributes, cancel button to undo.

## Known Bugs/Issues/Notes:
Deployables:
- Moving, rotating & resizing Deployables is solid and will always work and be saved in the game.
- Generally, rotating & resizing Buildables is pretty stable.
- If moving a deployable, be aware that if the foundation actor (usually a floor piece) that the deployable is originally set upon is deleted, the moved deployable will drop as an overflow bag, with the deployable in it. This is normal gameplay behaviour, even though you moved the deployables location.

Buildables:
- Moving Buildables can be buggy with the following side-effects:
  - Building pieces missing upon prospect reload.
  - Building pieces break upon prospect reload, after structural checks, or destruction of anchor building piece after move. 
  - Always save and reload on greater frequency, to check buildable moves are sticking!
  - Moving powered or water connected devices, does not affect their operation or connection status!... until their original puck connection is deleted.
 

## Installation Details

### Client (Local) machine:
Make sure Icarus has been shutdown, 
Place all your mod files (*.pak) in the game mods folder located here:

(drive):\Program Files (x86)\Steam\steamapps\common\Icarus\Icarus\Content\Paks\mods

if the ...\mods directory does not exist, create it.

If you are playing multiplayer where one person is hosting, Use the exact same mods
on everyone's PC, or else run the risk of weird stuff happening.
Usually the hosting player settings/mods will override anything running on the local client machine(s), but match the mods to stay out of trouble.

### Dedicated Server machine:
Make sure Icarus has been shutdown, 
Place all your mod files (*.pak) in the dedicated server game mods folder located here:

(drive):\<IcarusServerFolder>\Icarus\Content\Paks\mods

NOTE - Replace (drive):\<IcarusServerFolder>\ with the applicable location you installed your Icarus Dedicated Server app.

if the ...\mods directory does not exist, create it.

Use the exact same mods on both server and client machine or else run the risk of weird stuff happening.
Usually the server settings/mods will override anything running on the local client machine(s), but match the mods to stay out of trouble.


## Disclaimer
- Backup and save all user data before installing or using any mods.
- Use at your own risk.
- This mod may not be compatible with other mods, refer to the Mod Details for further mod information, and "laanp_mod_compatibility_matrix.pdf". 
- Ensure you are running the latest version of this mod with the latest version of Icarus.  Hint: the _w84_ in the mod file name means mod is compatible with Week 84 Icarus release.  
  The _v1...2 etc in the mod file name refers to mod enhancements or fixes within the same week release. 
- Some mods change inventory/bench/storage cabinets slot sizes, as well as slot stack sizes.  
  If you have a prospect with these mods running, and had filled extra slot capacities in your inventory/bench/storage cabinets, be warned that loading this prospect without the mods will result in some lost material and resources. 
- Feel free to drop me any ideas for mod changes/suggestions, or custom mod requests.
- Feel free to re-distribute this mod provided recipients are directed to this Readme for mod credits and are aware of this Disclaimer and Known Bugs
- Feel free to unpack and reassemble with your modding tools, but if repacking and distributing, remove my "laanp" name from any distribution material,
   and make sure you acknowledge credit to any contributing modders.

## How To Contact Me:

- Discord: laanp
- Youtube Channel: [Icarus - First Cohort - BaseBuilding](https://www.youtube.com/channel/UCQWq0BjD4mnUkAZgRwwigNQ) 

Enjoy Prospectors!






































































































































































































































































































































































