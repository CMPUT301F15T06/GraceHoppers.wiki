**Use Case**: Borrower deletes trade   
**Use Case Name**: deleteTrade   
Primary Actor: Borrower   
Goal: Borrower can delete a trade after it has been sent to the owner of the item      
Trigger: Borrower chooses the "delete trade" option when viewing current trade    
Precondition:
 This trade request is within borrower's current trade list
Postcondition:
 On success this trade request is moved from the current trade list to trade history( for both the owner and the borrower)   
Notes:
 -BS8   

Basic Flow:   
 1. Owner chooses the "delete trade " option.   
 2. System deletes this trade request from current trade list and add this trade request into trade history (for both borrower and owner)   

Exceptions:
 2. Owner does not have connection to the server
 -2.1: System notifies owner that the trade will be declined when server connection is restored
 -2.2: System updates trade list (for owner and borrower) when owner gets connectivity. 

Test
