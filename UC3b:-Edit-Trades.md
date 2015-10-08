**Use Case**: Borrower/Owner edits trades    
**Use Case Name**: EditTrades   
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
  -3.1: System notifies that "trade request cannot be empty"   
  -3.2: System continues to check whether the trade request is empty        
  -3.3: If not empty, continue to 4     
4. Owner does not have connection to the server   
  -4.1: System notifies borrower/owner that the trade request will be updated when connection is restored  
  -4.2: System updates trade list (for both parities) when borrower/owner gets connectivity. 

_**Test**_

1. Test if trade is successfully updated with changes

2. Test connectivity

3. Catches when user empties the trade and leaves it blank - tell them it cannot be empty

```

public EditTrades extends ActivityInstrumentationTestCase{

//this constructor tests if the trade is successfully editted
  public void testEditTrades(){
    DataModel datamodel = new DataModel();
    Account firstAccount = new Account("Name", "Email@hotmail.com", "City");
    Account secAccount = new Account("Wow", "Wow@hotmail.com", "Wowyork City");

    firstAccount.addItem("Cool Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
    firstAccount.addItem("Second Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(firstAccount.items());

    secAccount.addItem("Special Book", secAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(secAccount.items());

    firstAccount.addFriend(secAccount);

    //create the trade

    firstAccount.createTrade(secAccount, "Special Book", "Cool Book", "5.00", 0); //this is very mocked up; will need to be more specific once we set up the createTrade function
    datamodel.saveTrade(firstAccount);
    
    //make a change - assume in editTrade there is a loadTrade call of some sort

    firstAccount.editTrade(secAccount, "Special Book", "Second Book", "8.00", "Can I make a change?");
    datamodel.updateTrade(firstAccount);
    datamodel.saveTrade(firstAccount);
    
    //copy the trade so we have something to compare to
    firstAccount.createTrade(secAccount, "Special Book", "Cool Book", "5.00", 0);
    datamodel.saveTrade(firstAccount);

    assertFalse(firstAccount.curTrades(0) ==firstAccount.curTrades(1)); //need a better way to check
   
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

//tests the catch that the user empties the trade
public void testLeaveTradeEmpty(){
    DataModel datamodel = new DataModel();
    Account firstAccount = new Account("Name", "Email@hotmail.com", "City");
    Account secAccount = new Account("Wow", "Wow@hotmail.com", "Wowyork City");

    firstAccount.addItem("Cool Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
    firstAccount.addItem("Second Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(firstAccount.items());

    secAccount.addItem("Special Book", secAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(secAccount.items());

    firstAccount.addFriend(secAccount);

    //create the trade

    firstAccount.createTrade(secAccount, "Special Book", "Cool Book", "5.00", 0); //this is very mocked up; will need to be more specific once we set up the createTrade function
    datamodel.saveTrade(firstAccount);
    
    //make a change - assume in editTrade there is a loadTrade call of some sort

    firstAccount.editTrade(secAccount, "Special Book", "", "", 0);
    

    try{datamodel.updateTrade(firstAccount);
        datamodel.saveTrade(firstAccount);
        assertTrue(firstAccount.hasUpdatedTrade()==true);
       }catch(BlankSpacesException e){
          showMessage("Cannot leave fields blank");
          assertFalse(firstAccount.hasUpdatedTrade()==false);
       }//end of catch

}


}
```