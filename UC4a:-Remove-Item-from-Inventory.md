**Use Case**: owner removes an item from item inventory     
**Use Case Name**: removeItem      
**Primary Actor**: Owner  
**Goal**: Owner can remove an item from his inventory   
**Trigger**: Owner chooses the "Remove Item" option      
**Precondition**: Owner is logged in and has at least one item in his inventory     
**Postcondition**: On success the item is removed from owner's item inventory         
**Notes**:   
-OS1   
-OS6   
  
_**Basic Flow**_:   
1. Owner finds this item in his item inventory and selects "Info"      
2. System loads data from local server and lists info of this item     
3. Owner selects "Remove Item" under info of this item    
5. System removes this item from owner's item inventory on server       
6. System directs owner to item inventory page           
_**Exception**_:       
5.0 Owner does not have connection to the server   
  -5.1:System notifies owner that the item will be removed when server connection is restored   
  -5.2:System removes the item from user's item inventory on the local system   
  -5.3:System continues to step 6   

_**Test**_