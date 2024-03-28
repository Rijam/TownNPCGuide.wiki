Using coins to buy items is what most people will want for their Town NPCs, but what if we want to use a different currency like the Tavernkeep?
Here are three examples of creating a custom currency starting from the simplest to most complex.
	
# Vanilla Item as Currency

Here is a simple example of a custom currency using a vanilla item as the currency.

First, we need to make a class for our currency that inherits `CustomCurrencySingleCoin`. It is highly recommended you use `CustomCurrencySingleCoin` because it has extra implementation that is missing from `CustomCurrencySystem` and matches the Defender's Medals.

```cs
public class VanillaItemAsCurrency : CustomCurrencySingleCoin
{
	// The item we use for this currency is set in the mod class.

	public static VanillaItemAsCurrency VanillaItemAsCurrencySystem; // Set in the mod class
	public static int VanillaItemAsCurrencyID; // Set in the mod class

	public VanillaItemAsCurrency(int coinItemID, long currencyCap, string CurrencyTextKey) : base(coinItemID, currencyCap)
	{
		this.CurrencyTextKey = CurrencyTextKey; // The name of the currency as a localization key.
		CurrencyTextColor = Color.Salmon; // The color that the price line will be.

		// How large the icon for the currency will draw in the "Savings" list.
		// The Savings list will show up if you have this currency in your Piggy Bank and purchase an item that costs this currency.
		// Defender Medals are set to 0.8f
		CurrencyDrawScale = 1f;
	}

	// The name of the currency is set to all lowercase by default.
	// See TutorialCurrceny on how to change that.
}
```


We have two static fields which we will set in our mod's Load hook. Then we have a constructor that takes the item ID of the currency, the currency cap (not that relevant), and the localization string for our currency's name. We can also set the color of the currency line and the scale of the currency item when in the Savings list.

The Savings list is to the right of the shop window (under where it says "Shop") and will show up if you hover over or purchase an item and you have that currency in your Piggy Bank/Safe/Defender's Forge/Void Bag Vault. Defender Medals have their scale set to 0.8f, but 1f looks good as well for most items.

Of course, change the names of the class, constructor, and static fields based on the name of your currency.

Now need to load our currency in our Mod class.

```cs
public override void Load()
{
	// Load a vanilla item as custom currency.
	// We set the localization path to the name of the currency.
	VanillaItemAsCurrency.VanillaItemAsCurrencySystem = new VanillaItemAsCurrency(ItemID.Vertebrae, 9999L, "Mods.TownNPCGuide.Currency.VanillaItemAsCurrency");
	VanillaItemAsCurrency.VanillaItemAsCurrencyID = CustomCurrencyManager.RegisterCurrency(VanillaItemAsCurrency.VanillaItemAsCurrencySystem);
}
```

(Note: this doesn't technically need to go in your Mod class, it can be any Load() hook. You could put this in your Town NPC's load hook for example.)

The item that is used as the currency is set here, the currency cap (don't worry too much about it), and the localization path for the currency's name. Then we register the currency to an ID which we can use later in our shops.
	
Of course, change the names based on what you set in your class.

That's it! Our currency works with the vanilla item that we set. See the later section on how to use the currency in a shop.

# Custom Item as Currency

What if we want to make our own item? It is basically the same as using a vanilla item, but we use our mod item instead. This example has some extra details.

## Currency Item

You can create any item you want to use as your currency. In this example we'll make an item that closely matches the vanilla coins. That is, a non animated sprite while in the inventory, an animated sprite when thrown in the world, dusts when thrown in the world, giving coin luck when thrown into shimmer, and hiding the value of them item.

This example will use these sprites for the items:
	
![TutorialCurrencyCoin](https://github-production-user-asset-6210df.s3.amazonaws.com/11262234/316222253-93580243-0400-4a21-9eaf-cbedd5ab7140.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240328%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240328T154839Z&X-Amz-Expires=300&X-Amz-Signature=cb427dc3aafae23915c6a0711f9ab46a345bc2dbf92167a1106bda6d2e65205e&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=0)
![TutorialCurrencyCoin_Animated](https://github-production-user-asset-6210df.s3.amazonaws.com/11262234/316222257-882e3b42-24ee-4ade-802f-5a2d34c562cf.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240328%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240328T154854Z&X-Amz-Expires=300&X-Amz-Signature=0c97661d7ac355c27faa06ff2bcb84720339994b7c51401cc577b0aac2260c09&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=0)

The first one is the texture that will autoloaded by tModLoader.

```cs
public class TutorialCurrencyCoin : ModItem
{
	public Asset<Texture2D> TutorialCurrencyCoinAnimated; // Where our animated texture is stored.

	public override void SetStaticDefaults()
	{
		// If you want your item to always be animated you can set these two.
		// Main.RegisterItemAnimation(Type, new DrawAnimationVertical(6, 8));
		// ItemID.Sets.AnimatesAsSoul[Type] = true;

		ItemID.Sets.CoinLuckValue[Type] = 1000; // How much coin luck is created when throwing this item into Shimmer.
		Item.ResearchUnlockCount = 100; // How many items we need to research before it is unlocked for duplication.
	}
	public override void SetDefaults()
	{
		Item.width = 18;
		Item.height = 18;
		Item.value = 0;
		Item.rare = ItemRarityID.Blue;
		Item.maxStack = Item.CommonMaxStack;
	}

	public override void ModifyTooltips(List<TooltipLine> tooltips)
	{
		// Hide the "No Value" line when looking in shops.
		TooltipLine tooltipLine = tooltips.FirstOrDefault(x => x.Name == "Price" && x.Mod == "Terraria");
		tooltipLine?.Hide();
	}

	// Used for the animation when thrown in the world.
	private int frame = 0; // Current frame.
	private int frameCounter = 0; // Counter for the frame rate.
	private readonly int frameRate = 6; // 6 ticks per frame; matches vanilla coins.
	private readonly int frameCount = 8; // 8 total frames in our animation.
	
	// Our item is a still frame, but we want it to be animated when we throw it on the ground.
	public override bool PreDrawInWorld(SpriteBatch spriteBatch, Color lightColor, Color alphaColor, ref float rotation, ref float scale, int whoAmI)
	{
		// Increase the frame every frameRate ticks and then set it back to 0 if it goes above the frameCount.
		if (frameCounter++ >= frameRate)
		{
			frameCounter = 0;
			frame = ++frame % frameCount;
		}

		// Get the animated texture. Save the result so we only have to load it once.
		TutorialCurrencyCoinAnimated ??= Mod.Assets.Request<Texture2D>("Content/Items/" + Name + "_Animated");

		// Get the frame of the animation.
		Rectangle sourceRectangle = TutorialCurrencyCoinAnimated.Frame(1, 8, frameY: frame);

		// Get the position of the item.
		Vector2 position = Item.position - Main.screenPosition;

		// Draw the item in the world.
		spriteBatch.Draw(TutorialCurrencyCoinAnimated.Value, position, sourceRectangle, lightColor, rotation, default, scale, SpriteEffects.None, 0f);

		return false; // Return false so the original sprite doesn't draw as well.
	}

	public override void PostDrawInWorld(SpriteBatch spriteBatch, Color lightColor, Color alphaColor, float rotation, float scale, int whoAmI)
	{
		// Spawn some dusts on the coin when thrown in the world.
		if (!Main.gamePaused && Main.instance.IsActive && lightColor.R > 60 && Main.rand.Next(500) - (Math.Abs(Item.velocity.X) + Math.Abs(Item.velocity.Y)) * 10f < (lightColor.R / 50f))
		{
			int sparkleDust = Dust.NewDust(Item.position, Item.width, Item.height, DustID.PlatinumCoin, 0f, 0f, 0, Color.White, 1f);
			Main.dust[sparkleDust].velocity *= 0f;
		}
	}
}
```

## Currency Class

Here is the class for the Tutorial Currency.

```cs
public class TutorialCurrency : CustomCurrencySingleCoin
{
	public static TutorialCurrency TutorialCurrencySystem; // Set in the mod class
	public static int TutorialCurrencyID; // Set in the mod class

	public TutorialCurrency(int coinItemID, long currencyCap, string CurrencyTextKey) : base(coinItemID, currencyCap)
	{
		this.CurrencyTextKey = CurrencyTextKey; // The name of the currency as a localization key.
		CurrencyTextColor = Color.LightBlue; // The color that the price line will be.

		// How large the icon for the currency will draw in the "Savings" list.
		// The Savings list will show up if you have this currency in your Piggy Bank and purchase an item that costs this currency.
		// Defender Medals are set to 0.8f
		CurrencyDrawScale = 1f; 
	}
	
	// The name of the currency is set to all lowercase by default.
	// So it'll show up as "Buy Price: 1 tutorial currency coin" for example.
	// Here is how the line that says the buy price is set.
	// This example is the same as vanilla but without the .ToLower() to leave it the original case.
	public override void GetPriceText(string[] lines, ref int currentLine, long price)
	{
		Color lineColor = CurrencyTextColor * (Main.mouseTextColor / 255f);
		lines[currentLine++] = $"[c/{lineColor.R:X2}{lineColor.G:X2}{lineColor.B:X2}:{Lang.tip[50].Value} {price} {Language.GetTextValue(CurrencyTextKey)}]";
	}

	// There are several other overrides that you can use for currencies as well, but you are unlikely to need them.
	// Accepts(Item item)
	//		Can decide whether or not you can use that currency to buy things.
	//		By default you can if the item is currency.
	// CombineStacks(out bool overFlowing, params long[] coinCounts)
	//		Used for combining stacks of coins into higher denominations.
	//		Doesn't actually do the stacking, just returns a number of what the stack is.
	// CountCurrency(out bool overFlowing, Item[] inv, params int[] ignoreSlots)
	//		Counts how much of the currency you have only in your inventory.
	// DrawSavingsMoney(SpriteBatch sb, string text, float shopx, float shopy, long totalCoins, bool horizontal = false)
	//		When purchasing and item that costs this currency and the currency is in your Piggy Bank, a "Savings" section will aprear to the right of the shop window.
	//		This show how many of this currency you have in your Piggy Bank.
	//		You can easily change the scale of the sprite by changing CurrencyDrawScale in the constructor.
	// GetItemExpectedPrice(Item item, out long calcForSelling, out long calcForBuying)
	//		Calls item.GetStoreValue(); and returns that value for both out parameters.
	// TryPurchasing(long price, List<Item[]> inv, List<Point> slotCoins, List<Point> slotsEmpty, List<Point> slotEmptyBank, List<Point> slotEmptyBank2, List<Point> slotEmptyBank3, List<Point> slotEmptyBank4)
	//		A complex method that tries to buy the shop item if you have the currency in your inventory, Piggy Bank, Safe, Defender's Forge, or Void Bag/Vault.
}
```

In this example, we are changing how the price line with the currency is drawn. If the name of our currency is "Tutorial Currency Coin", by default it will draw as "Buy Price: 1 tutorial currency coin". The name of the currency will be set to lowercase. The example above is just how the line is drawn normally, but without the function to make the name lowercase. You can customize this to say something different, too.

Loading our currency is the same as the vanilla item currency example above, but we use our mod item instead.

```cs
public override void Load()
{
	// Load a vanilla item as custom currency.
	// We set the localization path to the name of the currency.
	TutorialCurrency.TutorialCurrencySystem = new TutorialCurrency(ModContent.ItemType<TutorialCurrencyCoin>(), 9999L, "Mods.TownNPCGuide.Currency.TutorialCurrency");
	TutorialCurrency.TutorialCurrencyID = CustomCurrencyManager.RegisterCurrency(TutorialCurrency.TutorialCurrencySystem);
}
```

# Virtual Currency

This final example is much more complex. Can we make a currency that has no item aka a virtual currency? Yes!

This is much trickier because the currency system is designed expecting that the currency has an actual item.

First, we need to a place to store the virtual currency balance. `ModPlayer` is good if you want the currency to be per player. `ModSystem` can be used if you want the currency to be per world. Here is an extremely simple ModPlayer example.

```cs
// A simple ModPlayer that has our balance and saves our balance.
// Use ModSystem for a per world currency instead of per player.
public class VirtualCurrencyPlayer : ModPlayer
{
	public long VirtualCurrencyBalance = 0; // Our balance for the virtual currency.

	public override void SaveData(TagCompound tag)
	{
		tag["VirtualCurrencyBalance"] = VirtualCurrencyBalance;
	}

	public override void LoadData(TagCompound tag)
	{
		VirtualCurrencyBalance = tag.GetAsLong("VirtualCurrencyBalance");
	}
}
```

Use a `long` instead of an `int` because it has a high maximum range. If you want fractional numbers, use a `double` or `decimal` instead of a `float` for better precision and range.

Now for our currency's class. We need to implement several other methods because the original methods assume we have an item for our currency.

```cs
public class VirtualCurrency : CustomCurrencySingleCoin
{
	public static VirtualCurrency VirtualCurrencySystem; // Set in the mod class
	public static int VirtualCurrencyID; // Set in the mod class

	public VirtualCurrency(int coinItemID, long currencyCap, string CurrencyTextKey) : base(coinItemID, currencyCap)
	{
		this.CurrencyTextKey = CurrencyTextKey; // The name of the currency as a localization key.
		CurrencyTextColor = Color.LimeGreen; // The color that the price line will be.

		// How large the icon for the currency will draw in the "Savings" list.
		// The Savings list will show up if you have this currency in your Piggy Bank and purchase an item that costs this currency.
		// Defender Medals are set to 0.8f
		CurrencyDrawScale = 1f;
	}

	// The name of the currency is set to all lowercase by default.
	// So it'll show up as "Buy Price: 1 virtual currency" for example.
	// Here is how the line that says the buy price is set.
	// This example is the same as vanilla but without the .ToLower() to leave it the original case.
	public override void GetPriceText(string[] lines, ref int currentLine, long price)
	{
		Color lineColor = CurrencyTextColor * (Main.mouseTextColor / 255f);
		lines[currentLine++] = $"[c/{lineColor.R:X2}{lineColor.G:X2}{lineColor.B:X2}:{Lang.tip[50].Value} {price} {Language.GetTextValue(CurrencyTextKey)}]";
	}

	// Important: Needed so you can buy items without having the currency item.
	public override bool Accepts(Item item)
	{
		return true;
	}

	public override bool TryPurchasing(long price, List<Item[]> inv, List<Point> slotCoins, List<Point> slotsEmpty, List<Point> slotEmptyBank, List<Point> slotEmptyBank2, List<Point> slotEmptyBank3, List<Point> slotEmptyBank4)
	{
		// Purchasing logic.
		VirtualCurrencyPlayer modplayer = Main.LocalPlayer.GetModPlayer<VirtualCurrencyPlayer>();
		if (modplayer.VirtualCurrencyBalance >= price)
		{
			modplayer.VirtualCurrencyBalance -= price;
			return true;
		}
		return false;
	}

	// This shows up on the right side of the shop window.
	// Normally, this only shows up if you have the currency items in your Piggy Bank, Safe, Defender's Forge, or Void Bag/Vault, but this currency has no item.
	public override void DrawSavingsMoney(SpriteBatch sb, string text, float shopx, float shopy, long totalCoins, bool horizontal = false)
	{
		// How to get a texture from the currency item. Not needed for this example since this currency has no item.
		// int item = _valuePerUnit.Keys.ElementAt(0);
		// Main.instance.LoadItem(item);
		// Texture2D drawTexture = TextureAssets.Item[item].Value;
		
		totalCoins--; // We increased the actual count in CombineStacks by 1. Correct that here.

		// Here we are loading a custom texture to show in the Savings section.
		TownNPCGuide modInstance = ModContent.GetInstance<TownNPCGuide>();
		modInstance.VirtualCurrencyCoin ??= modInstance.Assets.Request<Texture2D>("Content/Currencies/VirtualCurrencyCoin");

		// Draw the texture and amount.
		int shift = ((totalCoins > 99) ? (-6) : 0);
		sb.Draw(modInstance.VirtualCurrencyCoin.Value, new Vector2(shopx + 11f, shopy + 75f), null, Color.White, 0f, modInstance.VirtualCurrencyCoin.Size() / 2f, CurrencyDrawScale, SpriteEffects.None, 0f);
		Utils.DrawBorderStringFourWay(sb, FontAssets.ItemStack.Value, totalCoins.ToString(), shopx + (float)shift, shopy + 75f, Color.White, Color.Black, new Vector2(0.3f), 0.75f);
	}

	// Important: Needed so you can buy items without having the currency item.
	public override long CountCurrency(out bool overFlowing, Item[] inv, params int[] ignoreSlots)
	{
		overFlowing = false;
		return Main.LocalPlayer.GetModPlayer<VirtualCurrencyPlayer>().VirtualCurrencyBalance;
	}

	// Needed for DrawSavingsMoney to show up at all times.
	public override long CombineStacks(out bool overFlowing, params long[] coinCounts)
	{
		overFlowing = false;
		// Add one so it'll never be 0. If it is 0, DrawSavingsMoney doesn't show up.
		return Main.LocalPlayer.GetModPlayer<VirtualCurrencyPlayer>().VirtualCurrencyBalance + 1;
	}
}
```

`Accepts()` and `CountCurrency()` are important so that we have buy items without having any items in our inventory.

The reason we add one to `CombineStacks()` is because we want the currency to show up in the Savings list, even if we have 0. If we do have 0, though, the balance won't show up. Adding 1 ensures that the `CombineStacks()` value never reports 0 (unless you make it so you can go into dept or something) and so the Savings list always shows up. We correct the additional count in `DrawSavingsMoney()`. Don't worry about this affecting the real balance, that is stored in your ModPlayer class which we aren't changing here.

Even though we don't have an item for our currency, we still want a currency icon that shows up in the Savings list. So, we load a texture that is stored in our mod class. ![VirtualCurrencyCoin](https://github-production-user-asset-6210df.s3.amazonaws.com/11262234/316223711-be86f087-b545-48a6-96ee-6dccaf6e0332.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240328%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240328T154603Z&X-Amz-Expires=300&X-Amz-Signature=d6899b9ddc5596a04728684c14dc7255a6c6bc9234242d56ea484022e6006907&X-Amz-SignedHeaders=host&actor_id=0&key_id=0&repo_id=0)

`TryPurchasing()` is where our purchasing logic is. The default logic for `CustomCurrencySingleCoin` is very complex because it checks for items in the players inventories and all of their banks. But since our currency is virtual, we don't need such complex logic.

```cs
internal Asset<Texture2D> VirtualCurrencyCoin; // Where our icon for the virtual currency is stored.

public override void Load()
{
	// Create a virtual currency. ItemID.None is set as the item because this currency has no item.
	VirtualCurrency.VirtualCurrencySystem = new VirtualCurrency(ItemID.None, 9999L, "Mods.TownNPCGuide.Currency.VirtualCurrency");
	VirtualCurrency.VirtualCurrencyID = CustomCurrencyManager.RegisterCurrency(VirtualCurrency.VirtualCurrencySystem);
}
```

It is up to you on how the player obtains this virtual currency. To give the player currency, it is usually as simple as `player.GetModPlayer<VirtualCurrencyPlayer>().VirtualCurrencyBalance++` or similar.
	
# Using the Currencies in a Shop

So we've made these custom currencies; how do we actually use it in our shops? It's easy! We do just like what we would do for setting a custom price, but we add an additional `shopSpecialCurrency` constructor and set that to our currency's ID.

```cs
npcShop.Add(new Item(ItemID.IronPickaxe) { shopSpecialCurrency = TutorialCurrency.TutorialCurrencyID, shopCustomPrice = 1});
npcShop.Add(new Item(ItemID.IronShortsword) { shopSpecialCurrency = TutorialCurrency.TutorialCurrencyID, shopCustomPrice = 25});
npcShop.Add(new Item(ItemID.IronBroadsword) { shopSpecialCurrency = TutorialCurrency.TutorialCurrencyID, shopCustomPrice = 50});

npcShop.Add(new Item(ItemID.Leather) { shopSpecialCurrency = VanillaItemAsCurrency.VanillaItemAsCurrencyID, shopCustomPrice = 5 });

npcShop.Add(new Item(ItemID.EchoBlock) { shopSpecialCurrency = VirtualCurrency.VirtualCurrencyID, shopCustomPrice = 3 });
```

***
* Previous page: [Rescuable Town NPC](Rescuable-Town-NPC)
* Next page: [Cross Mod Things](Cross-Mod-Things)
***