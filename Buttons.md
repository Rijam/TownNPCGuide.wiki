***
**This page was created for 1.4.5 tModLoader and describes content that is not currently available in the stable version of tModLoader.**

For the 1.4.4 and before page, see [Buttons (Pre‐1.4.5)](Buttons-(Pre‐1.4.5))
***

We've made it so our Town NPC has dialogue, but let's give them some buttons for us to click. For this, we override the `RegisterChatButtons(NPCInteractionList interactions)` hook.

```cs
// This hooks is where we register which buttons will show up when interacting the Town NPC.
// The "Close", "Happiness", and "Housing" buttons are automatically registered first.
public override void RegisterChatButtons(NPCInteractionList interactions) {

}
```

All Town NPCs come registered with the "Close", "Happiness", and "Housing" buttons (and Town Pets get a "Pet" button, too). The "Housing" button will show up in the Town NPC is homeless. If your Town NPC isn't affected by happiness or doesn't live in a home, the "Happiness" and "Housing" buttons simply won't appear.

We can add new buttons and control in what order they appear in the dialogue menu. Use the supplied `interactions` parameter to add or modify the buttons.

* `interactions.Prepend(NPCInteraction interaction)`
  * This will add a button to the beginning of the list.
* `interactions.Append(NPCInteraction interaction)`
  * This will add a button to the end of the list.
* `interactions.InsertBefore(NPCInteraction interactionToRegister, NPCInteraction interactionBefore)`
  * This will add a button before another specified button.
* `interactions.InsertAfter(NPCInteraction interactionToRegister, NPCInteraction interactionAfter)`
  * This will add a button after another specified button.
* `interactions.Disable(NPCInteraction interaction)`
  * This will hide a button from showing, but it will still be in the list internally.

Vanilla merchants have the "Shop" button come before the "Close" button, so let's add a shop button before the close button.

```cs
public override void RegisterChatButtons(NPCInteractionList interactions) {
	// Here we are registering our shop button before the close button.
	interactions.InsertBefore(NPCInteractions.Shop(), NPCInteractionDatabase.CloseButton);

	// NPCInteractionDatabase predefines CloseButton, HappinessButton, HousingButton, and PetButton, so we can use those directly.

	// The default internal shop name will be "Shop" and the default display name will be "Shop". This is fine if your Town NPC only has one shop.
	// See the shop section for more info.
}
```

Now we have a shop button that opens and empty shop.

You can also set additional buttons here. Some Town NPCs like the Painter, Dye Trader, Tavernkeep, and Party Girl have a second chat button. Here's an example with two shop buttons:

```cs
public const string Shop1 = "Shop1"; // The string we assign for the first shop. We define it here so we can use the variable without having the chance to mess up typing the string.
public const string Shop2 = "Shop2";

public override void RegisterChatButtons(NPCInteractionList interactions) {
	// Here we are registering our first shop button before the close button.
	// Shop1 is a string field that we've defined outside of this method.
	// Clicking this button will open the corresponding "Shop1" shop.
	interactions.InsertBefore(NPCInteractions.Shop(Shop1), NPCInteractionDatabase.CloseButton);
	
	// Our second shop button will be placed before the happiness button.
	// Clicking this button will open the corresponding "Shop2" shop.
	// We've also changed the display name of this button to a localization path so it can say something different.
	interactions.InsertBefore(NPCInteractions.Shop(Shop2, "Mods.TownNPCGuide.NPCs.TutorialTownNPC.UI.SecondButton"), NPCInteractionDatabase.HappinessButton);
}
```

Town NPCs can have an unlimited number of buttons registered to them, but only the first 32 buttons will be shown at a given time.

For creating custom buttons and advanced ordering techniques, see [Custom Chat Buttons](Custom-Chat-Buttons).

***
* Previous page: [Chat](Chat)
* Next page: [Shop](Shop)
***