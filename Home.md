# Welcome to the Automated Animations wiki! S

## Table of Contents  
* [Module Settings](https://github.com/otigon/automated-jb2a-animations/wiki/Module-Settings)
* [Automatic Recognition](https://github.com/otigon/automated-jb2a-animations/wiki/Automatic-Recognition)
* [Customizing Animations](https://github.com/otigon/automated-jb2a-animations/wiki#customize-animation)
* [Adding Sounds](https://github.com/otigon/automated-jb2a-animations/wiki/Adding-Sounds)
* [Adding Macros](https://github.com/otigon/automated-jb2a-animations/wiki/Adding-Macros)
* [General Settings](https://github.com/otigon/automated-jb2a-animations/wiki#general-settings)

## Module Overview  
Automated Animations is separated into two sections:  
1. Automatic Recognition  
2. Custom Item Settings  

### [Automatic Recognition](https://github.com/otigon/automated-jb2a-animations/wiki/Automatic-Recognition)  
The Automatic Recognition menu is located in the Module Settings. If you are a new user, this is where you want to start. I have prepopulated the list with approximately 35 Animations based on DnD 5e.  
  
This menu will set the "default" animation for an item, which can be further customized on each item. For example: You can set "Sword" in as an automatic recognition setting in its Melee menu, then any item with "sword" in the name will utilize that as it's base animation.  
  
Then setting "Greatsword" as a name field will capture all weapons with Greatsword in the name (Greatsword +1, Flaming Greatsword, etc)  
  
You can then change the color, variant, and a few other options on individual items without fully customizing them.  
  
### [Custom Item Settings](https://github.com/otigon/automated-jb2a-animations/wiki/Custom-Item-Menus)  
Each Item can be customized by Animation, Sound and Source/Target Effects. This menu can be accessed on each item by the "A-A" button on its Title Bar  

## General Settings  
**On all Item Sheets, you can find the A-A button in the Title Bar. Clicking this opens the Animation Settings menu.**  

<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/ItemTab.JPG">
</p>  
  
**Clicking on this button spawns the Animation Settings window.**
  
<p align="center">
  <img src="https://github.com/otigon/automated-jb2a-animations/blob/main/pictures/newGeneralSettings.jpg">
</p>  
  
**From this menu, there are several items to take note of.**  
  
**The TOP menu contains the Window Tabs for different settings:**  
* **Animations**: This is the Primary page where you can change all of the Item animation settings  
* **Audio**: The Audio tab allows you to set specific audio for the item when it is used. (Will be updated soon)  
* **Source/Target FX**: The Source/Target FX tab allows for Animations to be played on the SOURCE Token and TARGET Token.  
  
1. If the item is an automatically recognized animation, you will see it noted in the Grey Box stating the _**XXX is configured in the Global Settings**_  
> * Check the **Override Automatic Settings** box to change some of the settings on this individual item as a fast way to customize it from the Automatic Settings.
2. **Disable Animation**: This checkbox allows you to disable all Animations on an Item  
3. **Play Below Token**: Toggle whether the Animation will be rendered ABOVE or BELOW the token.  This will not show for Automatically Recognized items  unless you "customize" the animation
4. **Animate from Ammunition:** SOME items will have this option. If the item uses Ammunition and you have it configured as a resource consumption, it will use the Animation from that ammunition instead. Example: Fire Arrows from a Longbow can play fire arrows animation versus a standard arrow.
5. [**Customize Animation**](https://github.com/otigon/automated-jb2a-animations/wiki#customize-animation):  Enable a custom animation for this item.  
