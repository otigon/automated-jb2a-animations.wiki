# Active Effect Macros  
An exception to the **args** passed to the Macro is with Active Effects:  
* ``args[0]`` in Macros for Active Effects will be either ``on`` of ``off``, depending on the status of the Active Effect.  
* Example Macro: This example Macro will fade the Token Opacity to ``0`` when the Active Effect is created, and return it to ``Opacity 1`` when the Active Effect is removed.  
```js
if (args[0] === "on") {
 let data = args[1];
  new Sequence()
   .animation()
    .on(data.sourceToken)
    .fadeOut(500)
   .play()
}

if (args[0] === "off") {
 let data = args[1];
  new Sequence()
   .animation()
    .on(data.sourceToken)
    .fadeIn(500)
   .play()
}
```  
  
# DnD 5e system  
  
  Active Effect animations in 5e can be defined in 2 ways.  
1. Through the Active Effect tab in the Automatic Recognition menu   
2.  Customized on the Active Effect through the **A-A** button in the header  
  
### Animations Types  
Animations defined for Active Effects are intended to be placed on that Token only, and do not consider any targets. As such, they are limited to animations defined from the **On-Token**, **Auras**, and a subset of the **Preset** menus (Shield, Bless, and future presets that effect only the Source Token)  
  
### Animation Removal  
If the animations are set to **persistent**, the effects will be automatically removed when the Active Effect is removed. Additionally, when using Midi-QOL that module already removes Persistent Sequencer effects on the Canvas tied to the Item that generated the Concentration Active Effect (requires Midi-QOL to handle your Concentration). I have expanded the Concentration removal to also delete Persistent effects for Template animations when they are spawned as Tiles (Overhead and Ground).  
  
Except for unique Active Effects, it is highly recommended to set these up through the Automatic Recognition menu as it is a multi-step process to set-up most Active Effects in 5e.  

## Toggling Effects on Tokens - Temporary, Passive and Inactive  
### Temporary  
  **Temporary** AE's are determine either by the application of an AE from another source (usually via Midi-QOL), or by toggling an **Inactive** AE on. When created on the Token, any animations defined on that AE or in the Autorec Menu will be applied to that Token. When it is removed or toggled off, the animation will delete itself.  
  
**NOTE** After setting up the Animation, an AE currently set to Temporary (active) needs to be toggled off (or removed) and reapplied for Automated Animations to begin monitoring the effects to play animations. It will not read currently active effects to play animations on the first update to 3.0  
  
### Passive  
**Passive** AE's are generally defined on 5e Features or Weapons to add some type of modifier to the Token. In the same way as **Temporary** effects, this will have to be reapplied if you wish to start using it with the A-A system. It is recommended NOT to use Animations for passive effects as this will essentially have an effect on the Token at all times if set to Persistent.  
  
### Inactive  
**Inactive** AE's are those that are waiting to be toggled on via some source (item use, feature use, etc). In this state, no Animations will be applied to the Token. By either manually toggling the AE to **Temporary** or **Passive** status, the animations will be applied to the Token. When reverted back to the **Inactive** state, the animation will be removed.  
  
## Known Module compatibility  
**NOTE** Due to the large number of modules that deal with Active Effects, I cannot guarantee this system will work with them all. However, it should be robust enough to work, but please log any issues with module incompatibility that you find.  
  
### DFred's Convenient Effects  
The A-A Active Effect integration has been tested successfully with DFred's CE. Animations will activate when applying AE's either through the CE menu and when used with Midi-QOL for application.  
  
### Midi-QOL  
Works with all Midi-QOL aspects  
  
### Active Auras  
When using the Active Auras module by Kandashi, Active Effects with an animation defined either on the AE or in the Autorec Menu will be applied/removed to tokens when they enter/leave the Aura of that item.  
  
# PF2e System  
Existing "Conditions" (i.e. those on the Token HUD) can be defined from the Automatic Recognition Menu (Active Effects Tab). The same goes for All Ruleset effect types that are applied to Token via drag-n-drop. These effects can also have animations defined on the Items, which will take precendence over the Autorec menu. Effects set to persistent will auto-delete when the Effect is ended, or toggled off.  
  
# PF1 System  
Existing System buffs can be defined from the Automatic Recognition Menu (Active Effects Tab) to play the effect when the Buff is toggled on. If set to persistent, the animation will end when the Buff is toggled off. Buffs can have customized animations when created and added to the Buff tab of the token/actor sheet.  
The "Buffs" created this way are essentially Items that create Active Effects when toggled on/off.  
  