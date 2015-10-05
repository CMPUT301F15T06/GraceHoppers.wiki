**Use Case**: Owner edit an item in inventory   
**Use Case Name**: editItem   
**Primary Actor**: Owner   
**Goal**: Owner can edit an item in their inventory   
**Trigger**: Owner chooses the Edit option   
**Precondition**: Owner is logged in and item already exists   
**Postcondition**: On success the item is edited and reloaded to inventory   
**Notes**:   
-OS1   
-OS5   
_**Basic Flow**_:    
1. Find item in inventory and select Info  
2. System requests item data from the server    
3. System directs the owner to the item's info page  
4. Owner select edit to edit this item  
5. Owner changes one or more text field and save        
6. System stores item with new data on server    
7. System directs owner to the item's info page  

_**Exceptions**_:   
1.0 Item does not exist   
-1.1: A toast(or pop-up screen?) is popped and asks owner to add a new item   
-1.2: If added, owner continues to step 2   
2.0 Owner does not have connection to the server   
-2.1 System requests item data from local server instead    
-2.2 System continues to step 3   
5.0 Text missing in one or more text field of name, quantity, quality, category, share preferences, and comments    
-3.1: A toast(or pop-up screen?) is popped and asks owner to fill out missing text fields  
-3.2: If filled, owner continues to step 6  
6.0 Owner does not have connection to the server   
-6.1: System notifies owner that the item will be added when server connection is restored   
-6.2: System stores the item on the local system   
-6.3: System continues to step 7   

_**Test**_