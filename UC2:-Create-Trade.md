
**Use Case:**
the borrower wants to offer a trade with a friend

**Use Case Name:**
CreateTrade

**Primary Actor:** 
the borrower

**Goal:**

enable the borrower to send trade request to owner's trade list and also save it into borrower's own trade list.

**Trigger:**

The borrower views his friend's item inventory and press the "create a trade" button under his friend's item inventory  

**Notes:**   
-OS15   
-BS6  
-BS12  

**Precondition:**    
1. The borrower has at least one friend.   
2. The owner (the person that the borrower wishes to create a trade with) must be a friend of the borrower.     
3. The owner's item inventory must contain at least one item.     

**Postcondition:**    
1. The borrower can find this new trade request in his trade list.    
3. The owner can see the this new trade request in his trade list.      
2. The owner will be notified of this trade request.   
     
**Basic Flow:**

1. The borrower views his friend's item inventory and chooses the "create trade" option under his friend's item inventory  
2. System checks whether the owner is the borrower's friend     
3. The borrower enters information about 
   a:the items he wants to borrow   (necessary)    
   b:the items he use as collateral (optional)    
   c:expense information            (necessary)   
   d:other notes                    (optional)   
   and press save upon completion    
4. System stores data of trade request onto server    
5. System adds new trade request into borrower's and owner's trade list   
8. System notifies owner there is new trade request    

**Exceptions:**  
3.0 Text missing in one or more of necessary fields    
   -3.1: System notifies the borrower to complete necessary information   
-3.2: if completed, continue to step 4   
4.0 Borrower does not have connection to the server   
-4.1: System notifies borrower that the request will send when server connection is restored    
-4.2: System stores the request on the local system   

**Comments:**


**Test**
 
1. Test if trade can be successfully created and seen by the other user involved

2. Test connectivity

3. Catch missing textfields

```

public CreateTrade extends ActivityInstrumentationTestCase{

//this constructor tests if the trade is successfully created and seen by the other user
  public void testCreateTrade(){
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

    assertTrue(secAccount.getTradeNotifications()==1);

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

        try {dataModel.saveTrade(firstAccount);
        } catch (BlankFieldException e){

            showMessage("please fill all fields"); //will write method for this

        }

        assertfalse(dataModel.loadTrade(firstAccount) == firstAccount.trades.get(0));

    }
}

}
```