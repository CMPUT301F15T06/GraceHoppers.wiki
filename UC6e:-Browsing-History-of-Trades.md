**Use Case:**

Borrowers can browse the history of their trades involving themselves 

**Use Case Name:**

BrowseMyTradeHistory

**Primary Actor:**

Borrower 

**Goal:**

Borrower can browse all personal past trading history on their profile

**Trigger:**

Borrower taps a tab on their own profile or another borrower'sto view the trading history

**Precondition:**

Borrower must be logged in to browse history

Borrower must have connection to the server

Borrower wants to see the history of themselves

**Postcondition:**

On success, a borrower will be able to browse their personal trading history, which includes trades that have been completed and trades that have been cancelled

**Notes:**

**OS20:** I can browse all past and current trades involving me.

**OS21:** I can browse all past and current trades involving me as either borrower or owner. I should look at my trades and trades offered to me.

**BS9:** I can browse all past and current trades involving me.  
**BS10:**  I can browse all past and current trades involving me as either borrower or owner. I should look at my trades and trades offered to me.  
**OS29**: I should be able to browse in-progress trades, and complete trades. 


**Basic Flow:**

1.0 Borrower is on their profile and taps to view history of trades

2.0 The system is prompted to return a certain size of list of the history of the borrower's trades

3.0 The borrower's screen changes to a scrollable list of the history of the borrower which the borrower can browse as they appear (listed newest at the top of the screen and oldest at the bottom)

4.0 The system will update with more trades as the server returns more when the borrower nears the end of the scrollable list

**Exceptions:**

2.1 No past history of trades

-System displays a mock entry stating that the borrower has not made any trades yet

2.2 No connection to the server upon requesting to browse the history of the borrower personal trades

-System notifies the borrower that connection is required to search the server and to try again when connectivity is restored

4.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-System display what is returned, at the end have a mock list entry that indicates the end of the entries to the borrower 

**Extends:**

UC6: Browsing Public Items Listed By Friends

**Tests:**

1.0 Test if history list returns only the history of the borrower(personal)

1.1 Check that nothing is returned for a borrower with no history

2.0 Check connection to server

```

public BrowseMyTradeHistory extends ActivityInstrumentationTestCase{

//this constructor tests if the list returned holds public items and if it has returned in the right order
public void testBrowseMyTradeHistory(){

DataModel datamodel = new DataModel(); //for saving/loading/etc

//create two accounts to create items with

Account testAccounta = new Account("shadownater", "shadownater@hotmail.com", "Edmonton"); 
testAccounta.addItem("Cool Book", testAccounta.getUsername(), 1, 5, 0, public, 0); //assume adds to a list created in testAccount class
testAccounta.addItem("Nice Book", testAccounta.getUsername(), 1, 5, 0, public, 0);
testAccounta.addItem("Amazing Book", testAccounta.getUsername(), 1, 5, 0, public, 0);
dataModel.save(testAccounta.items()); //storing the list inside the Account class

Account testAccountb = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
testAccountb.addItem("Spooky Book", testAccountb.getUsername(), 1, 4, 0, public, 0); //assume adds to a list created in testAccount class
dataModel.save(testAccountb.items()); //storing the list inside the Account class

Account testAccountc = new Account("someone", "someone@ualberta.ca", "Whoville");
testAccountc.addItem("Horton Hears a Who", testAccountc.getUsername(), 1, 4, 0, public, 0); //assume adds to a list created in testAccount class
dataModel.save(testAccountc.items); //storing the list inside the Account class

Account testAccountd = new Account("George", "george@ualberta.ca", "Georgeville");
testAccountd.addItem("My Book", testAccountd.getUsername(), 1, 4, 0, public, 0); //assume adds to a list created in testAccount class
dataModel.save(testAccountd.items); //storing the list inside the Account class

//be each other's friends

testAccounta.addFriend(testAccountb);
testAccounta.addFriend(testAccountc);
testAccounta.addFriend(testAccountd);

//have testAccounta trade with b,c, and d

testAccounta.createTrade(testAccountb, "Spooky Book", "Cool Book", "5.00", 0); //this is very mocked up; will need to be more specific once we set up the createTrade function
testAccounta.createTrade(testAccountc, "Horton Hears a Who", "Nice Book", "5.00", 0);
testAccounta.createTrade(testAccountd, "My Book", "Amazing Book", "5.00", 0);

//accept trades on other end

testAccountb.acceptTrade(testAccounta.currentTrade, "Cool Book"); //again, very mocked up
testAccountc.declineTrade(testAccounta.currentTrade, "Nice Book");
testAccountd.acceptTrade(testAccounta.currentTrade, "Amazing Book");

//test retrieval of personal history
Account historyAccount = new Account("HistoryMan", "history@hotmail.com", "Hinton");
historyAccount.items = loadHistory(testAccounta);

//check contents of history, assert it is in the proper order

assertTrue(historyAccount.items.get(0) == testAccounta.items.get(0));
assertTrue(historyAccount.items.get(1) == testAccountb.items.get(0));

//assert a way to tell that these are history - maybe we will have a boolean for this?

assertTrue(historyAccount.items.get(0).tradeFinished());
assertTrue(historyAccount.items.get(1).tradeFinished());

}

//this function tests for connectivity
public void testcheckConnectivity(){
                    
MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
          try{mockNetWorkManager.connect();
          assertTrue(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
       }
       catch(NetWorkNotAvailableException x){
            showMessage("Network unavailable, please try again with a better connection"); //will write method for this
            assertFalse(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
          }//end of catch
          
    }

//test to be certain borrower has no history
public void testNoHistory{
 Datamodel datamodel = new Datamodel();

 Account myAccount = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
 
 Account historyList = new Account("person", "person@ualberta.ca", "Neatoville");

 historyList.items = dataModel.loadHistory(myAccount);

 assertTrue(historyList.items.size() ==0);
}

}
```