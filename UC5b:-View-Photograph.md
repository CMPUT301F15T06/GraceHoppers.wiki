**Use Case**: view any attached photograph for an item

**Use Case Name**: viewPhoto  

**Primary Actor**: owner and borrower  

**Goal**: Allow the users to view photos of any items that he/she is allowed to see   

**Trigger**: User chooses views the item description   

**Precondition**: User has logged in and the user has the right to view the item

**Postcondition**: On success, the photos are displayed at the end of the inventory description   

**Notes**:  
-OS22  
-BS14

_**Basic Flow**_:  
1.User chooses to view the item description     
2.Systems request data from server including the photos   
3.System attaches the photos to the end of the description if automatic download photo is enabled  
3a.User chooses to manually download the photo is automatic download is disabled   
4.System directs the owner to the item description page  

_**Exceptions**_:  
2.0 Owner does not have connection to the server  
-2.1 System requests item data from local server instead   
-2.2 System continues to step 3    
3.0 The photo does not exist  
-3.1 System notifies the user that there is no photo for the item at the end of the description  
-3.2 System returns the description without photo   
-3.3 System continues to step 4
 

Test: