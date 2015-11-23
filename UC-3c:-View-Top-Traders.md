
**Use Case:**
See Top Traders

**Use Case Name:**
ViewTopTraders

**Primary Actor:** 
All users registered on the server

**Goal:** 
Allow users to see who the top traders are  

**Trigger:** 
User clicks a button to view who the top traders are, which is retrieved from the server.   

**Precondition:**
The user has an account registered and a connection to the server exists.     

**Postcondition:** 
On success the user should be able to see the top traders.  

**Notes:** 
-US3

**Basic Flow:**

1. The user clicks on the button to view the top traders  
2. The system opens the activity and pulls information from the server  
3. The user can see who the top traders are   

**Exceptions:**   
2.0 User does not have connection to the server    
-2.1: System notifies user of lost connection    
-2.2: Return the user to the home activity    
3.0: There are no top traders (nobody has ever made a trade before)  
-3.1: Show an empty list    

**Test:**

