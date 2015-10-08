**Use Case**: Owner declines trades   
**Use Case Name**: declineTrades  
**Primary Actor**: Owner     
**Goal**: Owner can decline trades     
**Trigger**: Owner chooses the "decline trade" option  when viewing this trade request     
**Precondition**:   
This trade request is within owner's current trade list    
**Postcondition**:    
On success this trade request is moved from current trade list to trade history( for both  owner and borrower)  
**Notes**:   
-OS16  

_**Basic Flow**_:   
1. Owner chooses the "decline trade " option.  
2. System deletes this trade request from current trade list and add this trade request into trade history (for both borrower and owner)

_**Exceptions**_:      
2. Owner does not have connection to the server   
  -2.1: System notifies owner that the trade will be declined when server connection is restored  
  -2.2: System updates trade list (for owner and borrower) when owner gets connectivity. 

_**Test**_