WIP

How do we change things about the vanilla Town NPCs? To do this, we need to create a new class that inherits `GlobalNPC`. `GlobalNPC` allows us to change things about all NPCs, including vanilla NPCs.

```cs
using Terraria;
using Terraria.ID;
using Terraria.ModLoader;
using Terraria.GameContent.Personalities;

namespace TownNPCGuide.Content.NPCs.TownNPCs
{
	public class TownNPCGuideGlobalNPC : GlobalNPC
	{
		// Overrides go here.
	}
}
```

# Chat

# Shop

# Happiness

We've made our Town NPC have opinions of vanilla Town NPCs, but how to we make vanilla Town NPCs have opinions of our Town NPC?

```cs
public override void SetStaticDefaults() {
	
	int tutorialTownNPC = ModContent.NPCType<TutorialTownNPC>(); // Get our Town NPC's type.

	var guideHappiness = NPCHappiness.Get(NPCID.Guide); // Get the Guide's happiness.
	var goblinTinkererHappiness = NPCHappiness.Get(NPCID.GoblinTinkerer); // Get the Goblin Tinkerer's happiness.

	guideHappiness.SetNPCAffection(tutorialTownNPC, AffectionLevel.Like); // Make the Guide like our Town NPC.
	goblinTinkererHappiness.SetNPCAffection(tutorialTownNPC, AffectionLevel.Dislike); // Make the Goblin Tinkerer dislike our Town NPC.
}
```

As mentioned in the Happiness section, we can't add new happiness dialog for specifically our Town NPC. The only exception to this is the Princess. We can change what she says about our Town NPC with the `Princess_LovesNPC` key in our Town NPC's happiness dialog.

***
* Previous page: [Misc](Misc)
* Next page: [Intermediate - Traveling Merchant](Traveling-Merchant)
***