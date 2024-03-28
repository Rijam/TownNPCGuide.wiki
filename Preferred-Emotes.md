There is a list of all of the emotes that they will use and the situations they will use them in on the [Terraria wiki](https://terraria.wiki.gg/wiki/NPCs/emotes). Specific Town NPCs are more likely to use certain emotes more than others. For example, the Merchant is more likely to use the Gold and Bug Net emotes. How do we add that to our own Town NPC?

We will need to override the `PickEmote()` hook. The hook provides us with several useful parameters that we can use.
* `closestPlayer`: Self explanitory. It is the player who is the closest to the NPC who is trying to choose an emote.
* `emoteList`: A large list that contains all of the emotes that the NPC might choose.
* `otherAnchor`: This is the thing that the NPC is trying to emote at, if one exists. 
	
```cs
public override int? PickEmote(Player closestPlayer, List<int> emoteList, WorldUIAnchor otherAnchor) {
	// Add some more emotes to the list.
	emoteList.Add(EmoteID.CritterBird);
	emoteList.Add(EmoteID.PartyPresent);

	// We can use if statements to change when an emote will be added.
	if (!Main.dayTime) {
		emoteList.Add(EmoteID.EmoteSleep);
	}

	// If the nearest player is in the snow biome, display a blizzard emote.
	// The NPC doesn't know what biome it is in -- it is all based on the player's biome.
	// The player is probably standing pretty close to the Town NPC so it doesn't matter that much.
	if (closestPlayer.ZoneSnow) {
		emoteList.Add(EmoteID.WeatherSnowstorm);
	}

	// Here this emote will only be added if our Town NPC is talking to another specific Town NPC.
	//   The `otherAnchor?.entity is NPC entityNPC` checks that the other thing that our Town NPC is
	//   trying to talk to actually exists and is an NPC. We assign a variable to that and then check
	//   if the NPC type is the Town NPC we want.
	if (otherAnchor?.entity is NPC entityNPC && entityNPC.type == NPCID.Guide) {
		emoteList.Add(EmoteID.EmotionLove);
	}

	// Here this emote will only be added if our Town NPC is talking to a player.
	// You might try to do something like `otherAnchor?.entity is Player` but that will never be true.
	// If the Town NPC is speaking to the player, the otherAnchor is never set, so we'll never know if it is for the player.
	// However, we can look at the NPC AI to find out that ai[0] == 7 and ai[0] == 19 is when the Town NPC will speak to the player.
	if (NPC.ai[0] == 7f || NPC.ai[0] == 19f) {
		// For this example, we clear the list so that it becomes empty.
		// We then add our ModEmote to the list so that is the only thing that our Town NPC can say. 
		emoteList.Clear();
		emoteList.Add(ModContent.EmoteBubbleType<TutorialTownNPCEmote>());
	}

	// Make sure you return base.PickEmote here. Otherwise you'll override all other NPCs and all other emotes.
	return base.PickEmote(closestPlayer, emoteList, otherAnchor);
}
```

Check [Example Mod](https://github.com/tModLoader/tModLoader/blob/stable/ExampleMod/Common/GlobalNPCs/EmotePickerGlobalNPC.cs) for more examples of `PickEmote()` such as adding emotes for bosses and biomes.

***
* Previous page: [Mod Emote](Mod-Emote)
* Next page: [Rescuable Town NPC](Rescuable-Town-NPC)
***