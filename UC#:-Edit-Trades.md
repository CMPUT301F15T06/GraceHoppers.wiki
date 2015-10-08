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
2. System allows borrower/owner to edit trade request  
3. Borrower/Owner edits trade request and presses "Ok" option  
4. System updates the trade request in current trade list of both borrower and owner  

_**Exceptions**_:      
3.0 If borrower/owner removes all data and leaves empty trade request   
  -3.1: System creates a toast to show "trade request can not be empty"   
  -3.2: System continues to check whether the trade request is empty        
  -3.3: If not empty, continue to 5   
4. Owner does not have connection to the server   
  -4.1: System notifies borrower/owner that the trade request will be updated when connection is restored  
  -4.2: System updates trade list (for both parities) when borrower/owner gets connectivity. 

_**Test**_