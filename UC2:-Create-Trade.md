
**Use Case:**
the borrower wants to offer a trade with a friend

**Use Case Name:**
createTrade

**Primary Actor:** 
the borrower

**Goal:**

enable the borrower to send trade request to owner's trade list and also save it into borrower's own trade list.

**Trigger:**

The borrower views his friend's item inventory and press the "create a trade" button under his friend's item inventory  

**Notes:**   
-BS6  
-BS12  

**Precondition:**    
1. The borrower has at least one friend.   
2. The owner (the person that the borrower wishes to create a trade with) must be a friend of the borrower.     
3. The owner's item inventory must contain at least one item.     

**Postcondition:**    
1. The borrower can find this new trade request in his trade list.    
3. The owner can see the this new trade request in his trade list.      
2. The owner will be notified of this trade request.   
     
**Basic Flow:**

1. The borrower views his friend's item inventory and presses the "create a trade" option under his friend's item inventory  
2. System checks whether the owner is the borrower's friend     
3. The borrower enters information about 
   a:the items he wants to borrow   (necessary)    
   b:the items he use as collateral (optional)    
   c:expense information            (necessary)   
   d:other notes                    (optional)   
   and press save upon completion    
4. System stores data of trade request into file (server??)    
5. System adds new trade request into borrower's and owner's trade list   
8. System notifies owner there is new trade request    

**Exceptions:**  
2.0 The item inventory belongs to the person that is not the borrower's friend.  
   -2.1: System notifies the borrower that he cannot trade with the owner    
3.0 Text missing in one or more of necessary fields    
   -3.1: System notifies the borrower to complete necessary information   
-3.2: if completed, continue to step 4   
4.0 Borrower does not have connection to the server   
-4.1: System notifies borrower that the request will send when server connection is restored    
-4.2: System stores the request on the local system   

**Comments:**


**Test**
 