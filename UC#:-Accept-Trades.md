**Use Case**: Owner accepts trades   
**Use Case Name**: acceptTrades  
**Primary Actor**: Owner     
**Goal**: Owner can accept trades     
**Trigger**: Owner chooses the "Accept Trade" option when viewing this trade request     
**Precondition**:   
This trade request is within owner's current trade list    
**Postcondition**:     
1. On success this trade request is moved from current trade list to trade history( for both owner and borrower  
2. Both parties will be emailed all trade and item information relevant to the trade, as well owner comments for how to continue on with the trade.

**Notes**:   
-OS16 
-OS19

_**Basic Flow**_:   
1. Owner chooses the "Accept Trade " option.  
2. System deletes this trade request from current trade list and adds this trade request into trade history (for both borrower and owner)
3. 

_**Exceptions**_:      
2. Owner does not have connection to the server   
  -2.1: System notifies owner that the trade will be declined when server connection is restored  
  -2.2: System updates trade list (for owner and borrower) when owner gets connectivity. 

_**Test**_