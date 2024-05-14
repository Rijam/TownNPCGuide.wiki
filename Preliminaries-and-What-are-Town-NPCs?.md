## Preliminaries

This guide is meant to help you create your own Town NPC in your tModLoader mod. You can read through each guide sequentially or skip around to the sections that you need.

This guide is not a C# fundamentals guide. Basic C# and programming knowledge is expected from you in this guide. You don't need to be a professional programmer, but grasps of basic computer science concepts will aid you greatly not only when following this guide, but also when you are making the rest of your mod. There are many free online tools that you can use to learn C# and general programming.

This guide also assumes you are using an [IDE](https://github.com/tModLoader/tModLoader/wiki/Why-Use-an-IDE) such as [Visual Studio](https://github.com/tModLoader/tModLoader/wiki/Developing-with-Visual-Studio), [Visual Studio Code](https://github.com/tModLoader/tModLoader/wiki/Developing-with-Visual-Studio-Code), or [Rider](https://github.com/tModLoader/tModLoader/wiki/Developing-with-Rider) and using your mod's `.csproj` (or `.sln`). Using and IDE will greatly speed up development and help you as you create your mod. For example, this guide will give you many code snippets that require additional [`using` directives](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/using-directive). Using and IDE can automatically add those for you. Or if it doesn't do it automatically, it will tell you which ones you need to add.

## Useful Links

There are many other useful resources available.

* [tModLoader Wiki](https://github.com/tModLoader/tModLoader/wiki) The tModLoader wiki. Learn all about making mods here such as creating items and projectiles.
  * [tModLoader Wiki: Localization](https://github.com/tModLoader/tModLoader/wiki/Localization) Localization is used a lot when creating mods. Learn more about it here.
  * [tModLoader Wiki: Conditions](https://github.com/tModLoader/tModLoader/wiki/Conditions) Conditions are used for a Town NPC's shop. Learn more about them here.
  * [tModLoader Wiki: Autoloading](https://github.com/tModLoader/tModLoader/wiki/Basic-Autoload) Learn how tModLoader automatically loads textures for you and other automatic things.
* [tModLoader Example Mod (stable branch)](https://github.com/tModLoader/tModLoader/tree/stable/ExampleMod) Example Mod has many examples that you can learn from.
  * [Example Person](https://github.com/tModLoader/tModLoader/blob/stable/ExampleMod/Content/NPCs/ExamplePerson.cs) Example Mod's Town NPC.
  * [Example Traveling Merchant](https://github.com/tModLoader/tModLoader/blob/stable/ExampleMod/Content/NPCs/ExampleTravelingMerchant.cs) Example Mod's Traveling Merchant.
  * [Example Bone Merchant](https://github.com/tModLoader/tModLoader/blob/stable/ExampleMod/Content/NPCs/ExampleBoneMerchant.cs) Example Mod's Skeleton Merchant.
* [Terraria Wiki](https://terraria.wiki.gg/wiki/Terraria_Wiki) Has detailed pages for pretty much anything vanilla Terraria related.
  * [Terraria Wiki: Data IDs](https://terraria.wiki.gg/wiki/Data_IDs) Find the internal IDs for vanilla things.
  * [Terraria Wiki: NPCs](https://terraria.wiki.gg/wiki/NPCs) Information about Terraria's Town NPCs.
* [tModLoader Discord server](https://github.com/tModLoader/tModLoader) Head to the `#mod-programming-help` to help from other modders. C# knowledge and IDE usage are expected, and you will likely be told to learn C# if you don't know or to use an IDE if you aren't.

## What are Town NPCs?
Town NPCs are the non-player characters that will generally live in homes, can be spoken to, reduce enemy spawn rates, offer a service to the player, and can attack enemies.

Most players will refer to these characters as simply "NPCs", but that is ambiguous in the context of the Terraria code and Terraria modding. In the context of modding, many things are NPCs such as enemies, bosses, critters, and even some 'projectiles'. This guide will refer to the type of NPCs described above as *Town NPCs*. Other names include "Townies" and "Villagers". "Friendly NPCs" is not adequate enough because critters are also friendly.

***
* Previous page: [Home](Home)
* Next page: [Spriting](Spriting)
***