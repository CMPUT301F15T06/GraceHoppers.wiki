**Use Case:**

Borrowers can  navigate to their friends' pages and search their publicly listed items up for trade by textual query, matching to either the item name or description

**Use Case Name:**

BrowseFriendByTextualQuery

**Primary Actor:**
Borrower 

**Goal:**

Borrowers can browse a specific friends' public items by matching textual query to find something he/she wants to trade for

**Trigger:**

Borrower enters a search when on a friends' items page

**Precondition:**

Borrower must be logged in to browse

Borrower must have at least one friend

Borrower must be looking at a friends' list of items

Borrower must have connection to the server

Borrower wants to browse a friend's items by a textual query

**Postcondition:**

On success, a borrower can browse a specific friends' items matching the searched textual query to potentially trade with

**Notes:**

**OS14:** any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.

**BS5:** I want to search/browse the inventories of my friends by textual query..

**BS13:** I should be able to browse the inventories of friends that I previously looked at. Cache the inventories of the friends.


**Basic Flow:**

1.0 Borrower is on a friend's page of publicly listed items (assume borrower has successfully navigated here) and begins a search by typing what they are looking for

1.1. The borrower may be searching for a textual query after they have chosen a category (ie, they are searching within a category). This narrows the search within the category.

2.0 The system is prompted to return a certain size of list of items matching the query for displaying to the borrower 

2.1 The system stores the fetched list in the cache.

3.0 The borrower's screen changes to a scrollable list of the items matching the query which the borrower can browse a specific friends' items matching the query as they appear (listed newest at the top of the screen and oldest at the bottom)

4.0 The system will update with more items as the server returns more when the borrower nears the end of the scrollable list

**Exceptions:**

2.1 No connection to the server upon category selection

-System informs the borrower that internet access is required to search the server and to try again when connectivity is restored and displays previous cache if it has one

2.2 The specific friend has no items matching the textual query

-If no public items are currently up for trade in chosen category by the specific friend, in list area have a mock listing telling the borrower there are no items listed in that category

4.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the borrower 

**Extends:**

UC6: Browsing Public Items Listed By Friends, and (depending) UC6a: Searching Friends' Public Items by Category

**Tests:**

1.0 Test that the list returned from the system is a list of the items matching the query, in the right order, and is only of public listings

1.1 Test that the list returned from the system is a list of the items matching the query and the category if query is done within a category

2.0 Check for connection to server

2.1 Load cache of previously seen items

3.0 Assert if the specific friend has no publicly listed items

```

public BrowseFriendByTextualQuery extends ActivityInstrumentationTestCase{

//this constructor tests if the list returned holds public items, if they have returned in the right order, and if they are of the matching query
public void testBrowseFriendByTextualQuery(){

DataModel datamodel = new DataModel(); //for saving/loading/etc

//create two accounts to create items with

Account testAccounta = new Account("shadownater", "shadownater@hotmail.com", "Edmonton"); 
testAccounta.addItem("Cool Book", testAccounta.getUsername(), 1, 5, 6, public, "This book is about ice and cold"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccounta.getItems()); //storing the list inside the Account class
dataModel.cache(testAccounta.getItems());

Account testAccountb = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
testAccountb.addItem("Spooky Book", testAccountb.getUsername(), 1, 4, 6, public, "Halloween novel for dark nights"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountb.getItems()); //storing the list inside the Account class
dataModel.cache(testAccountb.getItems());

Account testAccountc = new Account("someone", "someone@ualberta.ca", "Whoville");
testAccountc.addItem("Horton Hears a Who", testAccountc.getUsername(), 1, 4, 6, private, "A dark Dr. Seuss story"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountc.getItems()); //storing the list inside the Account class
dataModel.cache(testAccountc.getItems());
//test retrieval of specific friend's publicly listed items by textual query - should not return private items from testAccountc

Account specificFriendListByTQuery = new Account("MyName", "myName@hotmail.com", "Calgary");

//make friends with testAccounta,b,c

specificFriendListByTQuery.addFriend(testAccounta);
specificFriendListByTQuery.addFriend(testAccountb);
specificFriendListByTQuery.addFriend(testAccountc);
specificFriendListByTQuery.setFriendView(dataModel.browseSpecificFriend(testAccountb, "Dark")); //assuming some form of passing to match the textual query

//check contents of public list, assert it is in the proper order, and check that the items are of the matching query

assertTrue(specificFriendListByTQuery.getItem(0) == testAccountb.getItem(0));

//assert that the privately listed item is not listed

assertTrue(specificFriendListByTQuery.items.size() == 1);
Account privateList = new Account("PrivateDude", privacy@yahoo.ca", "None");
privateList.setFriendView(dataModel.loadPrivate(testAccountc));
assertTrue(privateList.getItem(0) == testAccountc.getItem(0));

}

//this function tests for finding a textual query within a category
public void testTextualWithinCategorySpecific(){

//create accounts with items within a category and have textual descriptions/names

Account testAccounta = new Account("Hue", "Hue@hotmail.com", "GP"); 
testAccounta.addItem("Cool Book", testAccounta.getUsername(), 1, 5, 6, public, "This book is about ice and cold"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccounta.getItems()); //storing the list inside the Account class
dataModel.cache(testAccounta.getItems());

Account testAccountb = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
testAccountb.addItem("Spooky Book", testAccountb.getUsername(), 1, 4, 6, public, "Halloween novel for dark nights"); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountb.getItems()); //storing the list inside the Account class
dataModel.cache(testAccountb.getItems());

Account testAccountc = new Account("someone", "someone@ualberta.ca", "Whoville");
testAccountc.addItem("Horton Hears a Who", testAccountc.getUsername(), 1, 4, 3, public, "A dark Dr. Seuss story"); //assume adds to a list, 3= a category represented like an enum 
dataModel.save(testAccountc.getItems()); //storing the list inside the Account class
dataModel.cache(testAccountc.getItems());

Account testAccountd = new Account("Joe", "joe@ualberta.ca", "Whoville");
testAccountd.addItem("Windchimes", testAccountd.getUsername(), 1, 4, 6, private, "A dark sounding sound"); //assume adds to a list, 3= a category represented like an enum 
dataModel.save(testAccountd.getItems()); //storing the list inside the Account class
dataModel.cache(testAccountd.getItems());

//test retrieval of publicly listed items by textual query and category - should not return private items from testAccountc

Account specificFriendListByTQC = new Account("Birdman", "Birdman@hotmail.com", "Birdcity");

//make friends with testAccounta,b,c,d

specificFriendListByTQC.addFriend(testAccounta);
specificFriendListByTQC.addFriend(testAccountb);
specificFriendListByTQC.addFriend(testAccountc);
specificFriendListByTQC.addFriend(testAccountd);
specificFriendListByTQC.setFriendView(dataModel.browseSpecificFriend(testAccountb, 6, "Dark")); //assuming some form of passing to match the textual query

//check contents of public list by matching textual query + category - b should be the only one in the list

assertTrue(publicFriendListByTQC.getItem(0) == testAccountb.getItem(0));

//assert that the privately listed item is not listed

assertTrue(publicFriendListByTQC.getFriendViewSize() == 1);
Account privateList = new Account("PrivateDude", privacy@yahoo.ca", "None");
privateList.items = dataModel.loadPrivate(testAccountd);
assertTrue(privateList.getItem(0) == testAccountd.getItem(0));
assertTrue(privateList.getFriendViewSize() == 1);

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

//test if the borrower's specific friend has no publicly listed items matching the query
public void testNoSpecificTQItems{
 Datamodel datamodel = new Datamodel();

 Account myAccount = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
 
 Account friendAccount = new Account("friend", "friend@ualberta.ca", "Neatoville");
 friendAccount.addItem("Horton Hears a Who", friendAccount.getUsername(), 1, 4, 7, private, "A dark tale by Dr. Seuss"); //7= category bu enum value
 dataModel.save(friendAccount.getItems()); 

 myAccount.addFriend(friendAccount);

 Account specificTQFriendList = new Account("person", "person@ualberta.ca", "Neatoville");
 
 specificTQFriendList.setFriendView(dataModel.loadSpecificFriend(friendAccount, "Dark"));

 assertTrue(specificTQFriendList.getFriendViewSize() ==0);
}

//this function tests if cache is successfully retrieved
public void testCheckCache(){
                    
Datamodel datamodel = new Datamodel();

 Account myAccount = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
 
 Account friendAccount = new Account("friend", "friend@ualberta.ca", "Neatoville");
 friendAccount.addItem("Horton Hears a Who", friendAccount.getUsername(), 1, 4, 7, public, "A dark tale by Dr. Seuss"); //7= category bu enum value
 dataModel.cache(friendAccount.getItems()); //this one caches it locally - .save saves to the server

 myAccount.addFriend(friendAccount);
  
  MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
  assertTrue(mockNetWorkManager.connect()=false);
  
  Account cacheList = new Account("person", "person@ualberta.ca", "Neatoville");
  cacheList.setFriendView(dataModel.loadSpecificFriend(friendAccount, "dark"));
  //I'm really not sure how to check that cache is from the server but not all of it obviously?
  //so I'm checking that the cache is the same as what was stored by the account
       
  assertTrue(cacheList.getItem(0) == friendAccount.getItem(0));
    }

}
```