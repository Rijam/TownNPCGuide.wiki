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

For editing chat, we override `GetChat()` and set the referenced `chat` string to the new chat message. Make sure to add some randomization to whether or not the chat message gets picked, or only your message will be chosen.

```cs
public override void GetChat(NPC npc, ref string chat) {
	// We check to see if the NPC is the type of NPC we want to add chat to.
	if (npc.type == NPCID.Guide) {
		// Add a random chance for it to be chosen. Otherwise, this line will override all the other lines.
		if (Main.rand.NextBool(4)) {
			// Set the chat variable to our new chat message from our localization.
			// The localization keys don't necessarily need to follow this pattern. This is just an example.
			chat = Language.GetTextValue("Mods.TownNPCGuide.NPCs.Guide.Dialogue.ModdedDialogue");
		}
	}

	// We could use a switch statement instead, too.
	switch (npc.type) {
		case NPCID.Nurse:
			if (Main.rand.NextBool(4)) {
				chat = Language.GetTextValue("Mods.TownNPCGuide.NPCs.Nurse.Dialogue.ModdedDialogue");
			}
			break;
		case NPCID.ArmsDealer:
			// We can add any other conditions just like normal.

			// FindFirstNPC will return the index of the NPC in the Main.npc[] array. Or -1 if nothing is found.
			int tutorialNPC = NPC.FindFirstNPC(ModContent.NPCType<TutorialTownNPC>());
			if (Main.rand.NextBool(6) && tutorialNPC > 0) {
				chat = Language.GetTextValue("Mods.TownNPCGuide.NPCs.ArmsDealer.Dialogue.TutorialTownNPCPresent", Main.npc[tutorialNPC].FullName);
			}
			break;
		case NPCID.Dryad:
			if (Main.rand.NextBool(8) && Condition.IsNpcShimmered.IsMet() && WorldGen.tEvil > 0 && WorldGen.tBlood > 0) {
				chat = Language.GetTextValue("Mods.TownNPCGuide.NPCs.Dryad.Dialogue.Shimmered", Main.worldName, WorldGen.tEvil, WorldGen.tBlood);
			}
			break;
		case NPCID.Steampunker:
			if (Main.rand.NextBool(3)) {
				// We could use a Weighted Random string, too.
				WeightedRandom<string> lines = new();

				lines.Add(Language.GetTextValue("Mods.TownNPCGuide.NPCs.Steampunker.Dialogue.Standard1"), 1.2);
				lines.Add(Language.GetTextValue("Mods.TownNPCGuide.NPCs.Steampunker.Dialogue.Standard2"), 0.6);
				lines.Add(Language.GetTextValue("Mods.TownNPCGuide.NPCs.Steampunker.Dialogue.Standard3"), 2);
				chat = lines; // lines is implicitly cast to a string.
			}
			break;
	}
}
```

# Buttons
***
**This section was created for 1.4.5 tModLoader and describes content that is not currently available in the stable version of tModLoader.**
***

As of 1.4.5, we can also register additional [buttons](Buttons) with GlobalNPC using the `RegisterChatButtons(NPC npc, NPCInteractionList interactions)`.

```cs
// Here we are adding a new button to an NPC.
// See Example Mod GlobalNPCInteractions for more examples:
// https://github.com/tModLoader/tModLoader/blob/1.4.5/ExampleMod/Common/GlobalNPCs/GobalNPCInteractions.cs
public override void RegisterChatButtons(NPC npc, NPCInteractionList interactions)
{
	if (npc.type == NPCID.Angler)
	{
		// The Angler will now also have the Merchant's shop.
		interactions.InsertBefore(NPCInteractions.Shop("Terraria/Merchant/Shop", "Shop"), NPCInteractionDatabase.CloseButton);

		// Find a button and disable it.
		interactions.Disable(interactions.Interactions.OfType<NPCInteractions.Actions.AnglerQuest>().FirstOrDefault());
		interactions.Disable(NPCInteractionDatabase.CloseButton);
	}
}
```  

# Shop

We can easily edit existing shops with `ModifyShop()`. You can check `shop.NpcType` for the NPC that the shop is assigned to. `shop.Name` will also be the internal name of the shop. All of the vanilla shop names are `"Shop"` except for the Painter's Decor shop which is named `"Decor"`.

The Traveling Merchant shop works in a different way. Items can easily be added with `SetupTravelShop()`, but removing items is much more difficult.

```cs
public override void ModifyShop(NPCShop shop) {
	// Check the NPC Type on the shop, then add the item.
	if (shop.NpcType == NPCID.Merchant) {
		shop.Add(ItemID.TinPickaxe);
	}

	if (shop.NpcType == NPCID.Painter) {
		// The Painter for example has two shops.
		// If we don't want our item to go item to show in both shops, we need to specify which shop to add the item to.
		if (shop.Name == "Decor") {
			shop.Add(ItemID.SparkyPainting);
		}
		// All default shop names are "Shop".
		if (shop.Name == "Shop") { // or shop.Name != "Decor"
			shop.Add(ItemID.EchoCoating);
		}
	}
}

// Traveling Merchant uses a different system for his shop.
// If you were familiar with the Pre-1.4.4 shop system, it is still using that.
public override void SetupTravelShop(int[] shop, ref int nextSlot) {
	if (NPC.downedBoss1 && Main.rand.NextBool(5)) {
		shop[nextSlot++] = ItemID.EmeraldStaff;
	}
	if (Condition.NpcIsPresent(NPCID.Nurse).IsMet() && Main.rand.NextBool(2)) {
		shop[nextSlot++] = ItemID.HealingPotion;
	}
}

```

*1.4.5 ONLY*: For assigning new shops to existing Town NPCs, see [Advanced Shop](Advanced-Shop).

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