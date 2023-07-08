# Creating a Robe (Outfit)
If you've skipped to this page and don't know how to make a mod, you'll want to do that first lol

For this mod, we will be using LegendAPI to streamline mod creation.
You'll want to [add LegendAPI to your references]()

## Let's start with an example:
```csharp
OutfitInfo coolOutfitInfo = new OutfitInfo()
{
    name = "Cool Guy",
    outfit = new Outfit(
        "ModName::OutfitID", 
        1, 
        new List<OutfitModStat>
        {
            new OutfitModStat(OutfitModStat.OutfitModType.Health,100,0,0,false),
            // more OutfitModStats here
        })
};

Outfits.Register(coolOutfitInfo);
```
Boom, we've just created an outfit.

Let's go line by line and see what's happening.
# The Basics
### The OutfitInfo
We start by defining a new`OutfitInfo`:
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
### The Outfit
```c#
    outfit = new Outfit(
        "ModName::OutfitID", 
        1, 
        new List<OutfitModStat>
        {
            new OutfitModStat(OutfitModStat.OutfitModType.Health,100,0,0,false),
            // more OutfitModStats here
        }) 
```
This is pretty straightforward. We just use the game's constructor.  
Before continuing, try to do this part yourself, using only Visual Studio's intellisense. It should all be self explanatory based on the constructors' parameters.

```c#
        "ModName::OutfitID", 
```
- The internal ID of the outfit. This is what the game uses to track your outfit.

```c#
        1,
```
- Long story short, this is what color your robe is.
- There are 32 in the base game, but for general purposes you can stick to 0-19.
- *Yes, it is possible to add custom palettes, but it's not part of LegendAPI, and is more complex.*

### The OutfitModStats
```c#
        new List<OutfitModStat>
        {
            new OutfitModStat(OutfitModStat.OutfitModType.Health,100,0,0,false),
            // more OutfitModStats here
        }) 
```
- The list of outfit mods.
- `OutfitModStat.OutfitModType.Health` is, as it sounds, the type of stat your outfit modifies
  - `100, 0, 0, false` in order, these parameters are:
    - `float addValue (default: 0f)`
    - `float multiValue (default: 0f)`
    - `float overrideValue (default: 0f)`
    - `bool boolValue (default: false)`
    - Choose one of these values and change them from the default. The outfit will change your `OutfitModType` to the chosen value.
  - In our example, we're modifying `OutfitModStat.OutfitModType.Health`, and setting `addValue` to 100.
    - So this outfit adds 100 health.
### Finally, Register your outfit
```c#
LegendAPI.Outfits.Register(coolOutfitInfo);
```
Ya done.

This will add your OutfitInfo to LegendAPI, and from there it'll handle the rest, adding your new Outfit to the game.

# Not So Basics
(to be continued)