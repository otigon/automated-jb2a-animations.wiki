## Custom Item Menus

#**Contents**  

* [Overview](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#overview)  
* [General Options](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#general-options)  
* [Customize Animation Menus](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#customize-animation-menus)  
  
# OVERVIEW
Clicking the A-A button on and item's title bar opens the customization menu.  
  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/newGeneral.jpg">
</p>  
  
# GENERAL OPTIONS  
  
As shown above, there are several options available in the **General Settings**  
1. **Disable Animation:** Disables the animation for this specific Item  
2. **Play Below Token:** If checked, plays the animation BELOW the token  
3. **Animate from Ammunition:** DND 5E ONLY option. If the item uses ammunition, you can check this to use the Animation defined on that AMMO item instead.  
4. **Customize Animation:** Check this box to uniquely define a custom animation for this item. This OVERRIDES any Automatic Recognition for the Item.  
  
# CUSTOMIZE ANIMATION MENUS  
  
**OPTIONS**  
* [MELEE](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#melee)    
* [RANGE](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#range)  
* [ON TOKEN](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#on-token)  
* [TEMPLATES](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#templates)  
* [AURAS](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#auras)  
* [PRESETS](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#presets)  
  
## MELEE  
  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/newMelee.jpg">
</p>  
  
### NOTE: The GENERIC Damage Menu is now merged into the MELEE Menu  
  
**ANIMATION**  
Define the Primary Animation to be used  
* **TYPE:** Choose between Weapon and Generic Damage (Generic for JB2A Patreon ONLY)  
* **Animation:** Choose an Animation  
* **Variant/Color:** Choose the Variant and Color of the Animation. Not all animations have multiple variants!  
* **Repeat:** Number of times the Animation should repeat itself  
* **Delay:** Delay between REPEATS  
* **Scale:** Adjust the Scale of the Animation  
* **Custom:** Check this box to select a CUSTOM animation from either a File Path, or copy/paste a Database Path from the Sequencer Database Viewer  
  
**RANGE ANIMATION SWITCH**  
Defines the Animation Switch if you are not directly next to your Target  
* **Range Switch:** DEFAULT: ENABLED; Options: Disable / Custom  
ENABLED: If a RANGE variant animation of the Melee Weapon is present, it will use that.  
Custom: Choose the Animation/Variant/Color of the Range Switch Animation.  
  
* **Range Detection:** DEFAULT: AUTOMATIC; Option: Manual  
AUTOMATIC: DnD5e and PF2e ONLY  
MANUAL: Set the Grid Square/Hex distance from Target to use the Range Animation instead of Melee  
  
* [Add Explosion](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#add-explosion)  
  
## RANGE  
  
### NOTE: The Ranged Weapons and Attack Spells menus are now COMBINED in the Range Menu    
  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/newRange.jpg">
</p>  
  
**ANIMATION**  
Define the Primary Animation to be used  
* **TYPE:** Choose between Weapon and Spells  
* **Animation:** Choose an Animation  
* **Variant/Color:** Choose the Variant and Color of the Animation. Not all animations have multiple variants!  
* **Repeat:** Number of times the Animation should repeat itself  
* **Delay:** Delay between REPEATS  
  
* [Add Explosion](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#add-explosion)  
  
## ON TOKEN  
  
### NOTE: The Creature, Healing Spells, Self and Target Effects Menus are now COMBINED in the On Token Menu     
  

<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/newOnToken.jpg">
</p>  
  
**ANIMATION**  
Define the Primary Animation to be used  
* **PLAY ON:** Define how the Animation should be played. OPTIONS: Source, Target, Target Default Self, Both  
**Source:** The Animation ONLY plays on the **"casting"** token  
**Target:** The Animation ONLY plays on the **"targeted"** token  
**Target Default Self:** The Animation plays ONLY on the Target if there is one, otherwise will play on the Source Token  
**Both:** The Animation plays on BOTH the Target and Source token  
* **TYPE:** Choose between Spells, Creature Attacks or Explosions  
* **Animation:** Choose an Animation  
* **Variant/Color:** Choose the Variant and Color of the Animation. Not all animations have multiple variants!  
* **Repeat:** Number of times the Animation should repeat itself  
* **Delay:** Delay between REPEATS  
* **Scale:** Adjust the Scale of the Animation  
* **Custom:** Check this box to select a CUSTOM animation from either a File Path, or copy/paste a Database Path from the Sequencer Database Viewer  
  
* [Add Explosion](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus#add-explosion)  
  
## ADD EXPLOSION  
  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/newAddExplosion.jpg">
</p>  
  
### NOTE: Explosions can be added to the 3 Menu choices outlined above: Melee, Range, On Token  
  
* **Animation:** Choose an Animation  
* **Variant/Color:** Choose the Variant and Color of the Animation. Not all animations have multiple variants!  
* **Delay:** Use this option to help "time" the explosion to occur when you want it to    
* **Radius:** Adjust the Size of the Explosion by the number of Grid Squares as RADIUS  
* **Custom:** Check this box to select a CUSTOM animation from either a File Path, or copy/paste a Database Path from the Sequencer Database Viewer  
  
* **AUDIO:** Check this box to choose and Audio file to play with the Explosion  
  
## TEMPLATES  
  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/newTemplates.jpg">
</p>  
  
**ANIMATION**  
Define the Primary Animation to be used  
* **TEMPLATE TYPE:** Choose the TYPE of Template defined on the Item. 
* **Animation:** Choose an Animation  
* **Variant/Color:** Choose the Variant and Color of the Animation. Not all animations have multiple variants!  
* **Repeat:** Number of times the Animation should repeat itself  
* **Delay:** Use this option to help "time" the explosion to occur when you want it to  
* **REMOVE TEMPLATE:** If checked, the Template will be removed after placement on the Canvas  
* **Custom:** Check this box to select a CUSTOM animation from either a File Path, or copy/paste a Database Path from the Sequencer Database Viewer  
* **PERSISTENT:** If Checked, the animation will PERSIST on the Canvas until removed.  
* **Persistent Type:** When the PERSISTENT option is checked, you can choose how you want the effect to be placed with the following options:  
  
**Circle and Square Template Options ONLY:**  
**Overhead Tile:** Creates the effect as a Foundry Overhead Tile, and populates with options to set the Opacity of the effect, Occlusion Mode and Alpha for the effect. This requires the SOCKETLIB module to allow players to place the tiles on the canvas.  
**Ground Tile:** Creates the effect as a Foundry Tile below the tokens.  
  
**All Template options can use:**  
**Sequencer Effect:** Places the effect on the Canvas using SEQUENCER. To delete this effect, use the Sequencer Effect Manager. This is found on the First LEFT HAND menu. GM's can delete all effects, and Players (with at LEAST trusted permissions) can delete their own effects.  
  
## AURAS  
  
### NOTE: Auras are removed by using the SEQUENCER EFFECT MANAGER  
  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/newAuras.jpg">
</p>  
  
**ANIMATION**  
Define the Primary Animation to be used  
* **Animation:** Choose an Animation  
* **Variant/Color:** Choose the Variant and Color of the Animation. Not all animations have multiple variants!  
* **Radius:** Adjust the Size of the Explosion by the number of Grid Squares as RADIUS  
* **OPACITY:** Set the Opacity/Alpha of the animation  
* **IGNORE TARGETS:** If checked, targets will be ignored when the Item is used  
* **Custom:** Check this box to select a CUSTOM animation from either a File Path, or copy/paste a Database Path from the Sequencer Database Viewer  
  
## PRESETS  

### NOTE: Presets are for specific Sequence Effects that do not fall into other categories  
  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/newPresets.jpg">
</p>  
  

**CHOOSE A PRESET:** Choose the type of Preset to be used  
**OPTIONS:** Options for each Preset vary, but ensure that all fields are populated  