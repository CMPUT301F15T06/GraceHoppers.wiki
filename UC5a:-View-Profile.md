**Use Case**: view profile of people the user knows  

**Use Case Name**: viewProfile  

**Primary Actor**: owner and borrower  

**Goal**: Allow the owner to view profile of anyone he/she knows through textual search or from friend list   

**Trigger**: Owner searches for a username or opens a profile from friend list  

**Precondition**: Owner has logged in    

**Postcondition**: on success, a profile page is displayed   

**Notes**:  
-OS13  
-BS2  

_**Basic Flow**_:  
1.User opens the search profile option  
1a.User opens the friend list  
2.User searches username  
2a.User chooses a profile from the list    
3.System requests data from server   
4.System shows the user the requested profile page    

_**Exceptions**_:  
2.0 The username does not exist  
-2.1 System alerts user that the username does not exist   
-2.2 System returns to the search page   
3.0 User does not have connection to the server  
-3.1 System notifies user of connection status      
-3.2 System returns to the search page  
-3.a.1 if from friend list and has viewed searched page before, System requests profile data from local server instead    
-3.a.2 System continues to step 4  
 

Test: