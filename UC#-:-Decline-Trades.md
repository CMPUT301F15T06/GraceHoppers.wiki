**Use Case**: Owner declines trades   
**Use Case Name**: declineTrades  
**Primary Actor**: Owner     
**Goal**: Owner can decline trades     
**Trigger**: Owner chooses the "decline trade" option  when viewing this trade request     
**Precondition**: This trade request is within owner's current trade list    
**Postcondition**: On success this trade request is moved from current trade list to trade history( for both  owner and borrower  
**Notes**:   
-OS16  

_**Basic Flow**_:   
1.  

_**Exceptions**_:      
2.0 Owner does not have connection to the server   
-2.1: System notifies owner of the loss connection   
-2.2: System stores friend on the local system   
-2.3: System continues to step 6  
3.0 username does not exist   
-3.1: System notifies the owner that searched username does not exist      
-3.2: Go back to step 1  
5.0 Owner does not have connection to the server   
-5.1: System notifies owner that the friend will be added when server connection is restored   
-5.2: System stores friend on the local system   
-5.3: System continues to step 6   

_**Test**_