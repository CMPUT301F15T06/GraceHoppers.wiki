**Use Case**: Owner remove an item from inventory   
**Use Case Name**: removeItem   
**Primary Actor**: Owner   
**Goal**: Owner can remove an item from their inventory   
**Trigger**: Owner chooses the Remove option   
**Precondition**: Owner is logged in and item already exists   
**Postcondition**: On success the item is removed from the owner's inventory   
**Notes**:   
-OS1   
-OS6   
_**Basic Flow**_:   
1. Find item in inventory and select Info   
2. System requests item data from the server   
3. System directs the owner to the item's info page   
4. Owner select remove to remove this item   
5. System remove this item from server   
6. System directs owner to inventory page with the item deleted   
_**Exception**_:   
1.0 Item does not exist   
-1.1: A toast(or pop-up screen?) is popped and asks owner to add a new item    
-1.2: If added, owner continues to step 2    
2.0 Owner does not have connection to the server    
-2.1 System requests item data from local server instead   
5.0 Owner does not have connection to the server   
-5.1:System notifies owner that the item will be removed when server connection is restored   
-5.2:System _**removes??**_ the item on the local system   
-5.3:System continues to step 6   

_**Test**_