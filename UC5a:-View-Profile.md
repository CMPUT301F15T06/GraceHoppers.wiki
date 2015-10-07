**Use Case**: view profile of people the user knows including friends

**Use Case Name**: viewProfile  

**Primary Actor**: the owner  

**Goal**: Allow the owner to view profile of anyone he/she knows including friends profile through textual search or from friend list   

**Trigger**: Owner searches for a username or opens a profile from friend list  

**Precondition**: Owner has logged in    

**Postcondition**: on success, a profile page is displayed   

**Notes**:  
-OS13  
-OS3

_**Basic Flow**_:  
1.Owner opens the search profile option  
1a.Owner opens the friend list  
2.Owner searches username  
2a.Owner chooses a profile from the list    
3.System requests data from server   
4.System shows the owner the profile page   

_**Exceptions**_:  
3.0 Owner does not have connection to the server  
-3.1 System gives no connection warning  
-3.2 By dismissing the warning, the System returns to the search page  
-3.a.1 if from friend list, System requests profile data from local server instead  
-3.a.2 System continues to step 4  
4.0 The username does not exist  
-4.1 System gives owner alert that the username does not exist   
-4.2 By dismissing the warning, the System returns to the search page    

Test: