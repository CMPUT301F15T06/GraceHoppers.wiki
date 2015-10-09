**Use Case:**

Borrowers can navigate to their friends' pages and search their publicly listed items up for trade by one of ten categories at a time

**Use Case Name:**

BrowseFriendByCategory

**Primary Actor:**

Borrower 

**Goal:**

Borrower can browse a specific friends' public items by a category to find something he/she wants to trade for

**Trigger:**

Borrower picks from a list of the 10 categories when on a friends' items page

**Precondition:**

Borrower must be logged in to browse

Borrower must have at least one friend

Borrower must be looking at a friends' list of items

Borrower must have connection to the server

Borrower wants to browse a friend's items by a particular category

**Postcondition:**

On success, a borrower can browse a specific friends' items listed under the specific category picked to potentially trade with

**Notes:**

**OS14:** any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.

**BS4:** I want to search/browse the inventories of my friends by category.

**BS13:** I should be able to browse the inventories of friends that I previously looked at. Cache the inventories of the friends.


**Basic Flow:**

1.0 Borrower is on a friend's page of publicly listed items (assume borrower has successfully navigated here) and taps a small drop-down menu which expands so the borrower can read it and picks one category from the pre-listed ten available

2.0 The system fetches the particular category among the friend's public items and displays a list of chosen category items    

2.1 The system stores the fetched list in the cache.

3.0 The borrower's screen changes to a scrollable list of the chosen category's items where the borrower can browse a specific friends' category of items as they appear (listed newest at the top of the screen and oldest at the bottom)

4.0 The system will update with more items as the server returns more when the borrower nears the end of the scrollable list

**Exceptions:**

2.1 No connection to the server upon category selection

-System notifies the borrower that connection is required to search the server and to try again when connectivity is restored and displays previous cache if it has one

2.2 The specific friend has no items listed in that category

-If no public items are currently up for trade in chosen category by the specific friend, in list area have a mock listing telling the borrower there are no items listed in that category

4.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the borrower 

**Extends:**

UC6: Browsing Public Items Listed By Friends

**Tests:**

1.0 Test that the list returned from the system is a list of the specific friend's items by category, in the right order, and is only of public listings

2.0 Check for connection to server

2.1 Load cache of previously seen items

3.0 Assert if the specific friend has no publicly listed items for that category

```

public BrowseFriendByCategory extends ActivityInstrumentationTestCase{

//this constructor tests if the list returned holds public items, if they have returned in the right order, and if they are of the chosen category
public void testBrowseFriendByCategory(){

DataModel datamodel = new DataModel(); //for saving/loading/etc

//create two accounts to create items with

Account testAccounta = new Account("shadownater", "shadownater@hotmail.com", "Edmonton"); 
testAccounta.addItem("Cool Book", testAccounta.getUsername(), 1, 5, 6, public, 0); //assume adds to a list created in testAccount class
testAccounta.addItem("Nice Book", testAccounta.getUsername(), 1, 5, 6, public, 0);
dataModel.save(testAccounta.getItems()); //storing the list inside the Account class
dataModel.cache(testAccounta.getItems()); //this one caches it locally - .save saves to the server

Account testAccountb = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
testAccountb.addItem("Spooky Book", testAccountb.getUsername(), 1, 4, 6, public, 0); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountb.getItems()); //storing the list inside the Account class
dataModel.cache(testAccountb.getItems()); //this one caches it locally - .save saves to the server

Account testAccountc = new Account("someone", "someone@ualberta.ca", "Whoville");
testAccountc.addItem("Horton Hears a Who", testAccountc.getUsername(), 1, 4, 6, private, 0); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountc.getItems()); //storing the list inside the Account class
dataModel.cache(testAccountc.getItems()); //this one caches it locally - .save saves to the server

Account testAccountd = new Account("me", "me@ualberta.ca", "Cool Village");
testAccountd.addItem("How to be Cool", testAccountd.getUsername(), 1, 4, 3, private, 0); //assume adds to a list, 3= a category represented like an enum 
dataModel.save(testAccountd.getItems()); //storing the list inside the Account class
dataModel.cache(testAccountd.getItems()); //this one caches it locally - .save saves to the server

//test retrieval of publicly listed items by category - should not return private items from testAccountc

Account specificFriendListByCategory = new Account("someone", "someone@ualberta.ca", "Whoville");

//make friends with testAccounta,b,c,d

specificFriendListByCategory.addFriend(testAccounta);
specificFriendListByCategory.addFriend(testAccountb);
specificFriendListByCategory.addFriend(testAccountc);
specificFriendListByCategory.addFriend(testAccountd);
specificFriendListByCategory.setFriendView(dataModel.browseSpecificFriend(testAccounta, 6)); //assuming some form of passing to grab correct category

//check contents of public list, assert it is in the proper order, and also checks that they are of the category (6)

assertTrue(specificFriendListByCategory.getItem(0) == testAccounta.getItem(0));
assertTrue(specificFriendListByCategory.getItem(1) == testAccounta.getItem(1));
//assert that the privately listed item is not listed

assertTrue(specificFriendListByCategory.items.size() == 1);
Account privateList = new Account("PrivateDude", privacy@yahoo.ca", "None");
privateList.setPrivateView(dataModel.loadPrivateFriend(testaccountc)); //some sort of function to load a specific user's private items
assertTrue(privateList.getItem(0) == testAccountc.getItem(0));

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

//test if the borrower's specific friend have no publicly listed items in that category
public void testNoSpecificCategoryItems{
 Datamodel datamodel = new Datamodel();

 Account myAccount = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
 
 Account friendAccount = new Account("friend", "friend@ualberta.ca", "Neatoville");
 friendAccount.addItem("Horton Hears a Who", friendAccount.getUsername(), 1, 4, 7, private, 0); //7= category bu enum value
 dataModel.save(friendAccount.getItems()); 
 dataModel.cache(friendAccount.getItems()); //this one caches it locally - .save saves to the server

 myAccount.addFriend(friendAccount);

 Account specificCategoryFriendList = new Account("person", "person@ualberta.ca", "Neatoville");

 specificCategoryFriendList.setFriendView(dataModel.loadSpecificFriend(friendAccount, 7));

 assertTrue(specificCategoryFriendList.getFriendViewSize() ==0);
}

//this function tests if cache is successfully retrieved
public void testCheckCache(){
                    
Datamodel datamodel = new Datamodel();

 Account myAccount = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
 
 Account friendAccount = new Account("friend", "friend@ualberta.ca", "Neatoville");
 friendAccount.addItem("Horton Hears a Who", friendAccount.getUsername(), 1, 4, 7, public, 0); //7= category bu enum value
 dataModel.cache(friendAccount.getItems()); //this one caches it locally - .save saves to the server

 myAccount.addFriend(friendAccount);
  
  MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
  assertTrue(mockNetWorkManager.connect()=false);
  
  Account cacheList = new Account("person", "person@ualberta.ca", "Neatoville");
  cacheList.setFriendView(dataModel.browseSpecificFriend(friendAccount, 7));
  //I'm really not sure how to check that cache is from the server but not all of it obviously?
  //so I'm checking that the cache is the same as what was stored by the account
       
  assertTrue(cacheList.getItem(0) == friendAccount.getItem(0));
    }


}
```