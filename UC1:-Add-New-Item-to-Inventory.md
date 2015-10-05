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
-OS8??  
 
_**Basic Flow:**_     
       1. Owner click on Add Item button    
       2. System prompts the owner for name, quantity, quality, category, share preferences, and comments of the item     
       3. Owner Add the item    
       4. System stores the item on the server  
       5. System directs owner to inventory page with added item    
_**Exceptions:**_    
3.0: Text missing in one or more text field of name, quantity, quality, category, share preferences, and comments   
    -3.1: A toast(`or pop-up screen`?) is popped and asks owner to fill out missing text fields   
    -3.2: If filled, owner continues to step 4   
4.0: Owner does not have connection to the server   
    -4.1: System notifies owner that the item will be added when server connection is restored     
    -4.2: System stores the item on the local system   
    -4.3: System continues to step 5    

_**Test:**_
