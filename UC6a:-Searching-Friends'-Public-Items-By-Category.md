**Use Case:**

Borrower can search friends' publicly listed items by one of ten categories at a time

**Use Case Name:**

BrowsePublicByCategory

**Primary Actor:**

Borrower 

**Goal:**

Borrower can browse friends' public items by a category to find something he/she wants to trade for

**Trigger:**

Borrower picks from a list of the 10 categories

**Precondition:**

Borrower must be logged in to browse

Borrower must have at least one friend

Borrower must have connection to the server

Borrower wants to browse a particular category

**Postcondition:**

On success, a borrower can browse friends' items listed under the specific category picked to potentially trade with

**Notes:**

**OS14:** any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.

**BS4:** I want to search/browse the inventories of my friends by category.


**Basic Flow:**

1.0 Borrower is on the screen of publicly listed items (assume borrower has successfully navigated here) and taps a small drop-down menu which expands so the borrower can read it and picks one category from the pre-listed ten available

2.0 The system is prompted to return a certain size of list of chosen category items for displaying to the borrower 

3.0 The borrower's screen changes to a scrollable list of the chosen category's items listed by their owners which the borrower can browse the category items as they appear (listed newest at the top of the screen and oldest at the bottom)

4.0 The system will update with more items when the borrower nears the end of the scrollable list

**Exceptions:**

1.0 Borrower has no friends

-A mock item will appear in the list of items to tell the borrower that they have no friends yet and to add someone to view potential trades

2.0 No connection to the server upon category selection

-System notifies the borrower that internet access is required to search the server and to try again when connectivity is restored

3.0 Friends have no items listed in that category

-If no public items currently up for trade in chosen category by friends, in list area have a mock listing asking the borrower if they would like to put an item up for trade

4.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the borrower 

**Extends:**

UC6: Browsing Public Items Listed By Friends

**Test:**

1.Test that the list returned from the system is a list of public items by category, in the right order, and is only of public listings

2. Check for connection to server

3.0 Assert if borrower has/has no friends

4.0 Assert if friends have no publicly listed items

```

public BrowsePublicByCategory extends ActivityInstrumentationTestCase{

//this constructor tests if the list returned holds public items, if they have returned in the right order, and if they are of the chosen category
public void testBrowsePublicByCategory(){

DataModel datamodel = new DataModel(); //for saving/loading/etc

//create two accounts to create items with

Account testAccounta = new Account("shadownater", "shadownater@hotmail.com", "Edmonton"); 
testAccounta.addItem("Cool Book", testAccounta.getUsername(), 1, 5, 6, public, 0); //assume adds to a list created in testAccount class
dataModel.save(testAccounta.getItems()); //storing the list inside the Account class

Account testAccountb = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
testAccountb.addItem("Spooky Book", testAccountb.getUsername(), 1, 4, 6, public, 0); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountb.getItems()); //storing the list inside the Account class


Account testAccountc = new Account("someone", "someone@ualberta.ca", "Whoville");
testAccountc.addItem("Horton Hears a Who", testAccountc.getUsername(), 1, 4, 6, private, 0); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountc.getItems); //storing the list inside the Account class

Account testAccountd = new Account("me", "me@ualberta.ca", "Cool Village");
testAccountd.addItem("How to be Cool", testAccountd.getUsername(), 1, 4, 3, private, 0); //assume adds to a list, 3= a category represented like an enum 
dataModel.save(testAccountd.getItems); //storing the list inside the Account class

//test retrieval of publicly listed items by category - should not return private items from testAccountc

Account publicFriendListByCategory = new Account("someone", "someone@ualberta.ca", "Whoville");

//make friends with testAccounta,b,c,d

publicFriendListByCategory.addFriend(testAccounta);
publicFriendListByCategory.addFriend(testAccountb);
publicFriendListByCategory.addFriend(testAccountc);
publicFriendListByCategory.addFriend(testAccountd);
publicFriendListByCategory.setPublicView(dataModel.browsePublicFriend(6)); //assuming some form of passing to grab correct category

//check contents of public list, assert it is in the proper order, and also checks that they are of the category (6)

assertTrue(publicFriendListByCategory.getPublicView(0) == testAccounta.getItem(0));
assertTrue(publicFriendListByCategory.getPublicView(1) == testAccountb.getItem(0));

//assert that the privately listed item is not listed

assertTrue(publicFriendListByCategory.getPublicViewSize() == 2);
Account privateList = new Account("PrivateDude", privacy@yahoo.ca", "None");
privateList.setPivateView(dataModel.loadPrivate(testAcountc));
assertTrue(privateList.getPrivateView(0) == testAccountc.getItem(0));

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
 assertTrue(myAccount.getNumFriends()==0);
}

//test if the borrower's friends have no publicly listed items in that category
public void testNoPublicCategoryItems{
 Datamodel datamodel = new Datamodel();

 Account myAccount = new Account("jlovas", "jlovas@ualberta.ca", "Edmonton");
 
 Account friendAccount = new Account("friend", "friend@ualberta.ca", "Neatoville");
 friendAccount.addItem("Horton Hears a Who", friendAccount.getUsername(), 1, 4, 7, private, 0); //7= category bu enum value
 dataModel.save(friendAccount.getItems()); 

 myAccount.addFriend(friendAccount);

 Account publicCategoryFriendList = new Account("person", "person@ualberta.ca", "Neatoville");

 publicCategoryFriendList.setPublic(dataModel.loadPublicFriend(7));

 assertTrue(publicCategoryFriendList.getPublicSize() ==0);
}

}
```