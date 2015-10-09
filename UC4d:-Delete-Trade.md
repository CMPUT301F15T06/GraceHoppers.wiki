**Use Case**: Borrower deletes trade   
**Use Case Name**: DeleteTrade   
Primary Actor: Borrower   
Goal: Borrower can delete a trade after it has been sent to the owner of the item      
Trigger: Borrower chooses the "delete trade" option when viewing current trade    
Precondition:
 This trade request is within borrower's current trade list
Postcondition:
 On success this trade request is moved from the current trade list to trade history( for both the owner and the borrower)   
Notes:
 -BS8   

Basic Flow:   
 1. Owner chooses the "delete trade " option.   
 2. System deletes this trade request from current trade list and add this trade request into trade history (for both borrower and owner)   

Exceptions:
 2. Owner does not have connection to the server
 -2.1: System notifies owner that the trade will be declined when server connection is restored
 -2.2: System updates trade list (for owner and borrower) when owner gets connectivity. 

Test
1. Test if trade can be successfully deleted

2. Test connectivity

```

public DeleteTrade extends ActivityInstrumentationTestCase{

//this constructor tests if the trade is successfully created and deleted
  public void testDeleteTrade(){
    DataModel datamodel = new DataModel();
    Account firstAccount = new Account("Name", "Email@hotmail.com", "City");
    Account secAccount = new Account("Wow", "Wow@hotmail.com", "Wowyork City");

    firstAccount.addItem("Cool Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(firstAccount.items());

    secAccount.addItem("Special Book", secAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(secAccount.items());

    firstAccount.addFriend(secAccount);

    //create the trade and check if other user is notified

    firstAccount.createTrade(secAccount, "Special Book", "Cool Book", "5.00", 0); //this is very mocked up; will need to be more specific once we set up the createTrade function
    datamodel.saveTrade(firstAccount);

    assertTrue(secAccount.getTrades()==1);

    firstAccount.deleteTrade(secAccount, "Special Book", "Cool Book"); 

    assertFalse(secAccount.getTrades()==1);

  }

//this function tests for connectivity
public void testcheckConnectivity(){
                    
MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
          try{mockNetWorkManager.connect();
          assertTrue(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
       }
       catch(NetWorkNotAvailableException x){
            showMessage("Network unavailable, user will be notified of offer when connection returns"); //will write method for this
            assertFalse(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
          }//end of catch
          
    }

}
```