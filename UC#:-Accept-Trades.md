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
1. Owner chooses the "Accept Trade " option   
2. System prompts owner to comment for how to continue with the trade   
3. Owner completes comments and presses "ok" option  
4. System sends email with trade and item information related with owner comments to both parties   
5. System deletes this trade request from current trade list and adds this trade request into trade history for both parties

_**Exceptions**_:    
4.0 If the owner does not write any comments, system automatically fills comments with "Owner does not leave any comments, please contact owner to know more information"    
5.0. Owner does not have connection to the server   
  -5.1: System notifies owner that the trade will be accepted when server connection is restored  
  -5.2: System updates trade list (for both parties) when owner gets connectivity. 

_**Test**_