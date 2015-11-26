**Use Case:** Owner determine geolocation using GPS   
**Use Case Name:** GPSlocation    
**Primary Actor:** Owner   
**Goal:** Owner can determine geolocation by GPS    
**Notes:** -OS31     
-next iteration     
**Basic Flow:**    
1. Owner choose an item from inventory and choose set location option     
2. Owner choose GPS option    
3. System get and save location to item; notify owner     
4. Owner receive message and return to inventory     
**Exceptions:**    
1.0: Owner doesn't have books in inventory    
-1.1: System notify owner    
-1.2: Owner add book     
3.0: No signal    
-3.1: System notify owner there is no signal   
-3.2: Owner try again later     