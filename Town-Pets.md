Town Pets are much more involved because there are several extra things that are needed to get them to function like the vanilla Town Pets.
		
This example is a clone of the Town Cat. I highly recommend you use any of the existing Town Pets or Slimes for your sprite designs, otherwise you will need to write custom AI to make the frames work.
		
# Pet Sprites
		
As mentioned right above, I highly recommend basing your sprites off of the existing Town Pets or Slimes. Here are the sprites that are used in this example. The non-number sprites are used for autoloading and are "variant 0".
		
This Town Pet has 5 variants
		
`TutorialTownPet` ![TutorialTownPet](https://github.com/Rijam/TownNPCGuide/assets/11262234/9424f553-a27f-4e3d-abd6-76b75184e82e)
`TutorialTownPet_1` ![TutorialTownPet_1](https://github.com/Rijam/TownNPCGuide/assets/11262234/20edbe49-0c80-47d1-b646-d012bdbe9f66)
`TutorialTownPet_2` ![TutorialTownPet_2](https://github.com/Rijam/TownNPCGuide/assets/11262234/44db479d-2850-4e02-9c0f-adcf38aa4108)
`TutorialTownPet_3` ![TutorialTownPet_3](https://github.com/Rijam/TownNPCGuide/assets/11262234/fdadd4a2-299b-47fe-801a-502f2e52e383)
`TutorialTownPet_4` ![TutorialTownPet_4](https://github.com/Rijam/TownNPCGuide/assets/11262234/d1de0865-7012-47e0-af24-f09bfef2265c)

`TutorialTownPet_Head` ![TutorialTownPet_Head](https://github.com/Rijam/TownNPCGuide/assets/11262234/00e50334-698d-4ab0-91f8-77439ed0c95a)
`TutorialTownPet_1_Head` ![TutorialTownPet_1_Head](https://github.com/Rijam/TownNPCGuide/assets/11262234/30e72971-1b59-4c8d-ae76-66efbd8c229a)
`TutorialTownPet_2_Head` ![TutorialTownPet_2_Head](https://github.com/Rijam/TownNPCGuide/assets/11262234/f83c28fd-73ba-4065-8d49-b1245a84a192)
`TutorialTownPet_3_Head` ![TutorialTownPet_3_Head](https://github.com/Rijam/TownNPCGuide/assets/11262234/00b2bc2d-ea8b-4e52-a168-a9e07b5c085d)
`TutorialTownPet_4_Head` ![TutorialTownPet_4_Head](https://github.com/Rijam/TownNPCGuide/assets/11262234/f3053d6c-a8ea-4bd3-8e5a-6d4fdede86e9)

# ModSystem World Bool
		
First, we should make a bool for unlocking our Town Pet. Use a `ModSystem` class to store this bool and save and load it.
		
Here is a very basic example:

```cs
public class TownNPCGuideWorld : ModSystem {
	public static bool boughtTutorialTownPet = false;

	public override void SaveWorldData(TagCompound tag) {
		if (boughtTutorialTownPet) {
			tag["boughtTutorialTownPet"] = true;
		}
	}

	public override void LoadWorldData(TagCompound tag) {
		boughtTutorialTownPet = tag.ContainsKey("boughtTutorialTownPet");
	}

	public override void NetSend(BinaryWriter writer) {
		BitsByte flags = new BitsByte();
		flags[0] = boughtTutorialTownPet;
		writer.Write(flags);
	}

	public override void NetReceive(BinaryReader reader) {
		BitsByte flags = reader.ReadByte();
		boughtTutorialTownPet = flags[0];
	}
}
```
		
For more information, see [DownedBossSystem](https://github.com/tModLoader/tModLoader/blob/stable/ExampleMod/Common/Systems/DownedBossSystem.cs)

# Exchange ModPacket
		
Pet Licenses not only unlock the Town Pet, but they can also be used to change the variation of the Town Pet. To make exchanging work for our Town Pet will need to create a ModPacket for it. The reason for this will be more obvious in the License code. We need to use `HandlePacket()` in your `Mod` class.
		
Here is a very basic example for using packets:

```cs
public class TownNPCGuide : Mod
{
	public override void HandlePacket(BinaryReader reader, int whoAmI)
	{
		TownNPCGuideMessageType msgType = (TownNPCGuideMessageType)reader.ReadByte();

		switch (msgType)
		{
			case TownNPCGuideMessageType.TownPetUnlockOrExchange:
				// Call a custom function that we made in our License item.
				TutorialTownPetLicense.TutorialTownPetUnlockOrExchangePet(ref TownNPCGuideWorld.boughtTutorialTownPet, ModContent.NPCType<TutorialTownPet>(), "Mods.TownNPCGuide.NPCs.TutorialTownPet.UI.LicenseTutorialTownPetUse");
				break;
			default:
				break;
		}
	}
}

internal enum TownNPCGuideMessageType : byte
{
	TownPetUnlockOrExchange
}
```

The packet is super simple. It just calls a function once it is received to change the variation for the client.
		
# Pet Class
		
The Town Pet's class is where most of the action takes place, of course. We will create a new class inheriting `ModNPC` like you'd expect. A lot of the things we need here are similar to "regular" Town NPCs.

```cs
[AutoloadHead]
public class TutorialTownPet : ModNPC
{
	// Where our additional head sprites will be stored.
	internal static int HeadIndex1;
	internal static int HeadIndex2;
	internal static int HeadIndex3;
	internal static int HeadIndex4;

	private static ITownNPCProfile NPCProfile;

	public override void Load()
	{
		// Adds our variant heads to the NPCHeadLoader.
		HeadIndex1 = Mod.AddNPCHeadTexture(Type, Texture + "_1_Head");
		HeadIndex2 = Mod.AddNPCHeadTexture(Type, Texture + "_2_Head");
		HeadIndex3 = Mod.AddNPCHeadTexture(Type, Texture + "_3_Head");
		HeadIndex4 = Mod.AddNPCHeadTexture(Type, Texture + "_4_Head");
	}

	public override void SetStaticDefaults()
	{
		Main.npcFrameCount[Type] = 28;
		NPCID.Sets.ExtraFramesCount[Type] = 18; // The number of frames after the walking frames.
		NPCID.Sets.AttackFrameCount[Type] = 0; // Town Pets don't have any attacking frames.
		NPCID.Sets.DangerDetectRange[Type] = 250; // How far away the NPC will detect danger. Measured in pixels.
		NPCID.Sets.AttackType[Type] = -1;
		NPCID.Sets.AttackTime[Type] = -1;
		NPCID.Sets.AttackAverageChance[Type] = 1;
		NPCID.Sets.HatOffsetY[Type] = 0; // An offset for where the party hat sits on the sprite.
		NPCID.Sets.ShimmerTownTransform[Type] = false; // Town Pets don't have a Shimmer variant.
		NPCID.Sets.SpecificDebuffImmunity[Type][BuffID.Shimmer] = true; // But they are still immune to Shimmer.
		NPCID.Sets.SpecificDebuffImmunity[Type][BuffID.Confused] = true; // And Confused.
		NPCID.Sets.ExtraTextureCount[Type] = 0; // Even though we have several variation textures, we don't use this set.
		NPCID.Sets.NPCFramingGroup[Type] = 4; // How the party hat is animated to match the walking animation. Town Cat = 4, Town Dog = 5, Town Bunny = 6, Town Slimes = 7

		NPCID.Sets.IsTownPet[Type] = true; // Our NPC is a Town Pet
		NPCID.Sets.CannotSitOnFurniture[Type] = false; // True by default, but Town Cats can sit on furniture.
		NPCID.Sets.TownNPCBestiaryPriority.Add(Type); // Puts our NPC with all of the other Town NPCs.

		// Influences how the NPC looks in the Bestiary
		NPCID.Sets.NPCBestiaryDrawModifiers drawModifiers = new()
		{
			Velocity = 0.25f, // Draws the NPC in the bestiary as if its walking +0.25 tiles in the x direction
		};

		NPCID.Sets.NPCBestiaryDrawOffset.Add(Type, drawModifiers);

		NPCProfile = new TutorialTownPetProfile(); // Assign our profile.
	}
	public override void SetDefaults()
	{
		NPC.townNPC = true;
		NPC.friendly = true;
		NPC.width = 18;
		NPC.height = 20;
		NPC.aiStyle = NPCAIStyleID.Passive;
		NPC.damage = 10;
		NPC.defense = 15;
		NPC.lifeMax = 250;
		NPC.HitSound = SoundID.NPCHit1;
		NPC.DeathSound = SoundID.NPCDeath6;
		NPC.knockBackResist = 0.5f;
		NPC.housingCategory = 1; // This means it can share a house with a normal Town NPC.
		AnimationType = NPCID.TownCat; // This example matches the animations of the Town Cat.
	}
	public override void SetBestiary(BestiaryDatabase database, BestiaryEntry bestiaryEntry)
	{
		bestiaryEntry.Info.AddRange(new IBestiaryInfoElement[]
		{
			BestiaryDatabaseNPCsPopulator.CommonTags.SpawnConditions.Biomes.Surface,
			new FlavorTextBestiaryInfoElement("Mods.TownNPCGuide.NPCs.TutorialTownPet.Bestiary")
		});
	}

	public override bool CanTownNPCSpawn(int numTownNPCs)
	{
		// If we've used the License, our Town Pet can freely respawn.
		if (TownNPCGuideWorld.boughtTutorialTownPet)
		{
			return true;
		}
		return false;
	}

	public override ITownNPCProfile TownNPCProfile()
	{
		// Vanilla Town Pets use Profiles.VariantNPCProfile() to set the variants, but that doesn't work for us because
		// it uses Main.Assets.Request<>() which won't find mod assets (ModContent.Request<>() is needed instead).
		// So, we make our own NPCProfile. (See Below)
		return NPCProfile;
	}

	// Create a bunch of lists for our names. Each variant gets its own list of names.
	public readonly List<string> NameList0 = new ()
	{
		"Tutorial", "Guide", "Example"
	};
	public readonly List<string> NameList1 = new()
	{
		"Bob", "Bill", "Billy-bob"
	};
	public readonly List<string> NameList2 = new()
	{
		"John", "Jane"
	};
	public readonly List<string> NameList3 = new()
	{
		"Sir Fluffykins of the Dungeon", "Nugget", "Snausages", "big butts and I cannot lie", "Skadoodles"
	};
	public readonly List<string> NameList4 = new()
	{
		"Blinky", "Pinky", "Inky", "Clyde"
	};

	public override List<string> SetNPCNameList()
	{
		return NPC.townNpcVariationIndex switch // Change the name based on the variation.
		{
			0 => NameList0,
			1 => NameList1, // Will be the Shimmered variant if your NPC has a shimmer variant.
			2 => NameList2,
			3 => NameList3,
			4 => NameList4,
			_ => NameList0
		};
	}

	public override string GetChat()
	{
		WeightedRandom<string> chat = new();

		chat.Add("*Tutorial Town Pet noises*");

		return chat;
	}

	public override void SetChatButtons(ref string button, ref string button2)
	{
		button = Language.GetTextValue("UI.PetTheAnimal"); // Pet
	}

	public override bool CanGoToStatue(bool toKingStatue)
	{
		return false; // Don't go to King or Queen statues. (Default is false so this technically isn't needed.)
	}
}
```
	
Similarly to Shimmer variants, we have several head variants that we need to load and store for our Town Pet. This example is has 5 variants and is based on the Town Cat.
	
Some of the important differences are:
* `NPCID.Sets.IsTownPet[Type] = true` This will tell the game that your NPC is a Town Pet.
* `NPCID.Sets.CannotSitOnFurniture[Type] = true` Town Cats can sit on furniture, but Town Dogs, Town Bunnies, and Town Slimes cannot.
* `NPCID.Sets.TownNPCBestiaryPriority.Add(Type)` Groups your NPC with the other Town NPCs.
* `NPC.housingCategory = 1` This tells the game that this NPC can share homes with other Town NPCs, like the other Town Pets.
	
Vanilla Town Pets do not have Shimmer variants. If you decide to make it so your Town Pet has a Shimmer variant, keep in mind that variant 1 will be the Shimmer variant. More on this in the ITownNPCProfile section. 
		
# Pet ITownNPCProfile
	
Vanilla Town Pets use `Profiles.VariantNPCProfile()` to define all of their variants. This won't work for us, unfortunately. `VariantNPCProfile()` uses `Main.Assets.Request<>()` to load the textures which only works for vanilla ones. We need `ModContent.Request<>()` for modded textures. So, we have to create our own ITownNPCProfile.

```cs
public class TutorialTownPetProfile : ITownNPCProfile
{
	private static readonly string filePath = "TownNPCGuide/Content/NPCs/TownNPCs/TownPets/TutorialTownPet";

	// Load all of our textures only one time during mod load time.
	private readonly Asset<Texture2D> variant0 = ModContent.Request<Texture2D>(filePath);
	private readonly Asset<Texture2D> variant1 = ModContent.Request<Texture2D>($"{filePath}_1");
	private readonly Asset<Texture2D> variant2 = ModContent.Request<Texture2D>($"{filePath}_2");
	private readonly Asset<Texture2D> variant3 = ModContent.Request<Texture2D>($"{filePath}_3");
	private readonly Asset<Texture2D> variant4 = ModContent.Request<Texture2D>($"{filePath}_4");
	private readonly int headIndex0 = ModContent.GetModHeadSlot($"{filePath}_Head");


	public int RollVariation()
	{
		int random = Main.rand.Next(5); // 5 variants; 0 through 4.

		// If your Town Pet has a shimmer variant:
		// townNpcVariationIndex of 1 makes it shimmered, even when it isn't.
		// if (random == 1) {
		//	random = 5; // So variation 1 becomes number 5.
		// }

		return random;
	}

	public string GetNameForVariant(NPC npc) => npc.getNewNPCName();

	public Asset<Texture2D> GetTextureNPCShouldUse(NPC npc)
	{
		return npc.townNpcVariationIndex switch
		{
			0 => variant0,
			1 => variant1, // Will be the Shimmered variant if your NPC has a shimmer variant.
			2 => variant2,
			3 => variant3,
			4 => variant4,
			_ => variant0
		};
	}

	public int GetHeadTextureIndex(NPC npc)
	{
		return npc.townNpcVariationIndex switch
		{
			0 => headIndex0,
			1 => TutorialTownPet.HeadIndex1, // Will be the Shimmered variant if your NPC has a shimmer variant.
			2 => TutorialTownPet.HeadIndex2,
			3 => TutorialTownPet.HeadIndex3,
			4 => TutorialTownPet.HeadIndex4,
			_ => headIndex0
		};
	}
}
```

# Pet License
	
Now onto our Pet License item. ![TutorialTownPetLicense](https://github.com/Rijam/TownNPCGuide/assets/11262234/35b6c834-7a01-4028-8865-f11dfa2afeec)

```cs
public class TutorialTownPetLicense : ModItem
{
	public override void SetDefaults()
	{
		Item.useStyle = ItemUseStyleID.HoldUp;
		Item.consumable = true;
		Item.useAnimation = 45;
		Item.useTime = 45;
		Item.UseSound = SoundID.Item92;
		Item.width = 28;
		Item.height = 28;
		Item.maxStack = Item.CommonMaxStack;
		Item.SetShopValues(ItemRarityColor.Green2, Item.buyPrice(0, 5));
	}

	public override void OnConsumeItem(Player player)
	{
		int npcType = ModContent.NPCType<TutorialTownPet>(); // The NPC Type for the Town Pet.
		if (player.whoAmI == Main.myPlayer && player.itemAnimation > 0)
		{
			// Only do something if the License hasn't been used before or the Town Pet exists in the world.
			if (!TownNPCGuideWorld.boughtTutorialTownPet || NPC.AnyNPCs(npcType))
			{
				player.ApplyItemTime(Item); // Make it so the player uses the item for the useAnimation.
				TutorialTownPetUnlockOrExchangePet(ref TownNPCGuideWorld.boughtTutorialTownPet, npcType, "Mods.TownNPCGuide.NPCs.TutorialTownPet.UI.LicenseTutorialTownPetUse"); // Modified NPC.UnlockOrExchangePet method.
			}
		}
	}
	public override bool? UseItem(Player player)
	{
		// Only consume the item if it is going to do something.
		if (!TownNPCGuideWorld.boughtTutorialTownPet || NPC.AnyNPCs(ModContent.NPCType<TutorialTownPet>()))
		{
			return true;
		}
		return null;
	}

	/// <summary>
	/// <br>The vanilla method NPC.UnlockOrExchangePet will not work for our modded Town Pets because the NetMessage only works with vanilla NPCs.</br>
	/// <br>This version uses a ModPacket for that instead.</br>
	/// </summary>
	/// <param name="petBoughtFlag">The bool that determines if the License has been used once. Doesn't really have anything to do with buying.</param>
	/// <param name="npcType">The NPC Type for the Town Pet.</param>
	/// <param name="textKeyForLicense">The localization path for when the License has been used for the first time.</param>
	public static void TutorialTownPetUnlockOrExchangePet(ref bool petBoughtFlag, int npcType, string textKeyForLicense)
	{
		Color color = new(50, 255, 130);
		if (Main.netMode == NetmodeID.MultiplayerClient)
		{
			if (!petBoughtFlag || NPC.AnyNPCs(npcType))
			{
				ModPacket packet = ModContent.GetInstance<TownNPCGuide>().GetPacket();
				packet.Write((byte)TownNPCGuideMessageType.TownPetUnlockOrExchange);
				packet.Send();
			}
		}
		else if (!petBoughtFlag)
		{
			petBoughtFlag = true;
			ChatHelper.BroadcastChatMessage(NetworkText.FromKey(textKeyForLicense), color);
			NetMessage.TrySendData(MessageID.WorldData);
		}
		else if (NPC.RerollVariationForNPCType(npcType))
		{
			ChatHelper.BroadcastChatMessage(NetworkText.FromKey("Misc.PetExchangeSuccess"), color);
		}
		else
		{
			ChatHelper.BroadcastChatMessage(NetworkText.FromKey("Misc.PetExchangeFail"), color);
		}
	}
}
```
	
We need to create our own copy of `NPC.UnlockOrExchangePet()` because the vanilla one uses a NetMessage that is hardcoded to only support the vanilla Town Pets. Instead, we send our ModPacket that we defined earlier. Using the item only runs client side, so unlocking and exchanging the pet won't work. The packet is sent out to other players so that they also run the code that does the unlocking and exchanging.
		
# Petting Detour
	
Our Town Pet is complete! However, depending on the sprite of your Town Pet, you may notice that the player stands in an unideal spot when petting them and/or the angle of their arm isn't correct. The only way we can change this is to use a Detour.
	
Additionally, if your Town Pet is allowed to sit on chairs, you may notice that they don't actually raise up to sit at the height of the chair. We can use a Detour to fix that, too.
	
```cs
public class PetDetour : ModSystem
{
	// The position of the player and the angle of their arm when petting is hardcoded.
	// We can use a Detour to change it for our Town Pet.

	public override void Load()
	{
		Terraria.On_Player.GetPettingInfo += Player_Hook_GetPettingInfo; // Load and apply our Detour.
		Terraria.On_Main.NPCAddHeight += Main_Hook_NPCAddHeight;
	}

	private delegate void orig_Player_GetPettingInfo(Player self); // Create a delegate because the original method is private.

	// Create our Detour
	private static void Player_Hook_GetPettingInfo(Terraria.On_Player.orig_GetPettingInfo orig, Player self, int animalNpcIndex, out int targetDirection, out Vector2 playerPositionWhenPetting, out bool isPetSmall)
	{
		// Run the vanilla code first.
		orig(self, animalNpcIndex, out targetDirection, out playerPositionWhenPetting, out isPetSmall);

		// Vanilla code
		/*
		int num = 36; // <--- distance multiplier
		isPetSmall = false;
		switch (nPC.type)
		{
			case 637: // <--- Town Cat
				isPetSmall = true;
				num = 28;
				break;
			case 656:
				isPetSmall = true;
				num = 24;
				break;
			case 670:
			case 678:
			case 679:
			case 680:
			case 681:
			case 683:
				isPetSmall = true;
				num = 26;
				break;
			case 682:
				isPetSmall = true;
				num = 22;
				break;
			case 684:
				isPetSmall = true;
				num = 20;
				break;
		}

		playerPositionWhenPetting = nPC.Bottom + new Vector2(-targetDirection * num, 0f);
		*/

		// If the NPC type is our Town Pet
		if (Main.npc[animalNpcIndex].type == ModContent.NPCType<TutorialTownPet>())
		{
			// Since the default distance multiplier is 36 and our Town Pet mimics the Town Cat which as a multiplier of 28,
			// we will move the position by 8 to match.
			// The position also depends on the width of the NPC's hitbox.
			playerPositionWhenPetting += new Vector2(targetDirection * 8f, 0f);

			// isPetSmall will make the arm angled down. Otherwise it is angled slightly up.
			isPetSmall = true;
		}
	}

	// Since our Town Pet can sit in chairs, we want to them to be moved up visually to match the height of the chair.
	private static float Main_Hook_NPCAddHeight(Terraria.On_Main.orig_NPCAddHeight orig, NPC theNPC)
	{
		// The NPC is our Town Pet and the Town Pet is sitting.
		if (theNPC.type == ModContent.NPCType<TutorialTownPet>() && theNPC.ai[0] == 5f)
		{
			// Move 14 pixels up. This matches the Town Cat.
			return -14f * theNPC.scale;
		}

		// Otherwise, run the vanilla code.
		return orig(theNPC);
	}

	// Still have other issues:
	// Chat bubble when hovering over the NPC isn't shifted up when sitting. Main.DrawNPCChatBubble()
	// Party hat isn't in the correct position. Main.DrawNPCExtras()
}
```
	
Shifting the drawing of the Town Pet up when sitting on chairs opens other cans of worms. Now the chat bubble when hovering over the Town Pet isn't shifted up either. You may also notice that the party hat is not really in the correct spot ever. Unfortunately, both of those issues are much more difficult to fix. The way to adjust them are in `Main.DrawNPCChatBubble()` and `Main.DrawNPCExtras()` respectively and would require IL Edits to change them.

***
* Previous page: [AI](AI)
* Next page: [Conclusion](Conclusion)
***