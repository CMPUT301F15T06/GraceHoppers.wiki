**Use Case**: view profile of people the user knows  

**Use Case Name**: viewProfile  

**Primary Actor**: owner and borrower  

**Goal**: Allow the users to view profile of anyone he/she knows through textual search or from friend list   

**Trigger**: User searches for a username or opens a profile from friend list  

**Precondition**: User has logged in    

**Postcondition**: On success, a profile page is displayed   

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

```

public ViewProfileTest extends ActivityInstrumentationTestCase{  

//this test checks if the ViewProfile class returns the right profile  

//this function checks if you can view the profile of a friend  
public void checkFriendProfile(){  
    Account accountC = new Account();  
    accountC.setUsername("CCC");  
    accountC.setEmail("CCC@gmail.com");  
    accountC.setCity("Edmonton");  
    accountC.signUp();   

    //test searching profile of A and B and opening profile C from friend list  
    Account aUser = new Account();         //create a user for searching account A, B and opening C from friend list  
    aUser.setUsername("UserA");  
    aUser.setEmail("UserA@gmail.com");  
    aUser.setCity("Edmonton");    
    aUser.signUp();  

    //make friends with only account  
    aUser.addFriend(accountC);   

    ViewProfile viewProfileC = new ViewProfile();  
    viewProfileC.getProfileByName(aUser.getFriendList().get(0));  //CCC should be in the friend list as the only friend  
    assertTrue(viewProfileC.profileExist());      
    assertTrue(viewProfileC.getProfileEmail() == accountC.getEmail());    //checks if the profile matches  
}  
 
```   

```   
//test for getting a user that does not exist  
public void testNotExist(){  
     ViewProfile viewNonExistProfile = new ViewProfile();  
     viewNonExistProfile.getProfileByName("NoSuchUser");  
     assertFalse(viewNonExistProfile.profileExist());  
}  
```   

```   
//test for searching by username  
public void testSearchProfile{  

    //create two accounts for search the profiles of  
    Account accountA = new Account();       //make an account and set name, email and city                  
    accountA.setUsername("AAA");  
    accountA.setEmail("AAA@gmail.com");  
    accountA.setCity("Edmonton");  
    accountA.signUp();                      //commit and add this account to database  

    Account accountB = new Account();  
    accountB.setUsername("BBB");  
    accountB.setEmail("BBB@gmail.com");  
    accountB.setCity("Edmonton");  
    accountB.signUp();  

    ViewProfile viewProfileA = new ViewProfile();   
    ViewProfileA.getProfileByName("AAA");   
    assertTrue(viewProfileA.getProfileEmail() == accountA.getEmail()) //check if the profile matches

    ViewProfile viewProfileB = new ViewProfile();   
    ViewProfileB.getProfileByName("BBB");   
    assertTrue(viewProfileB.getProfileEmail() == accountB.getEmail()) //check if the profile matches

}

}
```


```   

//this function tests for connectivity
public void testcheckConnectivity(){
                    
MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
          try{mockNetWorkManager.connect();
          assertTrue(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
       }
       catch(NetWorkNotAvailableException x){
            showMessage("Network unavailable, user will be notified when connection returns"); //will write method for this
            assertFalse(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
          }//end of catch
          
    }

```   
