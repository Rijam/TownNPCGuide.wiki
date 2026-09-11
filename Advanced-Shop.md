Here are some additional things we can do with our shops.
```cs
public override void AddShops() {
	// We can use the chaining syntax on our shops too.
	// Notice how there are no semi colons until the end.
	var npcShop2 = new NPCShop(Type, Shop2)
		.Add(ItemID.Starfury)
		.Add(ItemID.TerraBlade, Condition.DownedPlantera, Condition.Eclipse)
		.Add(ItemID.RainbowRod, Condition.DownedMechBossAll)
		.Add(ItemID.Terragrim, Condition.PlayerCarriesItem(ItemID.EnchantedSword))
		.Add(ItemID.Megashark, Condition.NpcIsPresent(NPCID.ArmsDealer));

	// This will hide one of the items in the shop. It will throw an exception if the item is not found, though.
	npcShop2.GetEntry(ItemID.RainbowRod).Disable();

	// TryGetEntry will not throw an exception if it fails.
	if (npcShop2.TryGetEntry(ItemID.Megashark, out var entry)) {
		// We can add additional conditions.
		entry.AddCondition(Condition.DownedMechBossAny);
	}

	npcShop2.Add(ItemID.LightsBane, Condition.DownedEowOrBoc);
	// The Space Gun will be added to the shop before the Light's Bane
	npcShop2.InsertBefore(ItemID.LightsBane, ItemID.SpaceGun);
	// The Influx Waver will be added after the Terra Blade.
	npcShop2.InsertAfter(ItemID.TerraBlade, ItemID.InfluxWaver, Condition.DownedMartians);

	npcShop2.Add(ItemID.DD2BallistraTowerT1Popper, Condition.DownedOldOnesArmyAny);
	npcShop2.GetEntry(ItemID.DD2BallistraTowerT1Popper).ReserveSlot(); // We reserve this slot it always appear here.

	npcShop2.Register();
}
```

The `ModifyActiveShop()` hook can be used to edit the shop inventory each time the shop is openned, as opposed to once during mod load like with `AddShops()`. This hook should only really be used to editing exist items and you should avoid adding new items with this hook.

```cs
public override void ModifyActiveShop(string shopName, Item[] items) {
	// ModifyActiveShop() can modify the shop each time the shop is opened (as opposed to once during mod load).
	// This hook should mostly be used for modifying items already in the shop instead of adding new ones.

	// Here is an example using a foreach loop
	foreach (Item item in items) {
		// If the item in the list isn't a real item, continue to the next item in the list.
		if (item is null)
		{
			continue;
		}
		// If the item is a Terragrim, set it's price to double it's value.
		if (item.type == ItemID.Terragrim) {
			item.shopCustomPrice = item.value * 2;
		}
		// If the item is a Starfury in the second shop, set its modifier to Legendary.
		if (item.type == ItemID.Starfury && shopName == NPCShopDatabase.GetShopName(Type, Shop2)) {
			item.Prefix(PrefixID.Legendary);
		}
		// If the player has the Discount Card equipped, then make the prices even cheaper for our Town NPC.
		if (Main.LocalPlayer.discountAvailable) {
			// We want to discount the shopCustomPrice number if it exists. If it doesn't, then we discount the value instead.
			// Item.GetStoreValue() will return the shopCustomPrice if it exists, otherwise it'll return the value.
			// (It is the same as writing `item.shopCustomPrice ?? item.value` if you prefer that.)
			// Changing the price like this is multiplicative with the discount from the Discount Card. (So 0.8f * 0.8f == 0.64f or 36% discount)
			item.shopCustomPrice = (int?)(item.GetStoreValue() * 0.8f);
		}
	}

	// Here is an example using a for loop
	for (int i = 0; i < items.Length; i++) {
		// Here we find the first item that doesn't exist and set it to the Universal Pylon, then we break out of the loop to stop it.
		if (items[i] is null) {
			items[i] = new Item(ItemID.TeleportationPylonVictory);
			break;
		}
	}

	// Here is an example adding an item to the last slot of the shop.
	items[^1] = new Item(ItemID.PoopBlock) { shopCustomPrice = Item.buyPrice(platinum: 1) };
}
```

## Registering new shops for existing Town NPCs
***
**This section was created for 1.4.5 tModLoader and describes content that is not currently available in the stable version of tModLoader.**
***

Using a detour we can register additional shops for existing Town NPCs, including vanilla Town NPCs. Here's an example where we add a shop to the Angler and to Tutorial Town NPC.

<details><summary>Click to expand</summary>

```cs
// Here is an example of registering a new shop for existing Town NPCs.
public class NewShopForExistingNPC : GlobalNPC
{
	// Here we are detouring two methods so we can register new shops at the correct time.

	private delegate void orig_NPCShopDatabase_RegisterVanillaNPCShops();
	private static Hook Hook_NPCShopDatabase_RegisterVanillaNPCShops;

	private delegate void orig_NPCLoader_AddShops(int type);
	private static Hook Hook_NPCLoader_AddShops;

	public override void Load()
	{
		// Create a new detour hook for NPCShopDatabase.RegisterVanillaNPCShops for vanilla Town NPCs
		MethodInfo NPCShopDatabase_RegisterVanillaNPCShops = typeof(NPCShopDatabase).GetMethod("RegisterVanillaNPCShops", BindingFlags.Static | BindingFlags.NonPublic);
		Hook_NPCShopDatabase_RegisterVanillaNPCShops = new Hook(NPCShopDatabase_RegisterVanillaNPCShops, On_NPCShopDatabase_RegisterVanillaNPCShops);

		// Create a new detour hook for NPCLoader.AddShops for Modded Town NPCs
		MethodInfo NPCLoader_AddShops = typeof(NPCLoader).GetMethod("AddShops", BindingFlags.Static | BindingFlags.Public);
		Hook_NPCLoader_AddShops = new Hook(NPCLoader_AddShops, On_NPCLoader_AddShops);
	}

	public override void Unload()
	{
		Hook_NPCShopDatabase_RegisterVanillaNPCShops.Undo();
		Hook_NPCLoader_AddShops.Undo();
	}

	// Create a shop for the Angler
	private void On_NPCShopDatabase_RegisterVanillaNPCShops(orig_NPCShopDatabase_RegisterVanillaNPCShops orig)
	{
		orig(); // Run the original code of NPCShopDatabase.RegisterVanillaNPCShops first, then add our new shop.
		new NPCShop(NPCID.Angler, "ModdedShop") // The name here must match the name for the button.
			// Add your items here.
			.Add(ItemID.ApprenticeBait)
			.Add(ItemID.JourneymanBait)
			.Add(ItemID.MasterBait, Condition.AnglerQuestsFinishedOver(1))
			.Register();
	}

	// Create a shop for the Tutorial Town NPC
	private void On_NPCLoader_AddShops(orig_NPCLoader_AddShops orig, int type)
	{
		orig(type); // Run the original code of NNPCLoader.AddShops first, then add our new shop.

		if (type == ModContent.NPCType<TutorialTownNPC>())
		{
			new NPCShop(type, "ModdedShop") // The name here must match the name for the button.
				// Add your items here.
				.Add(ModContent.ItemType<TutorialItem>())
				.Register();
		}
	}

	// Register a chat button for the shop.
	public override void RegisterChatButtons(NPC npc, NPCInteractionList interactions)
	{
		if (npc.type == NPCID.Angler)
		{
			NPCInteraction questButton = interactions.Interactions.OfType<NPCInteractions.Actions.AnglerQuest>().FirstOrDefault();
			interactions.InsertAfter(NPCInteractions.Shop("ModdedShop"), questButton); // Place it after the quest button.
		}
		
		if (npc.type == ModContent.NPCType<TutorialTownNPC>())
		{
			interactions.Append(NPCInteractions.Shop("ModdedShop", "Elsewhere Shop")); // Place it at the end.
		}
	}
}
```
</details>

***
* Previous page: [Cross Mod Things](Cross-Mod-Things)
* Next page: [ITownNPCProfile](ITownNPCProfile)
***