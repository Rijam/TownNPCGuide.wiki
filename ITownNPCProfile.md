The normal `StackedNPCProfile` will work for a large majority of Town NPCs. However, if we want more freedom, we can create our own `ITownNPCProfile` class.

```cs
// Defining our own Town NPC Profile gives us a little more freedom, but is rarely needed.
public class TutorialTownNPCProfile : ITownNPCProfile {
	public int RollVariation() => 0; // Used if our NPC has different variants like the Town Pets do.

	// If your Town NPC has no random names, return null here.
	public string GetNameForVariant(NPC npc) => npc.getNewNPCName();

	// Load of all our textures. Doing it this way will only load them once during mod load time.
	private readonly Asset<Texture2D> bestiaryTexture = ModContent.Request<Texture2D>("TownNPCGuide/Content/NPCs/TownNPCs/Advanced/TutorialTownNPC_BestiaryExample");
	private readonly Asset<Texture2D> shimmeredAndParty = ModContent.Request<Texture2D>("TownNPCGuide/Content/NPCs/TownNPCs/TutorialTownNPC_Shimmer_Party");
	private readonly Asset<Texture2D> shimmeredAndNotParty = ModContent.Request<Texture2D>("TownNPCGuide/Content/NPCs/TownNPCs/TutorialTownNPC_Shimmer");
	private readonly Asset<Texture2D> notShimmeredAndParty = ModContent.Request<Texture2D>("TownNPCGuide/Content/NPCs/TownNPCs/TutorialTownNPC_Party");
	private readonly Asset<Texture2D> notShimmeredAndNotParty = ModContent.Request<Texture2D>("TownNPCGuide/Content/NPCs/TownNPCs/TutorialTownNPC");
	private readonly int headSlot = ModContent.GetModHeadSlot("TownNPCGuide/Content/NPCs/TownNPCs/TutorialTownNPC_Head");

	public Asset<Texture2D> GetTextureNPCShouldUse(NPC npc) {
		// Here we can give our Town NPC a bunch of different textures if we wanted.
		// For example, we can make the texture in the Bestiary different.
		if (npc.IsABestiaryIconDummy && !npc.ForcePartyHatOn) {
			return bestiaryTexture;
		}

		// Shimmered and party
		if (npc.IsShimmerVariant && npc.altTexture == 1) {
			return shimmeredAndParty;
		}
		// Shimmered and no party
		if (npc.IsShimmerVariant && npc.altTexture != 1) {
			return shimmeredAndNotParty;
		}
		// Not shimmered and party
		if (!npc.IsShimmerVariant && npc.altTexture == 1) {
			return notShimmeredAndParty;
		}
		// Not shimmered and no party
		return notShimmeredAndNotParty;
	}

	public int GetHeadTextureIndex(NPC npc) {
		if (npc.IsShimmerVariant) {
			return TutorialTownNPC.ShimmerHeadIndex;
		}
		return headSlot;
	}

	// In our Town NPC's class, we'll need to change a few things:
	// internal static int ShimmerHeadIndex; // Change private to internal so we can access it here.
	// private static ITownNPCProfile NPCProfile; // Change Profiles.StackedNPCProfile to ITownNPCProfile.

	// In SetStaticDefaults(), change
	//	NPCProfile = new Profiles.StackedNPCProfile(
	//		new Profiles.DefaultNPCProfile(Texture, NPCHeadLoader.GetHeadSlot(HeadTexture), Texture + "_Party"),
	//		new Profiles.DefaultNPCProfile(Texture + "_Shimmer", ShimmerHeadIndex, Texture + "_Shimmer_Party")
	//	);
	// To:
	// NPCProfile = new TutorialTownNPCProfile();
}
```

***
* Previous page: [Advanced Shop](Advanced-Shop)
* Next page: [Drawing](Drawing)
***