Right now, our Town NPC Happiness is only affected by crowding/solidarity and has messed up text when we ask them about it. Let's add some Happiness to our Town NPC!

# Happiness Basic Concepts

If you are unfamiliar with how the Happiness system works, here are some basics:
* Town NPCs can **love**, **like**, **dislike**, and **hate** living in **biomes** and living by **other Town NPCs**.
* Town NPCs automatically **hate** living in the Corruption, Crimson, or Dungeon.
* Living in favorable locations and with favorable people will decrease the cost of their shop items and increase the sell value of items.
* If the Town NPC is very happy, they will automatically sell the Pylon for the biome they are in. (Actually it's based on which biome the player is in, as mentioned before.)
* In vanilla, all Town NPCs **like** the **Princess**. The Princess also loves all other Town NPCs.
* In vanilla, all Town NPCs only **like** or **dislike** biomes. We can set loved and hated biomes, though.

Check out the [vanilla wiki](https://terraria.wiki.gg/wiki/NPCs#Happiness) for more info on Happiness.

# SetStaticDefaults()

In `SetStaticDefaults()`, we want to add `NPC.Happiness` and set the affections for the biomes and other Town NPCs.

```cs
// In SetStaticDefaults(),
// We use the NPC.Happiness hook to set our happiness. Here we can set our Town NPC's opinions on biomes and other Town NPCs.
// We can use the chaining syntax similar to recipes to reduce the verbosity of the code.
// Notice how we don't have any semicolons ; at the end of each line and instead a single semicolon at the very end.
NPC.Happiness
	// All of the vanilla Town NPCs only LIKE and DISLIKE one biome, but we can set LOVE and HATE as well as many as we want.
	.SetBiomeAffection<HallowBiome>(AffectionLevel.Love) // Our Town NPC will love the Hallow.
	.SetBiomeAffection<ForestBiome>(AffectionLevel.Like) // Our Town NPC will like the Forest.
	.SetBiomeAffection<DesertBiome>(AffectionLevel.Dislike) // Our Town NPC will dislike the Desert.
	.SetBiomeAffection<UndergroundBiome>(AffectionLevel.Dislike) // Our Town NPC will also dislike the Underground/Caverns/Underworld.

	.SetNPCAffection(NPCID.Guide, AffectionLevel.Love) // Our Town NPC loves living near the Guide.
	.SetNPCAffection(NPCID.PartyGirl, AffectionLevel.Like) // Our Town NPC likes living near the Party Girl.
	.SetNPCAffection(NPCID.BestiaryGirl, AffectionLevel.Like) // Our Town NPC also like living near the Zoologist. Use auto complete to find the NPCIDs.
	.SetNPCAffection(NPCID.DD2Bartender, AffectionLevel.Dislike) // Our Town NPC dislike living near the Tavernkeep. Use auto complete to find the NPCIDs.
	.SetNPCAffection(NPCID.GoblinTinkerer, AffectionLevel.Hate) // Our Town NPC hates living near the Goblin Tinkerer.
	// Use ModContent.NPCType<YourOtherTownNPC>() to set the affection towards the other Town NPCs in your mod.
	// All Town NPCs are automatically set to like the Princess.
; // < Mind the semicolon!
```

# Localization

Our localization file contains the Happiness dialogue. `{BiomeName}` and `{NPCName}` are placeholders that will be replaced with the appropriate words. Something to note: `{BiomeName}` will be replaced with "the Biome".

```yml
Mods: {
	TownNPCGuide: {
		NPCs: {
			TutorialTownNPC: {
				# Other keys have been omitted here for this example.
				
				TownNPCMood: {
					# Content will display when there is nothing else to display.
					Content: I'm neutral.
					# NoHome will display when the Town NPC is homeless.
					NoHome: I would a like a home for myself.
					# LoveSpace will display when they get the Solitude Bonus. Check the vanilla wiki for on details on that.
					LoveSpace: Great solitude.
					# FarFromHome will display when the Town NPC is far from their house. TOTO: find the exact distance.
					FarFromHome: I seem to be far away from my home!
					# DislikeCrowded will display when there are 4-6 other Town NPCs within 25 tiles.
					DislikeCrowded: It's getting a little crowded in here.
					# HateCrowded will display when there are 7+ other Town NPCs wihtin 25 tiles.
					HateCrowded: There's no privacy at all!
					# LoveBiome, LikeBiome, DislikeBiome, HateBiome will display when in any of the loved, liked, disliked, and hated biomes.
					# The Corruption, Crimson, and Dungeon are automatically set as hated biomes.
					LoveBiome: I love {BiomeName}! It's so beautiful!
					LikeBiome: The {BiomeName} is a good place to live.
					DislikeBiome: I don't really enjoy living in {BiomeName}.
					HateBiome: I hate {BiomeName}!
					# LoveNPC, LikeNPC, DislikeNPC, HateNPC will display when in any of the loved, liked, disliked, and hated Town NPCs are nearby.
					# LikeNPC_Princess will display for when the Princess is nearby. This ONLY works for the Princess. It will not work for any other Town NPC.
					LoveNPC: "{NPCName} teaches people. I love that about them."
					LikeNPC: "{NPCName} is fun to be around."
					LikeNPC_Princess: "{NPCName} is so kind! They like everyone!"
					DislikeNPC: I have to tolerate {NPCName}.
					HateNPC: I hate {NPCName}!
					# This will set the Princess' dialogue for your Town NPC. This ONLY works for the Princess. It will not work for any other Town NPC.
					Princess_LovesNPC: I love {NPCName}'s work!
				}
			}
		}
	}
}
```

*1.4.5 ONLY*: Town NPCs who are homeless have a new "Housing" button that displays their "NoHome" dialogue as well as a hint on what valid housing is. The hint text can be customized through the localization file. If the key `Mods.ModName.NPCs.NPCName.HousingText.HousingRequirements` exists, it will automatically be used over the default text. The `Mods.{ModName}.NPCs.{ModNPCName}.TownNPCMood.NoHome` localization key will now be generated for town pets as well.

# Limitations with the Happiness system

As customizable the Happiness system may seem, there are many limitations and things that can't be done (without detouring or IL editing).

## Biomes Affection

Only the biomes listed defined in `Terraria.GameContent.Personalities` can be set in `SetBiomeAffection`. 
* `DesertBiome`
* `ForestBiome`
* `HallowBiome`
* `JungleBiome`
* `MushroomBiome`
* `OceanBiome`
* `SnowBiome`
* `UndergoundBiome`
  * This includes the Underground layer, Cavern layer, and Underworld.
* `CorruptionBiome`
  * The housing check will still prevent players from moving Town NPCs to the Corruption Biome.
* `CrimsonBiome`
  * The housing check will still prevent players from moving Town NPCs to the Crimson Biome.
* `DungeonBiome`
  * Even though Town NPCs can live in the Dungeon, they also automatically hate it. For example, if you set your Town NPC to love the Dungeon (or Corruption/Crimson), they will both hate and love the Dungeon at the same time. For this reason it is not recommended to set the affection of the Corruption, Crimson, or Dungeon.

To get other biomes, you will need to create it yourself. See [Example Surface Biome](https://github.com/tModLoader/tModLoader/blob/1.4.4/ExampleMod/Content/Biomes/ExampleSurfaceBiome.cs).

## NPC Affection

Adding affection for NPCs that are not considered Town NPCs will have no effect. This includes the Town Pets and Town Slimes.

## Happiness Dialogue

***
**This section applies only for 1.4.3 and 1.4.4 tModLoader.**
***

The dialogue that appears when clicking the Happiness button is very limited. Everything is general, which means you can't give different biomes or Town NPCs of the same affection level different quotes.

Example: Your Town NPC *likes* both the Guide and Merchant and you want your Town NPC to say something different about each of them. That is not possible. When near the Guide or Merchant, the dialogue for both of them will the same `LikeNPC` dialogue.

This can be seen in vanilla. The Golfer likes both the Painter and Zoologist. You might expect him to say something different for the Zoologst considering they are siblings, but the Golfer says "It's always fun to hang out with {NPCName}. Good people." for both the Painter and Zoologist.

The only exception to this is the Princess. If your Town NPC is around the Princess, it will say the `LikeNPC_Princess` quote instead of the general `LikeNPC` quote. You might try to add other keys like "LikeNPC_Guide" in an attempt to give your Town NPC different dialogue for different Town NPCs, but this will not work.

***
**This section applies only for 1.4.5 tModLoader.**
***

As of 1.4.5 tModLoader, the above statements about happiness dialogue does not apply.

* Town NPCs can now have specific happiness dialogue for other Town NPCs or biomes that work just like the previous `LikeNPC_Princess` and `Princess_LovesNPC`.
  * For Mod NPCs, the localization keys are scoped in `Mods.{ModName}.NPCs.{ModNPCName}.TownNPCMood`
    * `{AffectionLevel}NPC_{OtherNPCInternalName}` For specific dialogue for talking about other NPC. Other loved NPCs will use the generic `{AffectionLevel}NPC`.
      * Example: `LoveNPC_Guide` Would be a specific dialogue for talking about the Guide. 
      * Modded NPCs will need the full mod name as well. Example: `LoveNPC_ExampleMod/ExamplePerson`.
    * `{AffectionLevel}Biome_{BiomeName}` For biomes.
      * Modded Biomes will need the full name. Example: `LoveBiome_ExampleMod/ExampleSurfaceBiome`
    * `{OtherNPCInternalName}_{AffectionLevel}sNPC` For specific dialogue when another NPC is talking about your Mod NPC.
      * Example: `Guide_LovesNPC` Would be specific dialogue from the Guide when he is talking about your Mod NPC.
      * Modded NPCs will need the full mod name, too.  Example: `ExampleMod/ExamplePerson_LovesNPC`.
  * For vanilla NPCs talking about vanilla NPCs, the localization keys are scoped in `TownNPCMood_{NPCInternalName}` (outside of Mods.ModName)
    * `{AffectionLevel}NPC_{OtherVanillaNPCInternalName}`
	  * Example: `TownNPCMood_Guide.LikeNPC_BestiaryGirl` Would be a specific dialogue for when the Guide is talking about the Zoologist. 
    * `{AffectionLevel}Biome_{BiomeName}` for biomes.
  * Caveat for the Zoologist: She has two sets of happiness dialogue. A normal one and one for when she is transformed.
    * In the ModNPC, add Transformed beforehand: `Transformed.BestiaryGirl_{AffectionLevel}NPC`
	* For vanilla NPCs talking about vanilla NPCs, use BestiaryGirlTransformed: `TownNPCMood_BeastiaryGirlTransformed.{AffectionLevel}NPC_{OtherNPCInternalName}`

***
* Previous page: [Bestiary](Bestiary)
* Next page: [Profile](Profile)
***