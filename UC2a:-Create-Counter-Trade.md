**Use Case:**
Borrower/Owner wants to compose a counter trade initialized with the items of the former trade (only for declined trades).

**Use Case Name:**
CreateCounterTrade

**Primary Actor:** 
Borrower/Owner

**Goal:**

Enable borrower/owner to compose counter trade initialized with the items of the former trade. The counter trade initializer may choose a different item or change expense information on their side of the trade.

**Trigger:**

The borrower/owner declines this trade and chooses to create counter trade

**Notes:**   
-OS17

**Precondition:**    
The former trade that new counter-trade is based on should be declined (in trade history)     
     
**Postcondition:**    
1. The new counter trade is initialized with items of the former trade in editable form    
2. Former trade request is deleted from trade history or trade list     
3. Both parties can find new counter trade request in their trade lists          
 
**Basic Flow:**

1. The borrower/owner declines this trade and choose to create a counter trade    
2. System initializes the counter trade request with items in former trade    
3. System prompts borrower/owner to fill other information including    
   a:items used as collateral       (optional)       
   b:expense information            (necessary)     
   c:other notes                    (optional)     
4. Borrower/Owner fills information saves upon completion      
5. System deletes former trade and stores data of counter trade request onto server    
6. System adds new counter trade request into borrower's and owner's trade list   
7. System notifies borrower/owner there is new counter trade

**Exceptions:**  
1.0 Trade is still current    
-1.1: System notifies owner that he must decline trade before creating a counter trade   
-1.2: If trade is declined, continue to step 2
4.0 Text missing in one or more of necessary fields    
   -4.1: System notifies borrower/owner to complete necessary information   
   -4.2: if completed, continue to step 5    
 
4.0 Borrower/Owner does not have connection to the server   
   -4.1: System notifies borrower/owner that the counter request will be sent when server connection is   restored    
   -4.2: System stores the counter trade request on the local system 

**Test:**

1.0 That the counter trade is created and seen by the other user

2.0 Test Connectivity

3.0 Catch blank fields

4.0 Catch user who does not make a change/doesn't decline (ie, a counter trade is made but item is removed and added back to trade and remains the same)

```

public CreateCounterTrade extends ActivityInstrumentationTestCase{

//this constructor tests if the counter trade is successfully created and seen by the other user
  public void testCreateCounterTrade(){
    DataModel datamodel = new DataModel();
    Account firstAccount = new Account("Name", "Email@hotmail.com", "City");
    Account secAccount = new Account("Wow", "Wow@hotmail.com", "Wowyork City");

    firstAccount.addItem("Cool Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(firstAccount.items());

    secAccount.addItem("Special Book", secAccount.getUsername(), 1, 5, 0, public, 0);
    secAccount.addItem("Meh Book", secAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(secAccount.items());

    firstAccount.addFriend(secAccount);

    //create the trade

    firstAccount.createTrade(secAccount, "Special Book", "Cool Book", "5.00", 0); //this is very mocked up; will need to be more specific once we set up the createTrade function
    datamodel.saveTrade(firstAccount);

    //other user declines and offers a counter trade
   
    secAccount.declineTrade(firstAccount.currentTrade, "Cool Book");

    if(secAccount.isDeclined(firstAccount.currentTrade, "Cool Book") ==true){
      //initiate counter trade
      secAccount.createCounterTrade(firstAccount, "Cool Book", "Meh Book", "1.00", "That wasn't a very good offer.");
      dataModel.saveTrade(secAccount);
    } 
    assertTrue(firstAccount.getTrades()==1);
    assertTrue(firstAccount.getHistorySize()==1); 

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
//check catching blank fields
public void testCheckBlankFields(){
        Account firstAccount = new Account("Madoka", "mm@hotmail.com", "Place");
        firstAccount.addItem("Cool Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
        dataModel.save(firstAccount.items());

        Account secAccount = new Account("Homura", "hh@hotmail.com", "Place");
        secAccount.addItem("Romantic Book", secAccount.getUsername(), 1, 5, 0, public, 0);
        dataModel.save(secAccount.items());

        firstAccount.addFriend(secAccount); 

        firstAccount.createTrade(secAccount, "Cool Book", "Romantic Book", "5.00", 0);

        //other user declines and offers a counter trade
   
        secAccount.declineTrade(firstAccount.currentTrade, "Cool Book");

        if(secAccount.isDeclined(firstAccount.currentTrade, "Cool Book") ==true){
          //initiate counter trade
          secAccount.createCounterTrade(firstAccount, "Cool Book", " ", " ", 0);

        try {dataModel.saveTrade(secAccount);
        } catch (BlankFieldException e){

            showMessage("please fill all fields"); //will write method for this

        }

        assertFalse(dataModel.loadTrade(firstAccount) == firstAccount.trades.get(0));

    }
}

//this function will catch a user who does not make a change when doing a counter trade (prevents people from spamming each other with counter trades if theyre taking too long to decide what they want to do and whatnot)
public void testCheckForNoChanges(){

    DataModel datamodel = new DataModel();
    Account firstAccount = new Account("Name", "Email@hotmail.com", "City");
    Account secAccount = new Account("Wow", "Wow@hotmail.com", "Wowyork City");

    firstAccount.addItem("Cool Book", firstAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(firstAccount.items());

    secAccount.addItem("Special Book", secAccount.getUsername(), 1, 5, 0, public, 0);
    secAccount.addItem("Meh Book", secAccount.getUsername(), 1, 5, 0, public, 0);
    dataModel.save(secAccount.items());

    firstAccount.addFriend(secAccount);

    //create the trade

    firstAccount.createTrade(secAccount, "Special Book", "Cool Book", "5.00", 0); 
    datamodel.saveTrade(firstAccount);

    //other user declines and offers a counter trade
   
    secAccount.declineTrade(firstAccount.currentTrade, "Cool Book");

    if(secAccount.isDeclined(firstAccount.currentTrade, "Cool Book") ==true){
      //initiate counter trade
      secAccount.createCounterTrade(firstAccount, "Cool Book", "Special Book", "1.00", "That wasn't a very good offer."); //Still not sure how this works

      try {dataModel.saveTrade(secAccount);
        }catch (NoChangeException e){
                  showMessage("No changes to counter trade made."); //probably better to not enable button unless they do change something
            }

         assertTrue(dataModel.loadTrade(firstAccount) == dataModel.loadTrade(secAccount));
     } 

 }

}
```

