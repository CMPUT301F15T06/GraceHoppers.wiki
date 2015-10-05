**Use Case**: Owner add friend   
**Use Case Name**: addFriend   
**Primary Actor**: Owner   
**Goal**: Owner can add a friend   
**Trigger**: Owner chooses the Add Friend option   
**Precondition**: Owner is logged in   
**Postcondition**: On success the user is added to the owner's friendlist   
**Notes**:   
-OS10  

_**Basic Flow**_:   
1. Owner search for friend's username in Add Friend   
2. System requests username from server   
3. System displays searched user   
4. Owner press Add next to username    
5. System stores added user in friendlist on server   
6. System directs owner to friend list with added friend   

_**Exceptions**_:    
2.0 username does not exist   
-2.1: System notifies the owner that searched username does not exist      
-2.2: go back to step 1   
5.0 Owner does not have connection to the server   
-System notifies owner that the friend will be added when server connection is restored   
-System stores friend on the local system   
-System continues to step 6   

_**Test**_