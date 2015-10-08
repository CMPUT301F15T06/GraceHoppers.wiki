**Use Case**: user removes a friend from friendlist   
**Use Case Name**: removeFriend   
**Primary Actor**: all users having friends  
**Goal**: Users can remove a friend from their friendlist   
**Trigger**: User chooses the "Remove friend" option   
**Precondition**: User have at least one friend  
**Postcondition**: On success the friend is removed from the user's friendlist   
**Notes**:   
-OS11   
  
_**Basic Flow**_:   
1. User find this friend in his friendlist and chooses "Remove friend" option beside friend's name   
2. System asks user to confirm removal of friend   
3. User confirms to remove this friend     
5. System removes this friend from user's friendlist on server   
6. System directs owner to friendlist page       
_**Exception**_:   
2.0 User does not confirm the deletion of this friend
  -2.1 Request cancelled    
5.0 User does not have connection to the server   
  -5.1:System notifies user that the friend will be removed when server connection is restored   
  -5.2:System removes the friend from user's friendliest on the local system   
  -5.3:System continues to step 6   

_**Test**_