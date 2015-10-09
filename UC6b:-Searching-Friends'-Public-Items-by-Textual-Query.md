**Use Case:**

Borrowers can search friends' publicly listed items by textual query (ie, by item name or description)

**Use Case Name:**

BrowsePublicByTextualQuery

**Primary Actor:**

Borrower

**Goal:**

Borrower can browse friends' public items by a typed textual query to find something he/she wants to trade for

**Trigger:**

Borrower uses a search bar located on the browse public listings screen and enters what they would like to search for

**Precondition:**

Borrower must be logged in to browse

Borrower must have at least one friend

Borrower must have connection to the server

Borrower wants to browse a specific textual query

**Postcondition:**

On success, the borrower can browse items listed under the query they searched to potentially trade with

**Notes:**

**OS14:** any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.

**BS4:** I want to search/browse the inventories of my friends by category.

**BS5:** I want to search/browse the inventories of my friends by textual query..

**Basic Flow:**

1.0 Borrower is on the screen of friends' publicly listed items (assume the borrower has successfully navigated here) and uses a search bar located on the friends' publicly listed items screen to begin typing a query

1.1. The borrower may be searching for a textual query after they have chosen a category (ie, they are searching within a category). This narrows the search within the category.

2.0 The system is prompted to return a certain size of list of the specific textual query items for displaying to the borrower , found by matching either name or item description

3.0 The borrower's screen changes to a scrollable list of the textual query items listed by their owners (the borrower's friends) which the borrower can browse as they appear (listed newest at the top of the screen and oldest at the bottom)

4.0 The system will update with more items as the borrower nears the end of the scrollable list

**Exceptions:**

1.0 Borrower has no friends

-System notifies the borrower he does not have friends and to add friends to view potential trades  

2.0 No connection to the server upon sending textual query to search for matching items

-System informs borrower of connection status and to try again when connectivity is restored

3.0 No items found for the textual query

-If no items match the query, display in list results that no items matching the textual query were found

4.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-System display what is returned the end of the entries to the borrower   

**Extends:**

UC6: Browsing Public Items Listed by Friends, and (depending) UC6a: Searching Friends' Public Items by Category

**Tests:**

1.0 Test that the list returned from the system is a list of the items matching the query, in the right order, and is only of public listings

1.1 Test that the list returned from the system is a list of the items matching the query and the category if query is done within a category

2.0 Check for connection to server

3.0 Assert if borrower has/has no friends

4.0 Assert if friends have no publicly listed items

```

public BrowsePublicByTextualQuery extends ActivityInstrumentationTestCase{

//this constructor tests if the list returned holds public items, if they have returned in the right order, and if they are of the matching query
public void testBrowsePublicByTextualQuery(){

DataModel datamodel = new DataModel(); //for saving/loading/etc

//create two accounts to create items with

Account testAccounta = new Account("shadownater", "shadownater@hotmail.com", "Edmonton"); 
testAccounta.addItem("Cool Book", testAccounta.getUsername(), 1, 5, 6, public, "This book is about ice and cold"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccounta.getItems()); //storing the list inside the Account class

Account testAccountb = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
testAccountb.addItem("Spooky Book", testAccountb.getUsername(), 1, 4, 6, public, "Halloween novel for dark nights"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountb.getItems()); //storing the list inside the Account class


Account testAccountc = new Account("someone", "someone@ualberta.ca", "Whoville");
testAccountc.addItem("Horton Hears a Who", testAccountc.getUsername(), 1, 4, 6, private, "A dark Dr. Seuss story"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountc.getItems()); //storing the list inside the Account class

//test retrieval of publicly listed items by category - should not return private items from testAccountc

Account publicFriendListByTQuery = new Account("MyName", "myName@hotmail.com", "Calgary");

//make friends with testAccounta,b,c,d

publicFriendListByTQuery.addFriend(testAccounta);
publicFriendListByTQuery.addFriend(testAccountb);
publicFriendListByTQuery.addFriend(testAccountc);
publicFriendListByTQuery.setPublicView(dataModel.loadPublicFriend("Dark")); //assuming some form of passing to match the textual query

//check contents of public list, assert it is in the proper order, and check that the items are of the matching query

assertTrue(publicFriendListByTQuery.getPublicView(0) == testAccountb.getItem(0));

//assert that the privately listed item is not listed

assertTrue(publicFriendListByTQuery.getPublicViewSize() == 1);
Account privateList = new Account("PrivateDude", privacy@yahoo.ca", "None");
privateList.setPrivateView(dataModel.loadPrivate());
assertTrue(privateList.getPrivateView(0) == testAccountc.getItem(0));

}

//this function tests for finding a textual query within a category
public void testTextualWithinCategory(){

//create accounts with items within a category and have textual descriptions/names

Account testAccounta = new Account("Hue", "Hue@hotmail.com", "GP"); 
testAccounta.addItem("Cool Book", testAccounta.getUsername(), 1, 5, 6, public, "This book is about ice and cold"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccounta.getItems()); //storing the list inside the Account class

Account testAccountb = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
testAccountb.addItem("Spooky Book", testAccountb.getUsername(), 1, 4, 6, public, "Halloween novel for dark nights"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountb.getItems()); //storing the list inside the Account class

Account testAccountc = new Account("someone", "someone@ualberta.ca", "Whoville");
testAccountc.addItem("Horton Hears a Who", testAccountc.getUsername(), 1, 4, 3, public, "A dark Dr. Seuss story"); //assume adds to a list, 3= a category represented like an enum 
dataModel.save(testAccountc.getItems()); //storing the list inside the Account class

Account testAccountd = new Account("Joe", "joe@ualberta.ca", "Whoville");
testAccountd.addItem("Windchimes", testAccountd.getUsername(), 1, 4, 6, private, "A dark sounding sound"); //assume adds to a list, 3= a category represented like an enum 
dataModel.save(testAccountd.getItems()); //storing the list inside the Account class

//test retrieval of publicly listed items by textual query and category - should not return private items from testAccountc

Account publicFriendListByTQC = new Account("Birdman", "Birdman@hotmail.com", "Birdcity");

//make friends with testAccounta,b,c,d

publicFriendListByTQC.addFriend(testAccounta);
publicFriendListByTQC.addFriend(testAccountb);
publicFriendListByTQC.addFriend(testAccountc);
publicFriendListByTQC.addFriend(testAccountd);
publicFriendListByTQC.setPublicView(dataModel.loadPublicFriend(6, "Dark")); //assuming some form of passing to match the textual query

//check contents of public list by matching textual query + category - b should be the only one in the list

assertTrue(publicFriendListByTQC.getPublicView(0) == testAccountb.getItems(0));

//assert that the privately listed item is not listed

assertTrue(publicFriendListByTQC.getItemsSize() == 1);
Account privateList = new Account("PrivateDude", privacy@yahoo.ca", "None");
privateList.setPrivateView(dataModel.loadPrivate());
assertTrue(privateList.getPrivateView(0) == testAccountd.getItem(0));
assertTrue(privateList.getPrivateViewSize() == 1);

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

//test for if the borrower has no friends
public void testNoFriends(){
 Account myAccount = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
 assertTrue(myAccount.numFriends()==0);
}

//test if the borrower's friends have no publicly listed items matching the query
public void testNoPublicTQItems{
 Datamodel datamodel = new Datamodel();

 Account myAccount = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
 
 Account friendAccount = new Account("friend", "friend@ualberta.ca", "Neatoville");
 friendAccount.addItem("Horton Hears a Who", friendAccount.getUsername(), 1, 4, 7, private, "A dark tale by Dr. Seuss"); //7= category bu enum value
 dataModel.save(friendAccount.items); 

 myAccount.addFriend(friendAccount);

 Account publicTQFriendList = new Account("person", "person@ualberta.ca", "Neatoville");
 
 publicTQFriendList.setPublicView(dataModel.loadPublicFriend("Dark"));

 assertTrue(publicTQFriendList.getPublicViewSize() ==0);
}

}
```