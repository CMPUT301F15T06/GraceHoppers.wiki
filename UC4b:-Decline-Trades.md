**Use Case**: Owner declines trade    
**Use Case Name**: DeclineTrade   
**Primary Actor**: Owner     
**Goal**: Owner can decline trades     
**Trigger**: Owner chooses the "decline trade" option  when viewing this trade request     
**Precondition**:   
This trade request is within owner's current trade list    
**Postcondition**:    
On success this trade request is moved from the current trade list to trade history( for both the owner and the borrower)  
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

1. Test that the trade was successfully declined by the opposite user

2. Test Connectivity

```

public DeclineTrade extends ActivityInstrumentationTestCase{

//this constructor tests if the trade is successfully declined by the other user
  public void testDeclineTrade(){
    DataModel datamodel = new DataModel();
    Account firstAccount = new Account("Name", "Email@hotmail.com", "City");
    Account secAccount = new Account("Wow", "Wow@hotmail.com", "Wowyork City");

    firstAccount.addItem("Cool Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(firstAccount.items());

    secAccount.addItem("Special Book", secAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(secAccount.items());

    firstAccount.addFriend(secAccount);

    //create the trade

    firstAccount.createTrade(secAccount, "Special Book", "Cool Book", "5.00", 0); //this is very mocked up; will need to be more specific once we set up the createTrade function
    datamodel.saveTrade(firstAccount);

    secAccount.declineTrade(firstAccount.currentTrade, "Cool Book"); //again very mocked up
    
    assertTrue(firstAccount.getCurDeclinedTrades()==1); //need better notification of this in future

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