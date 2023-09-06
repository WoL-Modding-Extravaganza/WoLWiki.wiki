# R2modman
The best way to install BepInEx and all your mods is to use R2modman or Thunderstore Mod Manager  
Download R2modman here https://thunderstore.io/package/ebkr/r2modman/, click the `Manual Download` button and you're good to go.

If you for some reason need to install BepInEx manually, here's how, but again, it's recommended you use a mod manager.

## BepInEx is a Mod Loader for Unity Games
It's what makes modding possible

## Manual Installation:
1. Download here: https://wizard-of-legend.thunderstore.io/package/Modding_Council/BepInExPack_of_Legend/
2. Double-click or extract the zip, and open the `BepInExPack_of_Legend` folder. You'll see these 3 items:  
![image](https://github.com/WoL-Modding-Extravaganza/WoLWiki/assets/53384824/3ae53a85-d59c-47ff-bd64-4c02d0b3ff5f)  
Keep this window open
3. Navigate to the Wizard of Legend game files
   1. Find Wizard of Legend in your steam library
   2. Right click > properties > Installed Files > Browse...
   3. The Wizard of Legend game files should open up
4. To install bepin, drag the 3 items from the .zip into the Wizard of Legend folder  
![image](https://github.com/WoL-Modding-Extravaganza/WoLWiki/assets/53384824/12ece79a-b142-458d-8711-2b47314384dd)
5. Run the game. If all is well, a BepInEx console should pop up.  
It'll look something like this, depending on the mods installed:  
![image](https://github.com/WoL-Modding-Extravaganza/WoLWiki/assets/53384824/4c740b5b-61f6-4f64-906a-481171465aff)

Now, bepin is installed. But for most mods to work, you'll also need HookGenPatcher

## HookGenPatcher
Most mods you see will rely on it.

In short, HookGenPatcher generates a file that mod developers use to make modding easier and more powerful. 

1. Download here: https://wizard-of-legend.thunderstore.io/package/Modding_Council/HookGenPatcher/
2. Double-click or extract the zip, and in the `patchers` folder you'll see these files:  
![image](https://github.com/WoL-Modding-Extravaganza/WoLWiki/assets/53384824/766ee458-09cc-4927-9894-366fff79d5a3)
3. Now that you've just installed BepInEx, navigate to `BepInEx\patchers`
4. Drag the HookGenPatcher files into this folder  
(note: it is important that you install this mod into the `patchers` folder. This is different from how most other mods are installed. They will usually go into the plugins folder)

You're ready to start modding!

## Installing Mods
- Head on over to https://wizard-of-legend.thunderstore.io/ and download any mods you like.  
- For the most part, installing mods will be as simple as downloading them, grabbing a .dll file and putting it in the `plugins` folder.
- Once you've done this, simply run the game. 

## Halp
*My mod(s) isn't working!*
- Some mods have dependencies on other mods. 
  - On thunderstore, you'll see a section titled `This mod requires the following mods to function`.
  - Make sure those are installed before you install your mod.
- Some mods will come bundled with additional files. For these mods, it is recommended to create sub-folders in your `plugins` folder to keep these files in one place.

If you have questions or this guide is insufficient, head over to the `#modding-extravaganza` channel in the [Wizard of Legend Discord](https://discord.com/invite/wizardoflegend).

Happy Modding!