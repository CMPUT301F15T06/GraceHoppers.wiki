**Use Case:** There is a default geolocation assigned to owner items    
**Use Case Name:** defaultGeolocation     
**Primary Actory:** Owner
**Goal:** Owner can keep track of items    
**Trigger:**     
**Precondition:** Owner has books in inventory     
**Postcondition:** On success the owner can see the location of the item in (long/lat)    
**Notes:** -OS30    
-next iteration     
**Basic Flow:**   
1. Owner choose an item from inventory and choose set location option    
2. System prompt owner for location on map   
3. Owner choose location    
4. System extract Lat/Long from map, save location of item and notify owner      
5. Owner receive notification and return to inventory     
**Exceptions:**     
1.0: Owner doesn't have an item     
-1.1: System notify owner to add book     

