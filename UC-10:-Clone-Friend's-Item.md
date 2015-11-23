
**Use Case:**
Clone Friend's Item

**Use Case Name:**
Clone  

**Primary Actor:** 
The user  

**Goal:** 
Create a new item in your own inventory that is the same as your friend's  

**Trigger:** 
User selects a button while viewing a friend's item   

**Precondition:**
The user is friends with this user and is viewing their public item     

**Postcondition:** 
On success a new item will appear in the user's inventory that is the same as the friend's item.  

**Notes:** 
-OS26

**Basic Flow:**

1. The user clicks the button on a friend's item  
2. The system prompts the user if they would like to clone the item  
3. The user selects yes or no  
4. If yes, the system creates a new item in the user's inventory that is the same as the friend's item.     

**Exceptions:**   
4.0 User does not have connection to the server    
-4.1: System notifies the user that there is no connection and the action is cached  
-4.2: Go back to viewing the item     

**Test:**
