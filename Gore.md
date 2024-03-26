When our Town NPC dies, we want gore pieces to explode from their location. Create some sprites, and then create a `Gores` folder inside where your `namespace` is. For example: If your Town NPC's class' namespace is `TownNPCGuide.Content.NPCs.TownNPCs`, then create the new `Gores` folder in `TownNPCGuide/Content/NPCs/TownNPCs`.

For this guide, we will be using these sprites:

`TutorialTownNPC_Gore_Arm` ![TutorialTownNPC_Gore_Arm](https://user-images.githubusercontent.com/11262234/226263415-7faa2184-03e7-4e54-8eb7-565d70d0224c.png)
`TutorialTownNPC_Gore_Head` ![TutorialTownNPC_Gore_Head](https://user-images.githubusercontent.com/11262234/226263434-28b0594c-aa0c-4d89-b992-bbbd5cacf7fc.png)
`TutorialTownNPC_Gore_Leg` ![TutorialTownNPC_Gore_Leg](https://user-images.githubusercontent.com/11262234/226263455-3f7b23c6-705e-4400-ab24-8feb77505d4a.png)
`TutorialTownNPC_Gore_Party_Head` ![TutorialTownNPC_Gore_Party_Head](https://user-images.githubusercontent.com/11262234/226263481-8e905e2c-b3ed-407f-aac5-b50ac951c1e0.png)
`TutorialTownNPC_Gore_Shimmer_Arm` ![TutorialTownNPC_Gore_Shimmer_Arm](https://user-images.githubusercontent.com/11262234/226263498-580673aa-3a52-4afe-8d9a-d5167c200da7.png)
`TutorialTownNPC_Gore_Shimmer_Head` ![TutorialTownNPC_Gore_Shimmer_Head](https://user-images.githubusercontent.com/11262234/226263516-a8a43c32-693a-481e-ae12-9ff83af86310.png)
`TutorialTownNPC_Gore_Shimmer_Leg` ![TutorialTownNPC_Gore_Shimmer_Leg](https://user-images.githubusercontent.com/11262234/226263534-8e941744-0a32-495e-8390-5933cbce6082.png)
`TutorialTownNPC_Gore_Shimmer_Party_Head` ![TutorialTownNPC_Gore_Shimmer_Party_Head](https://user-images.githubusercontent.com/11262234/226263562-8a8b8127-b6f6-49c1-a617-3ae57db77bab.png)

To spawn the gore, we first need to override the `HitEffects()` hook. Calling `Gore.NewGore()` with `Mod.Find<ModGore>("GoreNameHere")` will spawn gore.

```cs
public override void HitEffect(NPC.HitInfo hitInfo) {
	// Create gore when the NPC is killed.
	// HitEffect() is called every time the NPC takes damage.
	// We need to check that the gore is not spawned on a server and that the NPC is actually dead.
	if (Main.netMode != NetmodeID.Server && NPC.life <= 0) {
		// Spawn a piece of gore in the Gores folder with the name "TutorialTownNPC_Gore_Head".
		Gore.NewGore(NPC.GetSource_Death(), NPC.position, NPC.velocity, Mod.Find<ModGore>("TutorialTownNPC_Gore_Head").Type);
		// Spawn two pieces named "TutorialTownNPC_Gore_Arm".
		Gore.NewGore(NPC.GetSource_Death(), NPC.position, NPC.velocity, Mod.Find<ModGore>("TutorialTownNPC_Gore_Arm").Type);
		Gore.NewGore(NPC.GetSource_Death(), NPC.position, NPC.velocity, Mod.Find<ModGore>("TutorialTownNPC_Gore_Arm").Type);
		// Spawn two pieces named "TutorialTownNPC_Gore_Leg".
		Gore.NewGore(NPC.GetSource_Death(), NPC.position, NPC.velocity, Mod.Find<ModGore>("TutorialTownNPC_Gore_Leg").Type);
		Gore.NewGore(NPC.GetSource_Death(), NPC.position, NPC.velocity, Mod.Find<ModGore>("TutorialTownNPC_Gore_Leg").Type);
	}
}
```

This will spawn the gore for our Town NPC's head, arms, and legs. We have different sprites for during parties and when the Town NPC is shimmered, though. We *could* call `Gore.NewGore()` and `Mod.Find<ModGore>("GoreNameHere")` for every single piece of gore, but that gets very verbose. There is a easier way to do this.

```cs
public override void HitEffect(NPC.HitInfo hitInfo) {
	// Create gore when the NPC is killed.
	// HitEffect() is called every time the NPC takes damage.
	// We need to check that the gore is not spawned on a server and that the NPC is actually dead.
	if (Main.netMode != NetmodeID.Server && NPC.life <= 0) {
		// Retrieve the gore types. This NPC has shimmer and party variants for head; shimmer variants for the arm and leg gore. (8 total gores)
		// The way this is set up is that in the Gores folder, our gore sprites are named "TutorialTownNPC_Gore_[Shimmer]_[Party]_<BodyPart>".
		// For example, the normal head gore is called "TutorialTownNPC_Gore_Head".
		// The shimmered party head gore is called "TutorialTownNPC_Gore_Shimmer_Party_Head".
		// Your naming system does not need to match this, but it is convenient because this the following code will work for all of your Town NPCs.

		string shimmer = ""; // Create an empty string.
		string party = ""; // Create an empty string.
		if (NPC.IsShimmerVariant) {
			shimmer += "_Shimmer"; // If the Town NPC is shimmered, add "_Shimmer" to the file path.
		}
		if (NPC.altTexture == 1) {
			party += "_Party";  // If the Town NPC has a different texture for parties, add "_Party" to the file path.
		}
		int hatGore = NPC.GetPartyHatGore(); // Get the party hat gore for the party hat that the Town NPC is currently wearing.
		int headGore = Mod.Find<ModGore>($"{Name}_Gore{shimmer}{party}_Head").Type; // Find the correct gore.
		int armGore = Mod.Find<ModGore>($"{Name}_Gore{shimmer}_Arm").Type; // {Name} will be replaced with the class name of the Town NPC.
		int legGore = Mod.Find<ModGore>($"{Name}_Gore{shimmer}_Leg").Type; // {shimmer} and {party} will add the extra bits of the string if it exists.

		// Spawn the gores. The positions of the arms and legs are lowered for a more natural look.
		if (hatGore > 0) {
			Gore.NewGore(NPC.GetSource_Death(), NPC.position, NPC.velocity, hatGore); // Spawn the party hat gore if there is one.
		}
		Gore.NewGore(NPC.GetSource_Death(), NPC.position, NPC.velocity, headGore, 1f);
		// Remember, positive Y values go down.
		Gore.NewGore(NPC.GetSource_Death(), NPC.position + new Vector2(0, 20), NPC.velocity, armGore);
		Gore.NewGore(NPC.GetSource_Death(), NPC.position + new Vector2(0, 20), NPC.velocity, armGore);
		Gore.NewGore(NPC.GetSource_Death(), NPC.position + new Vector2(0, 34), NPC.velocity, legGore);
		Gore.NewGore(NPC.GetSource_Death(), NPC.position + new Vector2(0, 34), NPC.velocity, legGore);
	}
}
```

The above code will take care of all of the cases we have for our specific Town NPC. As long as our gore sprites are named correctly, it will choose the correct one. This code will also spawn the party hat gore in the correct color if there is party active. You may need to modify this depending on how many/which gore pieces you have for your Town NPC.

***
* Previous page: [Profile](Profile)
* Next page: [Misc](Misc)
***