**Use Case**: Owner deletes attached photograph receipt and re-takes another image.   
**Use Case Name**: retakeReceipt   
**Primary Actor**: Owner   
**Goal**:  Owner can delete any attached photograph receipt on an item, so that unclear images can be re-taken.   
**Trigger**: Owner chooses "re-take photograph" option below photograph receipt of this item    
**Precondition**:   
Owner has uploaded at least one photograph receipt for this item in trade history   
**Postcondition**:   
On success the choosed photograph receipt is deleted and replaced by another photograph    
**Notes**:   
-OS23   
  
_**Basic Flow**_:   
1. Owner finds this photograph receipt under his trade item in trade history
 and chooses "Remove friend" option beside friend's name   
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