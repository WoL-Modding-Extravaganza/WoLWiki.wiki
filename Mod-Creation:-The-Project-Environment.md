This guide will go over how to start a new mod for Wizard of Legend from scratch:
 - Creating visual studio class library
 - Adding the necessary project references
 - Writing a BepInEx Plugin

# Creating Visual Studio Class Library
0. If you haven't already, download [Visual Studio Community](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&rel=16).
1. Start Visual Studio, and create a C# Class Library (.NET Framework) 
2. Choose the `Project name` you wish, the `Location` you wish
3. For `Framework`, choose `.NET Framework 3.5`.
4. You're well on your way! Optionally, if you plan to upload this to a git repo, download a [.gitignore](https://github.com/github/gitignore/blob/master/VisualStudio.gitignore) for visual studio and place it in your project folder

# Adding the Necessary Project References
If you want to skip this section, [download the lib folder here](https://github.com/WoL-Modding-Extravaganza/Plugin-Example-Guide/tree/main/WolModExample). All the necessary references should be ready to go.  
If you want (or, for any reason, need) to grab the references yourself:
1. Create a folder in your project directory called `lib`. 
2. Assuming you've installed BepInEx and have run the game modded (if not, download BepInEx [Here]())  
Navigate to the folder `BepInEx/core`, and copy all the files in there to your `lib` folder.
3. Assuming you've run the game with HookGenPatcher (if not, download [Here](), install, and run the game once)  
Navigate to `BepInEx/plugins/MMHOOK` folder and copy the `MMHOOK_Assembly-CSharp.dll` to your `lib` folder.
4. Navigate to your game's executable folder. Go to `Wizard of Legend\WizardOfLegend_Data\Managed` and copy over `UnityEngine.dll` and `UnityEngine.UI.dll` to your `lib` folder.

You only need one more dll to reference, but for that you're going to need to publicize

### Publicizing Assembly-CSharp.dll
The reason we do this is to access the game code's private fields in our mods. This opens many doors for our mods without the need of something like reflection.
1. Download [NStrip](https://github.com/bbepis/NStrip/releases).
2. Download latest release and unzip.
3. Open console command in the folder where you unzipped.
4. Run the command `.\NStrip.exe -p -cg -cg-exclude-events -remove-readonly <FULL_PATH_TO_MANAGED_FOLDER/Assembly-CSharp.dll>`.
5. This should spit out a new .dll with all the method bodies stripped, and fields publicized.
6. Finally, add this new .dll to your `lib` folder.

### Adding the References to Your Project
With all the assemblies gathered, you can now add them all to your project's references
1. Back in Visual Studio, find the solution explorer on the right. Under your CSharp project, right click `References` and choose `Add Reference...`   
![image](https://github.com/WoL-Modding-Extravaganza/WoLWiki/assets/53384824/4ce1ca83-97ae-4a05-bdda-dad7eb56d96b)
2. Navigate to your `lib` folder, and add all .dll files

In order to use the publicized `Assembly-CSharp.dll`, you need to have these lines anywhere in your codebase:
```csharp
using System.Security;
using System.Security.Permissions;

[assembly: SecurityPermission( SecurityAction.RequestMinimum, SkipVerification = true )]
```
For organization, I usually create a new file called `ModAccess.cs` with only these lines.

# Writing a BepInEx Plugin
This is where basic knowledge of classes, functions, and attributes in C# will come into play. If you do not have that, it should be quite easy to get online.
- Your CSharp Project in Visual Studio usually starts with a base class called Class1.cs.  
- Rename this class to whatever you like, conventionally ending in `Plugin` (For example `MyCoolModPlugin`)
- Make this class inherit from `BaseUnityPlugin`
- Add the `BepInPlugin` attribute

I am out of time and will have to put a pin in this section until later.  
For now, you can refer to the overly commented [WolModExamplePlugin.cs](https://github.com/WoL-Modding-Extravaganza/Plugin-Example-Guide/blob/main/WolModExample/WolModExamplePlugin.cs).  
Take a look at the `BepInPlugin Notes` and the `BaseUnityPlugin Notes` regions.

Now, for more info on writing your mods, continue to the [First Mod](https://github.com/WoL-Modding-Extravaganza/WoLWiki/wiki/Mod-Creation:-First-Mod#the-code) guide.  
If you'd like to create Relics (Items) or Robes (Outfits), refer to the LegendAPI page(s) on this wiki.

Good luck and have fun!

