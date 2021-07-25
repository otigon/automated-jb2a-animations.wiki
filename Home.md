# Welcome to the Automated Animations wiki!

## Table of Contents  
* [Module Settings](https://github.com/otigon/automated-jb2a-animations/wiki/Module-Settings)
* [Automatic Recognition](https://github.com/otigon/automated-jb2a-animations/wiki/Automatic-Recognition)
* [Item Settings](https://github.com/otigon/automated-jb2a-animations/wiki#item-settings)
* [Customizing Animations](https://github.com/otigon/automated-jb2a-animations/wiki#customize-animation)
* [Animation Options](https://github.com/otigon/automated-jb2a-animations/wiki#options)

## Item Settings  
**On all Item Sheets, you can find the A-A button in the Title Bar. Clicking this opens the Animation Settings menu.**  

<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/ItemTab.JPG">
</p>  
  
**Clicking on this button spawns the Animation Settings window.**
  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/AnimationSettings.JPG">
</p>  
  
**From this menu, there are several items to take note of.**  
  
**The TOP menu contains the Window Tabs for different settings:**  
* **Animations**: This is the Primary page where you can change all of the Item animation settings  
* **Audio**: The Audio tab allows you to set specific audio for the item when it is used. (Will be updated soon)  
* **TokenFX**: The TokenFX tab allows for Animations to be played on the SOURCE Token and TARGET Token.  
  
1. If the item is an automatically recognized animation, you will see it noted in the Grey Box stating the _**XXX is recognized as the XXX animation**_  
> * Color options are available from the drop-down below this box to change the color of the automatically recognized animation. This typically requires the JB2A Patreon module to be installed.
2. **Check this box to disable Animations**: This checkbox allows you to disable all Animations on an Item  
3. **Play Animation Underneath Token**: Toggle whether the Animation will be rendered ABOVE or BELOW the token.  
4. [**Customize Animation**](https://github.com/otigon/automated-jb2a-animations/wiki#customize-animation):  Enable a custom animation for this item.  

## Customize Animation  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/CustomAnimation.JPG">
</p> 

With the **Customize Animation** box checked, you have the option to choose from a variety of Animation Types:  
* [**Melee Animation**](https://github.com/otigon/automated-jb2a-animations/wiki/Attack-Animations): Options for JB2A Melee Weapon Animations
* [**Melee Damage**](https://github.com/otigon/automated-jb2a-animations/wiki/Attack-Animations): Options for JB2A Generic Damage and Unarmed / Flurry of Blows animations
* [**Ranged Weapon**](https://github.com/otigon/automated-jb2a-animations/wiki/Attack-Animations): Options for all JB2A Range Weapon animations
* [**Creature Attack**](https://github.com/otigon/automated-jb2a-animations/wiki/Attack-Animations): Options for the Bite and Claw JB2A animations
* [**Attack Spell**](https://github.com/otigon/automated-jb2a-animations/wiki/Attack-Animations): Options for JB2A Attack Spells
* [**Healing Spells**](https://github.com/otigon/automated-jb2a-animations/wiki/Attack-Animations): Options for JB2A Healing Spell animations
* [**Templates**](https://github.com/otigon/automated-jb2a-animations/wiki/Templates): Options for items that have Templates on use
* [**Target Effects**](https://github.com/otigon/automated-jb2a-animations/wiki/Self-Target-Effects): Options for Target ONLY effects
* [**Self Effects**](https://github.com/otigon/automated-jb2a-animations/wiki/Self-and-Target-Effects): Options for Self ONLY effects
* [**Aura**](https://github.com/otigon/automated-jb2a-animations/wiki/Auras): Options for setting Auras automatically. Requires the **Custom Token Animations** module by Kandashi
* [**Teleportation**](https://github.com/otigon/automated-jb2a-animations/wiki/Teleportation): Special Teleportation effects
* **Custom Sequences**: Custom Sequences that are outside of standard options 

## Options  
All Animation Types have various settings to allow more customization on how they are played. These options vary depending on the [Animation Type](https://github.com/otigon/automated-jb2a-animations/wiki#customize-animation) chosen. 
* **Loops**: Number for how many times the animation will loop. There is a hard cap at 25
* **Loops Delay (ms)**: The time between animation loops in milliseconds
* **Scale**: Change the scale of the animation. Most are automatically scaled by token size, and this provide more fine tuning.
* **Radius**: Set the Radius of the effect based on the canvas size. Generally based around 5ft per square
* **Custom Animation**: Allows the user to choose a custom animation outside of the JB2A menus pre-built into Automated Animations
* **Enable Explosion**: Adds an explosive effect to the end of the Primary Animation. Also has it's own Custom Animation chooser
* **Delay (ms)**: Sets the Delay for the explosion animation to help line it up correctly. Can be either a positive or negative number
* **Delay (ms) After**: For the SOURCE TOKEN Animation on the TokenFX Tab. Delays the start of the Primary Animation. Can be either a positive or negative number
* **Delay (ms) Start**: For the TARGET TOKEN Animation no the TokenFX Tab. Delays the start of the Target Animation. Can be either a positive or negative number