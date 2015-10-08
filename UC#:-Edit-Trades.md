**Use Case**: Borrower/Owner edits trades    
**Use Case Name**: editTrades   
**Primary Actor**: Borrower/Owner     
**Goal**: Borrower/Owner can edit trades    
**Trigger**: Borrower/Owner chooses the "edit trade" option when viewing this trade request     
**Precondition**:   
This trade request is within borrower's/owner's current trade list    
**Postcondition**:    
On success this trade request is updated in current trade list(for both parties)  
**Notes**:   
-OS18  
-BS7     

_**Basic Flow**_:   
1. Borrower/Owner chooses the "edit trade " option.  
2. 




2. System deletes this trade request from current trade list and add this trade request into trade history (for both borrower and owner)

_**Exceptions**_:      
2. Owner does not have connection to the server   
  -2.1: System notifies owner that the trade will be declined when server connection is restored  
  -2.2: System updates trade list (for owner and borrower) when owner gets connectivity. 

_**Test**_