***
**This page was created for 1.4.5 tModLoader and describes content that is not currently available in the stable version of tModLoader.**

For the 1.4.4 and before page, see [Buttons (Pre‐1.4.5)](Buttons-(Pre‐1.4.5))
***

See the [Buttons](Buttons) page the basics on how to register buttons for your Town NPC.

## How buttons are defined

Buttons are all `NPCInteraction` types. `NPCInteraction` (singular) is an abstract class that defines what a button can do. It contains some properties and abstract methods.

* `ShowExcalmation`
  * Set to true to display a small exclamation point next to the chat button.
* `LocalPlayer`
  * The local player instance of who is speaking to the NPC.
* `TalkNPC`
  * The instance of the NPC the player is speaking to. Will return null if the player is not speaking to any NPC.
* `TalkNPCType`
  * The NPC type of the NPC the player is speaking to. Will be 0 if the player is not speaking to any NPC.
* `Condition()`
  * Determines when this NPCInteraction can/will be shown.
  * Note that this will be checked every game update while the player is talking to the NPC.
* `GetText()`
  * The text of the button.
* `Interact()`
  * The action that happens when the button is clicked such as opening a shop.
  * Call `Main.DoNPCPortraitHop()` to make the portrait bounce if desired.
  * Assign `Main.npcChatText` to show new text in the Town NPC chat panel.
* `TryAddCoins(ref Color chatColor, out int coinValue)`
  * Adds a coin counter display to the right of the button if set to true.
  * `chatColor` Allows for the color of the button to be changed.
  * `coinValue` The value of coins to display. The value can be negative and it will display properly.
* `TextColor(ref Color chatColor, ref Color chatColorShadow, bool hoveringOverButton)`
  * Allows for the color of button to be changed.
  * `chatColor` The color of the button's text.
    * Defaults to a pale yellow color that pulses between `(190, 172, 95)` and `(255, 231, 127)`
    * Multiply your color or its alpha by `Main.mouseTextColor / 255f` to achieve a similar pulsing effect.
  * `chatColorShadow` The color of the text's background shadow.
    * Defaults to `Color.Black` and `Color.Brown` while hovering over the button.
  * `hoveringOverButton` This will be true if the mouse is hovering over the button.

## Vanilla pre-defined buttons

Vanilla has a lot of pre-defined buttons. They are all defined in the `NPCInteractions.Actions` class (plural NPCInteraction*s*).

* `NPCInteractions.Actions.OpenSign`
  * Used for editing a sign. This button won't show up on Town NPCs.
* `NPCInteractions.Actions.OpenShop`
  * Used to open a shop.
  * Use the helper method `NPCInteractions.Shop(string shopName = "Shop", string customTextKey = null)` instead.
* `NPCInteractions.Actions.StardewValleyBit`
  * Used by the Dryad to "Purify" a Joja Cola.
* `NPCInteractions.Actions.DryadPurification`
  * Used by the Dryad for the world status.
* `NPCInteractions.Actions.AnglerQuest`
* `NPCInteractions.Actions.PetAnimal`
  * The "Pet" button to pet a Town Pet.
  * This button instance is pre-defined by tModLoader with `NPCInteractionDatabase.PetButton`.
* `NPCInteractions.Actions.OldManCurse`
* `NPCInteractions.Actions.GuideTip`
* `NPCInteractions.Actions.TaxCollectorCollectTaxes`
* `NPCInteractions.Actions.NurseHeal`
* `NPCInteractions.Actions.CloseChat`
  * The "Close" button to close the chat window.
  * This button instance is pre-defined by tModLoader with `NPCInteractionDatabase.CloseButton`.
* `NPCInteractions.Actions.ReportHappiness`
  * The "Happiness" button to show the Town NPC's happiness dialogue.
  * This button instance is pre-defined by tModLoader with `NPCInteractionDatabase.HappinessButton`.
* `NPCInteractions.Actions.RequestHome`
  * The "Housing" button to show the Town NPC's dialogue about needing a home.
  * This button instance is pre-defined by tModLoader with `NPCInteractionDatabase.HousingButton`.
* `NPCInteractions.Actions.PartyGirlMusicSwap`
* `NPCInteractions.Actions.GuideReverseCrafting`
* `NPCInteractions.Actions.TinkererReforge`
* `NPCInteractions.Actions.StylistHairWindow`
* `NPCInteractions.Actions.DyeTraderRarePlant`
* `NPCInteractions.Actions.TavernkeepAdvice`

Unfortunately, most of the Town NPC specific buttons are hard coded to only display on their specific Town NPC. For example, adding `NPCInteractions.Actions.TinkererReforge` to your Town NPC won't show up because the button is set to only show on the Goblin Tinkerer. There is a way around this that will be covered below.

## Creating a custom button

To create a custom button, we simply need to create a new class that inherits `NPCInteraction` and override the abstract methods.

Here is a simple button that will change the dialogue of the Town NPC when clicked.
```cs
// Here is simple example of a custom button that is labeled "Awesomeify".
public class AwesomeifyButton : NPCInteraction {
	// This is the label of the button. This uses a literal string, but the best practice would be to use localization.
	public override string GetText() => "Awesomeify";

	// Here you can change when this button will show up.
	// We want the button to always be shown, so we return true.
	// Chat buttons are assigned per NPC, so we don't have to worry about specifying this button should only show for our NPC.
	// (No need to do something like this: TalkNPCType == ModContent.NPCType<ExamplePerson>();)
	public override bool Condition() => true;

	// When the button is clicked, this will run.
	public override void Interact() {
		// We can set the text in the chat box by setting Main.npcChatText.
		// This uses a literal string, but the best practice would be to use localization.
		Main.npcChatText = "Awesome!";
	}
}
```

Here is another example where the button has different color and a little exclamation point next to it.
```cs
public class ColoredButton : NPCInteraction
{
	public override string GetText() => "Colored Button";

	public override bool Condition() => true;

	public override void Interact() {
		// Do something here.
	}

	public override bool ShowExcalmation => true; // Makes the button have a small exclamation point next to it.

	// This hook lets you customize the color the chat button.
	public override void TextColor(ref Color chatColor, ref Color chatColorShadow, bool hoveringOverButton) {
		// Set the color to black and the shadow to light gray.
		// Multiply the color by * (Main.mouseTextColor / 255f) to give it that pulsating effect that text in Terraria has.
		chatColor = Color.Black * (Main.mouseTextColor / 255f);
		chatColorShadow = Color.LightGray;

		if (hoveringOverButton)
		{
			// Set the color to dark gray and the shadow to white when hovering over the button.
			chatColor = Color.DarkGray * (Main.mouseTextColor / 255f);
			chatColorShadow = Color.White;
		}
	}
}
```

### Copy of vanilla button

Here is an example custom shop button that only shows up during the day time.
```cs
// This a custom chat button that a modified copy of the NPCInteraction.Actions.OpenShop
// This button will only show up when it is day time.
public class OpenShopDayOnly(string shopName, string customTextKey = null) : NPCInteraction
{
	private string _shopName = shopName;
	private string _customTextKey = customTextKey;

	public override bool Condition() => Main.dayTime; // Make this button only show up during the day time.

	public override string GetText() {
		if (_customTextKey != null)
			return Language.GetTextValue(_customTextKey);

		return Lang.inter[28].Value;
	}

	public override void Interact() {
		Main.instance.OpenShop(NPCShopDatabase.GetShopName(LocalPlayer.TalkNPC.type, _shopName));
	}
}
```

Since all we are doing is changing the condition, we can simplify this if we inherit `NPCInteractions.Actions.OpenShop` instead.
```cs
// This a custom chat button that inherits NPCInteraction.Actions.OpenShop and makes changes.
// This button will only show up when it is day time.
public class OpenShopDayOnly2(string shopName, string customTextKey = null) : NPCInteractions.Actions.OpenShop(shopName, customTextKey) // Inherit the vanilla shop button.
{
	// Make this button only show up during the day time. Calling base is important just in case the parent class has its own condition.
	public override bool Condition() => base.Condition() && Main.dayTime;
}
```

As mentioned above, most of the vanilla Town NPC specific buttons are hard coded to only display on their specific Town NPC. For example, adding `NPCInteractions.Actions.TinkererReforge` to your Town NPC won't show up because the button is set to only show on the Goblin Tinkerer. We can get around that by creating our own custom button that inherits the vanilla button and changes the condition:
```cs
// This button lets any Town NPC that it is assigned to have the Goblin Tinkerer's reforge button.
public class MyTinkererReforge : NPCInteractions.Actions.TinkererReforge
{
	public override bool Condition() => true;
}
```

## Registering a custom button

## Ordering buttons

NPCInteractionList NPCInteractionList.Entry classes

***
* Previous page: [Rescuable Town NPC](Rescuable-Town-NPC)
* Next page: [Custom Currencies](Custom-Currencies)
***