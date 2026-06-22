***
**This page was created for 1.4.5 tModLoader and describes content that is not currently available in the stable version of tModLoader.**
***

Town NPC have portraits shown while talking to them. Terraria has three portrait settings: "Detailed", "Profile", and "Retro".

The "Detailed" portrait is an additional sprite depicting the Town NPC's head and face in detail. The "Profile" portrait is a zoomed in view of the Town NPC's world sprite centered on their head. The "Retro" portrait is the full body world sprite.

We will need to make portrait sprites for each Town NPC to support this feature. Adding a detailed portrait is technically optional.

Note: If the detailed portrait is not provided, the NPC will display the profile portraits as a fallback if the detailed portrait setting is selected.

## Detailed Portrait sprites

The detailed portrait sprites are expected to be a resolution of 200x200 pixels. The background is 112x112 and the center 96x96 is where the head of the NPC should be. This means most portraits will only take up the center of the sprite and will have a lot of empty space around them. The head of the NPC should be facing forward and to the right to match the vanilla NPCs. Modders should create a portrait for both the normal and shimmered variant if applicable.

Sample portraits
<img width="200" height="200" alt="SampleMale_Portrait" src="https://github.com/user-attachments/assets/2deda86f-232f-4fa2-a63b-a95c4e3bc78d" />
<img width="200" height="200" alt="SampleFemale_Portrait" src="https://github.com/user-attachments/assets/154a4194-9322-4720-8f44-8a2e0ecefb44" />

Portrait window for reference <img width="112" height="112" alt="Portrait_Window" src="https://github.com/user-attachments/assets/73897b78-bb92-43ed-bdcd-7af9392159fa" />

## Detailed Portrait code
To assign a portrait to an NPC, use `NPCID.Sets.NPCPortraits` dictionary in the NPC's `SetStaticDefaults()`.
* `NPCID.Sets.NPCPortraits.Add(int key, NPCID.Sets.NPCPortraitProvider value)`
  * The key is the NPC type. Pass `NPC.type` or `Type`.
  * The value is the `NPCPortraitProvider`. All vanilla NPCs use `NPCID.Sets.PrioritizedPortrait()` which allows for multiple portraits with conditions. Though, `NPCID.Sets.BasicPortrait(string texturePath)` could be used instead for only supporting a single portrait.
* Using `NPCID.Sets.PrioritizedPortrait()` allows for assigning multiple portraits with conditions.
  * Use `.With(SelectionCondition condition, NPCPortraitProvider portrait)` to add a portrait with a condition (see below for more details).
  * Use `.Default(NPCPortraitProvider portrait)` for the default portrait if none of the other conditional portraits were met.
* Vanilla has two SelectionConditions predefined:
  * `NPCID.Sets.ShimmeredPortraitCondition` will return true if the NPC is `NPC.IsShimmerVariant`.
  * `NPCID.Sets.VariantPortraitCondition(int variantIndex)` will return true if the NPC is `NPC.townNpcVariationIndex == varientIndex`. Used for the Town Pets and Town Slimes.
  * Delegating a method of bool type or creating a `Func<bool>` (or lambda expression `() => ...`) can be used to create a different condition.
    * For example, the Zoologist uses `() => NPCID.Sets.ShimmeredPortraitCondition() && NPC.ShouldBestiaryGirlBeLycantrope()` for one of its conditions.
* `NPCID.Sets.BasicPortrait(string texturePath)` is what vanilla uses to define the texture path of the portrait.
  * `texturePath` is the path to the portrait texture.
    * Example: `"ExampleMod/Content/NPCs/ExamplePerson_Portrait"`
	* If the portrait texture is placed in the same folder as the NPC's texture name prefixed with the class name of the NPC, something like `$"{Texture}_Portrait"` can be used for convenience.
	* BasicPortrait has many optional parameters for choosing a specific frame out of a texture sheet if the modder would desire combining all of the portraits into one big texture. This is just for choosing a specific frame to show; not for animation.

Full example:
```cs
// In the ModNPC's SetStaticDefaults()
// This example assumes the portraits are in the same folder as the NPC and are named NPCClassName_Portrait and NPCClassName_Shimmer_Portrait

// Here we define which portrait to use for the Town NPC when the portrait style setting is set to detailed.
NPCID.Sets.NPCPortraits.Add(Type, NPCID.Sets.PrioritizedPortrait()
	.With(NPCID.Sets.ShimmeredPortraitCondition, NPCID.Sets.BasicPortrait($"{Texture}_Shimmer_Portrait")) // This is the portrait to use while the Town NPC is shimmered.
	.Default(NPCID.Sets.BasicPortrait($"{Texture}_Portrait"))); // Default portrait to use (not shimmered).
```

If the Town NPC has many variants, such as a Town Pet, something like this can be used:
```cs
// Here we define which portrait to use for the Town NPC when the portrait style setting is set to detailed.
NPCID.Sets.NPCPortraits.Add(Type, NPCID.Sets.PrioritizedPortrait()
	.With(NPCID.Sets.VariantPortraitCondition(0), NPCID.Sets.BasicPortrait($"{Texture}_Portrait")) // Each variant of the NPC gets its own portrait.
	.With(NPCID.Sets.VariantPortraitCondition(1), NPCID.Sets.BasicPortrait($"{Texture}_1_Portrait"))
	.With(NPCID.Sets.VariantPortraitCondition(2), NPCID.Sets.BasicPortrait($"{Texture}_2_Portrait"))
	.With(NPCID.Sets.VariantPortraitCondition(3), NPCID.Sets.BasicPortrait($"{Texture}_3_Portrait"))
	.Default(NPCID.Sets.BasicPortrait($"{Texture}_Portrait"))); // The default portrait to use.
```

# Profile and Retro Portraits
When the portrait setting is set to profile, a close up of the NPC's normal sprite will be shown. Retro will show the NPC's sprite in its entirety. The offsets of these can be changed with two sets if needed.
* `NPCID.Sets.NPCPortraitsCloseUpOffsets.Add(int key, Vector2 value)` for the Profile setting.
  * Example: `NPCID.Sets.NPCPortraitsCloseUpOffsets.Add(Type, new Vector2(-3f, 0f))`
* `NPCID.Sets.NPCPortraitsFullBodyRetroOffsets.Add(int key, Vector2 value)` for the Retro setting.
  * Example: `NPCID.Sets.NPCPortraitsFullBodyRetroOffsets.Add(Type, new Vector2(0f, 0f));`
  
Note: As stated above, if a detailed portrait is not provided, the profile portrait will display if the user has the detailed portrait setting enabled.

***
* Previous page: [Profile](Profile)
* Next page: [Gore](Gore)
***