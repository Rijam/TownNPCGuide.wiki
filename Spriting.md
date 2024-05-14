Your Town NPC needs a sprite in order to be seen! Unlike player sprites, Town NPC sprites are a little more flexible. Still, there are some things you should follow.

This guide may say sprite or texture interchangeably. While there is technically a difference, this guide does not differentiate between the two terms.

## Design
The design of your Town NPC can be almost whatever you want.

If you want your design to be similar to vanilla Terraria's Town NPC designs, here are some things to keep in mind: Male Town NPCs have the same design as the male player, but female Town NPCs are much thinner, even thinner than the female player. Here are examples of a male and female design.

Male: ![TutorialTownNPC_MaleSingle](https://user-images.githubusercontent.com/11262234/224464074-911f472f-65e6-4724-94fc-8dff2b19015e.png)
 Female: ![TutorialTownNPC_FemaleSingle](https://user-images.githubusercontent.com/11262234/224464076-4530614a-94a1-4375-9bed-86b4c7cb9d18.png)

The legs, arms, hands, and chest of the female design are skinnier than the male design. This does differ, though. For example, the Zoologist's arms are one pixel longer and the Nurse and the Princess have wider arms. Both the male and female designs are the same height, though.

## Head Icon
Every Town NPC requires* a head icon. The head icon is shown on the map and is needed for the housing menu/banners. If you fail to have a working head icon, players will not be able to move which house your Town NPC lives in and the head icon will be invisible.

The head icon is usually just a cut out of the Town NPC's head.

![TutorialTownNPC_Head](https://user-images.githubusercontent.com/11262234/224464080-b0aa31ab-e7ea-4a33-b0d8-619a0e1f8ad1.png)

*If you are making a Skeleton Merchant like Town NPC, it technically doesn't count as a Town NPC. See Example Bone Merchant for more information.

## Frames
Town NPCs follow specific framing to display correctly. In this guide, we will be counting the frame numbers starting from 0.
* Frame 0: Idle
  * The normal standing pose of the Town NPC
* Frame 1: Jumping/Falling
  * The frame that is used when the Town NPC jumps or is falling
* Frame 2-15: Walking frames
  * There are 14 (total) walking frames. This is the same number as the player's walking frames.
  * If you extracted the vanilla assets, you may have noticed some of the female Town NPCs only have 12 walking frames. You can make your sprite only have 12 frames (or other amounts) if you set up the code correctly, but it will cause the party hat to bounce weirdly when walking. 14 walking frames is the amount for Terraria's players, too.
* Frame 16, 17: Raising arm
  * These two frames are used when the Town NPC is talking or playing Rock Paper Scissors.
* Frame 18: Sitting
  * This frame is used when the Town NPC sits in a chair, typically at night time.
  * *Advanced note: The sprite is drawn on the screen 2 real pixels higher than where the NPC normally is drawn. Do not worry about this when creating the sprite, but it is useful to know for drawing glow masks and other effects. See [Advanced - Drawing](Drawing)
* Frame 19: Talking
  * This frame is used when the Town NPC is talking. Depending on the design of your Town NPC, it may not make sense to have their mouth visible.
* Frame 20: Blinking/Eyes Closed
  * Occasionally the Town NPC will blink. This frame is used for when the eyes are closed.
* Frame 21+: Attacking frames
  * Depending on the style that your Town NPC will attack, the number of frames varies.
  * Throwing, Shooting, and Melee attacks all have 4 attacking frames.
    * For shooting attacks, if the Town NPC is aiming straight ahead, it will instead use the second arm raised frame.
  * Magic attacks only have 2 frames.
  * The Guide and Traveling Merchant have 5 frames for their shooting frames.

Here are some examples to visualize the framing of Town NPCs. The magenta lines in the second image are the "padding" between frames. See the Spriting Guide for more information on padding. For the attacking frames, TH stands for throwing, SH for shooting, MA for magic, and ME for melee.

![TownNPCTemplate_FrameNumbers](https://user-images.githubusercontent.com/11262234/224463962-8d082dc1-5daf-4056-9498-4a040bd41bab.png)
![TownNPCTemplate_ColoredLabeled](https://user-images.githubusercontent.com/11262234/224459776-3e451bac-a9a0-4c67-97bb-7b90c3935e66.png)
![TutorialTownNPC_Body](https://user-images.githubusercontent.com/11262234/225553351-0ff2789d-a381-43bf-b4d5-554665ee6aec.png)

Your Town NPC size *does not* need to follow the template above. Most vanilla Town NPCs are the same size as the template above. Town NPCs like the Wizard who have a tall hat have taller frames. You can also make your frames wider. You just need to meake sure your frames are all a consistent width and height.

One thing to keep in mind: the width and the height of the frame will be the bounding box (not to be confused with the hitbox/hurtbox, that is set with `NPC.width` and `NPC.height`) of the Town NPC. The bounding box is used for displaying the NPC's name when hovering over them and interacting with them.

For this guide, we will be using this sprite which has 25 total frames (0-24)

![TutorialTownNPC](https://user-images.githubusercontent.com/11262234/225559469-10808448-4693-4ab9-b1c7-64b320fcbc93.png)

For a female sprite, check the [Profile](Profile) section.

## Extract Vanilla Sprites
Use a tool such as [TConvert](https://forums.terraria.org/index.php?threads/61706/) to extract the vanilla assets. Most of the sprites will be in the `Images/TownNPCs` folder. The remaining sprites will be named `NPC_#`. Use [this page](https://terraria.wiki.gg/wiki/NPC_IDs) to find the NPC ID for the Town NPC you are looking for.

## Player Renderer Mod

The [Player Renderer](https://steamcommunity.com/sharedfiles/filedetails/?id=2830137447) mod created by Auxves will render your current player into a Town NPC sprite sheet. It works with modded items and modded hairstyles. The mod does a pretty good job at generating a sprite sheet for you, but there are a few things you should keep in mind/need to do manually still.
* The size of the frames generated by this mod are different from the template provided above and from the player's frames for equipment. This isn't a necessarily a bad thing, the frames can be any size, but it means they will not line up with the template or equipment items if you want to edit the sprite sheet.
* The mod renders what you see. That means things like the Shroomite or Vortex stealth will make the render almost completely invisible.
* Extra tall hats, such as the Wizard Hat, will overlap frames.
* Wide accessories, like wings, might get cut off.
* The mod renders everything in the player draw layers. That includes some extra things like the Solar Flare shield.
* The mod creates a head icon automatically, but you'll need to crop it still.
* The raise hand frames, sitting frame, talking frame, and attacking frames will need manual touch ups.

This mod can provide a great starting point for designing your Town NPC. Most notably the walking frames, which are the most annoying parts of the sprite sheet to create.

***
* Previous page: [Preliminaries and What are Town NPCs?](Preliminaries-and-What-are-Town-NPCs%3F)
* Next page: [Create Your Town NPC's Class](Create-Your-Town-NPC's-Class)
***