Automated Animations access to a few key pieces of information for the module to work.  
  
1. Item: The Item instance that is being used  
2. Source Token: The Token that is using the Item  
3. Target(s): The current targets when the Item is used/rolled  
  
For MOST systems, this data is obtained using the **createChatMessage** hook.