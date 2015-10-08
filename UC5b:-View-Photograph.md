**Use Case**: view any attached photograph for an item

**Use Case Name**: viewPhoto  

**Primary Actor**: owner and borrower  

**Goal**: Allow the users to view photos of any items that he/she is allowed to see   

**Trigger**: User chooses views the item description   

**Precondition**: User has logged in and the user has the right to view the item

**Postcondition**: On success, the photos are displayed at the end of the inventory description   

**Notes**:  
-OS22  

_**Basic Flow**_:  
1.User chooses to view the item description     
2.Systems request data from server including the photos   
3.System directs the owner to the item description page   
4.System attaches the photos to the end of the description   

_**Exceptions**_:  
2.0 The photo does not exist  
-2.1 System notifies the user that there is no photo for the item at the end of the description  
-2.2 System returns the description without photo   
 

Test: