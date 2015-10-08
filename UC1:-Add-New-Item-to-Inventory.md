**Use Case:** Owner add an item to inventory    
**Use Case Name:** addItem   
**Primary Actor:** Owner  
**Goal:** Owner can add an item to their inventory    
**Trigger:** Owner chooses the Add Item option     
**Precondition:** Owner is logged in   
**Postcondition:** On success the item is added to inventory    
**Notes**:     
-OS1   
-OS4   
-OS7   
-OS8  
-OS24  
 
_**Basic Flow:**_     
       1. Owner choose Add Item option    
       2. System prompts the owner for name, author, quantity, quality, category, share preferences, and comments of the item     
       3. Owner Add the item    
       4. System stores the item on the server  
       5. System directs owner to inventory page     
_**Exceptions:**_    
3.0: Text missing or invalid in one or more text field of name,author, quantity and comments   
    -3.1: System notifies the owner to fill out missing text fields or change input       
    -3.2: If correct, owner continues to step 4   
4.0: Owner does not have connection to the server   
    -4.1: System notifies owner that the item will be added when server connection is restored     
    -4.2: System stores the item on the local system   
    -4.3: System continues to step 5    


_**Test:**_  

1. Get the user input (book information)  
1.1 Check that all the fields have proper values  
2. Save the new item information in local memory  
3. Check connection to server  
4. Push changes to the Inventory (new Item) to the server


```
public addItem extends ActivityinstrumentationTestCase{
    //This class test the method addItem
```


    