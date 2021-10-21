Automated Animations access to a few key pieces of information for the module to work.  
  
1. Item: The Item instance that is being used  
2. Source Token: The Token that is using the Item  
3. Target(s): The current targets when the Item is used/rolled  
  
For MOST systems, this data is obtained using the **createChatMessage** hook. Other systems, such as Warhammer, provide system specific hooks that can be  used to grab the information.  
  
Furthermore, many systems roll separately for Attack and Damage. The Chat Message needs to be evaluated in these cases to determine if the player is rolling an Attack or Damage, OR in some cases the item has neither an Attack OR Damage roll, so that would need to be evaluated as well.  

WORK IN PROGRESS