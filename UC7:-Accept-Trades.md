**Use Case**: Owner accepts trade   
**Use Case Name**: AcceptTrade   
**Primary Actor**: Owner     
**Goal**: Owner can accept trades     
**Trigger**: Owner chooses the "Accept Trade" option when viewing this trade request     
**Precondition**:   
This trade request is within owner's trade request list    
**Postcondition**:     
1. On success this trade request is moved from trade request list to trade history( for both owner and borrower  
2. Both parties will be emailed all trade and item information relevant to the trade, as well owner comments for how to continue on with the trade.

**Notes**:   
-OS16 
-OS19
-OS27  
-OS28  

_**Basic Flow**_:   
1. Owner chooses the "Accept Trade " option   
2. System prompts owner to comment for how to continue with the trade   
3. Owner completes comments and choose "ok" option  
4. System sends email with trade info, item info and owner comments to both parties   
5. System deletes this trade request from current trade list and adds this trade request into trade history for both parties  
 

_**Exceptions**_:    
4.0 If the owner does not write any comments, system automatically fill comments with "Owner does not leave any comments, please contact owner for more information"    
5.0. Owner does not have connection to the server   
  -5.1: System notifies owner that the trade will be accepted when server connection is restored  
  -5.2: System updates trade list (for both parties) when owner gets connectivity. 

_**Test**_

1. Test if trade can be successfully accepted and seen by the other user involved

2. Test connectivity


```

public AcceptTrade extends ActivityInstrumentationTestCase{

//this constructor tests if the trade is successfully accepted and seen by the other user
  public void testAcceptTrade(){
    DataModel datamodel = new DataModel();
    Account firstAccount = new Account("Name", "Email@hotmail.com", "City");
    Account secAccount = new Account("Wow", "Wow@hotmail.com", "Wowyork City");

    firstAccount.addItem("Cool Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(firstAccount.items());

    secAccount.addItem("Special Book", secAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(secAccount.items());

    firstAccount.addFriend(secAccount);

    //accept the trade and check if other user is notified

    firstAccount.createTrade(secAccount, "Special Book", "Cool Book", "5.00", 0); //this is very mocked up; will need to be more specific once we set up the createTrade function
    datamodel.saveTrade(firstAccount);

    secAccount.acceptTrade(firstAccount.currentTrade, "Cool Book"); //again very mocked up
    
    assertTrue(firstAccount.getCurAcceptedTrades()==1); //need better notification of this in future

  }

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



}
```