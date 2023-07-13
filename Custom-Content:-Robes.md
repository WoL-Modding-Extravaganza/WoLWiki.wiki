# Creating a Robe (Outfit)
If you've skipped to this page and don't know how to make a mod, [you'll want to do that first lol](https://github.com/WoL-Modding-Extravaganza/WoLWiki/wiki/Mod-Creation:-First-Mod)

For this mod, we will be using LegendAPI to streamline content creation. If you haven't, you'll want to [add LegendAPI to your references](https://github.com/WoL-Modding-Extravaganza/WoLWiki/wiki/Mod-Creation:-The-Project-Environment#3-grab-any-mod-dependencies)

## Let's start with an example:
```csharp
OutfitInfo coolOutfitInfo = new OutfitInfo()
{
    name = "Cool Guy",
    outfit = new Outfit(
        "ModName::OutfitID", //newID
        1, //newColorIndex
        new List<OutfitModStat>
        {
            new OutfitModStat(OutfitModStat.OutfitModType.Health,
                              100, //addValue
                              0, //multiValue
                              0, //override value
                              false), //bool value
            // more OutfitModStats here
        })
};

LegendAPI.Outfits.Register(coolOutfitInfo);
```
Boom, we've just created an outfit.

Robes are so simple, that this one snippet of code might be enough by itself for you to figure it out.  
If you think you can handle this, go forth and create your own robes, and skip to [Not So Basics](#not-so-basics) below for more advanced robe creation.

# The Basics
Let's go line by line and see what's happening.

## OutfitInfo
We start by defining a new `OutfitInfo`:
```c#
OutfitInfo coolOutfitInfo = new OutfitInfo()
```
- `OutfitInfo` is a constructor class from LegendAPI that makes adding a robe to the game trivial. 
  - In it, we define a few fields to get our `Outfit` going:

First is the name:
```c#
    name = "Cool Guy",
```
- pretty self explanatory, this is the name that will show up in game.

Next is the Outfit itself:
```c#
    outfit = new Outfit(
```
- This is the actual outfit using the `Outfit` class from the game

## Outfit
```c#
    outfit = new Outfit(
        "ModName::OutfitID", 
        1, 
        new List<OutfitModStat>
        {
            new OutfitModStat(OutfitModStat.OutfitModType.Health, 100, 0, 0, false),
            // more OutfitModStats here
        }) 
```
This is pretty straightforward. We just use the game's constructor.  
Before continuing, try to do this part yourself, using only Visual Studio's intellisense. It should all be self explanatory based on the constructors' parameters.

```c#
        "ModName::OutfitID",
```
- The internal ID of the outfit. This is what the game uses to track your outfit.
- I recommend you preface your outfit ID with your mod name, to avoid conflicts if another mod adds a robe with the same ID

```c#
        1,
```
- Long story short, this is what color your robe is.
- There are 32 in the base game, but for general purposes you can stick to 0-19.
- *Yes, it is possible to add custom palettes, but it's not part of LegendAPI, and is more complex.*

## OutfitModStats
```c#
        new List<OutfitModStat>
        {
            new OutfitModStat(OutfitModStat.OutfitModType.Health, 100, 0, 0, false),
            // more OutfitModStats here
        }) 
```
The list of outfit mods.
- `OutfitModStat.OutfitModType.Health` is, as it sounds, the type of stat your outfit modifies
- `100, 0, 0, false` in order, these parameters are:
  - `float addValue (default: 0f)`
  - `float multiValue (default: 0f)`
  - `float overrideValue (default: 0f)`
  - `bool boolValue (default: false)`
  - Choose one of these values and change them from the default. The outfit will change your `OutfitModType` to the chosen value.
- In our example, we're modifying `OutfitModStat.OutfitModType.Health`, and setting `addValue` to `100`.
  - So this outfit adds 100 health.

More Examples:
```c#
new OutfitModStat(OutfitModStat.OutfitModType.Damage, 0, 0.1f, 0, false),
```
  - Modifying `OutfitModStat.OutfitModType.Damage`, setting `multiValue` to `0.1f`.
  - Think of your `multiValue` as a percentage modifier. So this would increase your damage by 10%.
```c#
new OutfitModStat(OutfitModStat.OutfitModType.Cooldown,0,-0.2f,0,false),
```
  - This will *reduce* cooldowns by 20%.

## Finally, Register your outfit
```c#
LegendAPI.Outfits.Register(coolOutfitInfo);
```
Ya done.

This will add your OutfitInfo to LegendAPI, and from there it'll handle the rest, adding your new Outfit to the game.

<img width="420" src="https://github.com/WoL-Modding-Extravaganza/WoLWiki/assets/53384824/8ab86fdf-03ae-46a8-a0a8-b8725ba1c962" />
<img width="320" src="https://github.com/WoL-Modding-Extravaganza/WoLWiki/assets/53384824/73ff5ddd-aede-4a2b-80d7-c2f89fd99f26" />

# Not So Basics
(to be continued)