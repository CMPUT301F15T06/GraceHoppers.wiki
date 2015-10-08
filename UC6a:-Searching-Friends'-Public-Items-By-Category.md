**Use Case:**

Users can search friends' publicly listed items by one of ten categories at a time

**Use Case Name:**

BrowsePublicByCategory

**Primary Actor:**

User

**Goal:**

User can browse friends' public items by a category to find something he/she wants to trade for

**Trigger:**

User picks from a list of the 10 categories

**Precondition:**

User must be logged in to browse

User must have at least one friend

User must have connection to the server

User wants to browse a particular category

**Postcondition:**

On success, a user can browse friends' items listed under the specific category picked to potentially trade with

**Notes:**

**OS14:** any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.

**BS4:** I want to search/browse the inventories of my friends by category.


**Basic Flow:**

1.0 User is on the screen of publicly listed items (assume user has successfully navigated here) and taps a small drop-down menu which expands so the user can read it and picks one category from the pre-listed ten available

2.0 The system is prompted to return a certain size of list of chosen category items for displaying to the user

3.0 The user's screen changes to a scrollable list of the chosen category's items listed by their owners which the user can browse the category items as they appear (listed newest at the top of the screen and oldest at the bottom)

4.0 The system will update with more items when the user nears the end of the scrollable list

**Exceptions:**

1.0 User has no friends

-A mock item will appear in the list of items to tell the user that they have no friends yet and to add someone to view potential trades

2.0 No connection to the server upon category selection

-A popup will appear to inform the user that internet access is required to search the server and to try again when connectivity is restored

3.0 Friends have no items listed in that category

-If no public items currently up for trade in chosen category by friends, in list area have a mock listing asking the user if they would like to put an item up for trade

4.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the user

**Extends:**

UC6: Browsing Public Items Listed By Friends

**Test:**

1.Test that the list returned from the system is a list of public items by category, in the right order, and is only of public listings

2. Check for connection to server

3.0 Assert if user has/has no friends

4.0 Assert if friends have no publicly listed items

```

public BrowsePublicByCategory extends ActivityInstrumentationTestCase{

//this constructor tests if the list returned holds public items, if they have returned in the right order, and if they are of the chosen category
public void testBrowsePublicByCategory(){

DataModel datamodel = new DataModel(); //for saving/loading/etc

//create two accounts to create items with

Account testAccounta = new Account(); 
testAccounta.setUsername("shadownater");
testAccounta.setEmail("shadownater@hotmail.com");
testAccounta.setCity("Edmonton");
testAccounta.addItem("Cool Book", testAccounta.getUsername(), 1, 5, 6, public, 0); //assume adds to a list created in testAccount class
dataModel.save(testAccountb.items()); //storing the list inside the Account class

Account testAccountb = new Account();
testAccountb.setUsername("jlovas");
testAccountb.setEmail("jlovas@ualberta.ca");
testAccountb.setCity("Edmonton");
testAccountb.addItem("Spooky Book", testAccountb.getUsername(), 1, 4, 6, public, 0); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountb.items()); //storing the list inside the Account class


Account testAccountc = new Account();
testAccountc.setUsername("someone");
testAccountc.setEmail("someone@ualberta.ca");
testAccountc.setCity("Whoville");
testAccountc.addItem("Horton Hears a Who", testAccountc.getUsername(), 1, 4, 6, private, 0); //assume adds to a list, 6= a category represented like an enum 
dataModel.save(testAccountc.items); //storing the list inside the Account class

Account testAccountd = new Account();
testAccountd.setUsername("me");
testAccountd.setEmail("me@ualberta.ca");
testAccountd.setCity("Cool Village");
testAccountd.addItem("How to be Cool", testAccountd.getUsername(), 1, 4, 3, private, 0); //assume adds to a list, 3= a category represented like an enum 
dataModel.save(testAccountd.items); //storing the list inside the Account class

//test retrieval of publicly listed items by category - should not return private items from testAccountc

Account publicFriendListByCategory = new Account();
publicFriendListByCategory.setUsername("someone");
publicFriendListByCategory.setEmail("someone@ualberta.ca");
publicFriendListByCategory.setCity("Whoville");

//make friends with testAccounta,b,c,d

publicFriendListByCategory.addFriend(testAccounta);
publicFriendListByCategory.addFriend(testAccountb);
publicFriendListByCategory.addFriend(testAccountc);
publicFriendListByCategory.addFriend(testAccountd);
publicFriendListByCategory.items = dataModel.loadPublicFriend(6); //assuming some form of passing to grab correct category

//check contents of public list, assert it is in the proper order, and also checks that they are of the category (6)

assertTrue(publicFriendListByCategory.items.get(0) == testAccounta.items.get(0));
assertTrue(publicFriendListByCategory.items.get(1) == testAccountb.items.get(0));

//assert that the privately listed item is not listed

assertTrue(publicFriendListByCategory.items.size() == 2);
Account privateList = new Account();
privateList.items = dataModel.loadPrivate();
assertTrue(privateList.items.get(0) == testAccountc.items.get(0));

}

//this function tests for connectivity
public void testcheckConnectivity(){
DataModel dataModel =new DataModel();
//create two accounts to create items with

Account testAccounta = new Account(); 
                    
MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
          try{mockNetWorkManager.connect();
          assertTrue(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
       }
       catch(NetWorkNotAvailableException x){
            showMessage("Network unavailable, please try again with a better connection"); //will write method for this
            assertFalse(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
          }//end of catch
          
    }

//test for if the user has no friends
public void testNoFriends(){
 Account myAccount = new Account();
 Account myAccount = new Account();
 myAccount.setUsername("jlovas");
 myAccount.setEmail("jlovas@ualberta.ca");
 myAccount.setCity("Edmonton");
 assertTrue(myAccount.numFriends()==0);
}

//test if the user's friends have no publicly listed items in that category
public void testNoPublicCategoryItems{
 Datamodel datamodel = new Datamodel();

 Account myAccount = new Account();
 myAccount.setUsername("jlovas");
 myAccount.setEmail("jlovas@ualberta.ca");
 myAccount.setCity("Edmonton");

 Account friendAccount = new Account();
 friendAccount.setUsername("friend");
 friendAccount.setEmail("friend@ualberta.ca");
 friendAccount.setCity("Neatoville");
 friendAccount.addItem("Horton Hears a Who", friendAccount.getUsername(), 1, 4, 7, private, 0); //7= category bu enum value
 dataModel.save(friendAccount.items); 

 myAccount.addFriend(friendAccount);

 Account publicCategoryFriendList = new Account();
 publicCategoryFriendList.setUsername("person");
 publicCategoryFriendList.setEmail("person@ualberta.ca");
 publicCategoryFriendList.setCity("Neatoville");

 publicCategoryFriendList.items = dataModel.loadPublicFriend(7);

 assertTrue(publicCategoryFriendList.items.size() ==0);
}

}
```