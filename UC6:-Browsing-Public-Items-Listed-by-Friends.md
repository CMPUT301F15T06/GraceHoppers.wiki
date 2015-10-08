**Use Case:**

Users browse the items friends have put up for trade publicly

**Use Case Name:**

BrowsePublic

**Primary Actor:**

User

**Goal:**

User can browse public items listed by friends to find something he/she wants to trade for

**Trigger:**

User taps to view friends' public items

**Precondition:**

User must be logged in to browse

User must have at least one friend

User must have connection to the server

User wants to browse from newest to oldest without particularity over category/textual query of their friends' items

**Postcondition:**

On success, a user can browse all publicly posted items from their friends to potentially trade with

**Notes:**

**OS14:** Any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.


**Basic Flow:**

1.0 User taps on the screen to initiate viewing of the friends' publicly listed items

2.0 The system is prompted to return a certain size of list of friends' publicly listed items for displaying to the user

3.0 The user's screen changes to a scrollable list of friends' public items listed by the user's friends which the user can browse as they appear (listed newest at the top of the screen and oldest at the bottom)

4.0 The system will update with more items as the server returns more when the user nears the end of the scrollable list

**Exceptions:**

2.1 No connection to the server at entry(offline activity)

-A popup will appear to inform the user that internet access is required to search the server and to try again when connectivity is restored

2.2 User has no friends

-A mock item will appear in the list of items to tell the user that they have no friends yet and to add someone to view potential trades

3.0 Friends have no publicly listed items up for trade

-If no items currently up for trade publicly, in list area have a mock listing asking the user if they would like to put an item up for trade

4.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the user

**Test:**

1.0 Test if public list returns only the items listed public

1.1 Check the order of the publicly returned items

2.0 Check connection to server

3.0 Assert if user has/has no friends

4.0 Assert friends have no publicly listed items

```

public BrowsePublic extends ActivityInstrumentationTestCase{

//this constructor tests if the list returned holds public items and if it has returned in the right order
public void testBrowsePublic(){

DataModel datamodel = new DataModel(); //for saving/loading/etc

//create two accounts to create items with

Account testAccounta = new Account(); 
testAccounta.setUsername("shadownater");
testAccounta.setEmail("shadownater@hotmail.com");
testAccounta.setCity("Edmonton");
testAccounta.addItem("Cool Book", testAccounta.getUsername(), 1, 5, 0, public, 0); //assume adds to a list created in testAccount class
dataModel.save(testAccounta.items()); //storing the list inside the Account class

Account testAccountb = new Account();
testAccountb.setUsername("jlovas");
testAccountb.setEmail("jlovas@ualberta.ca");
testAccountb.setCity("Edmonton");
testAccountb.addItem("Spooky Book", testAccountb.getUsername(), 1, 4, 0, public, 0); //assume adds to a list created in testAccount class
dataModel.save(testAccountb.items()); //storing the list inside the Account class


Account testAccountc = new Account();
testAccountc.setUsername("someone");
testAccountc.setEmail("someone@ualberta.ca");
testAccountc.setCity("Whoville");
testAccountc.addItem("Horton Hears a Who", testAccountc.getUsername(), 1, 4, 0, private, 0); //assume adds to a list created in testAccount class
dataModel.save(testAccountc.items); //storing the list inside the Account class

//test retrieval of publicly listed items - should not return private items from testAccountc

Account publicFriendList = new Account();
publicFriendList.setUsername("someone");
publicFriendList.setEmail("someone@ualberta.ca");
publicFriendList.setCity("Whoville");

//make friends with testAccounta,b,c

publicFriendList.addFriend(testAccounta);
publicFriendList.addFriend(testAccountb);
publicFriendList.addFriend(testAccountc);
publicFriendList.items = dataModel.loadPublicFriend();

//check contents of public list, assert it is in the proper order

assertTrue(publicFriendList.items.get(0) == testAccounta.items.get(0));
assertTrue(publicFriendList.items.get(1) == testAccountb.items.get(0));

//assert that the privately listed item is not listed

assertTrue(publicFriendList.items.size() == 2);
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
 myAccount.setUsername("jlovas");
 myAccount.setEmail("jlovas@ualberta.ca");
 myAccount.setCity("Edmonton");
 assertTrue(myAccount.numFriends()==0);
}

//test if the user's friends have no publicly listed items
public void testNoPublicItems{
 Datamodel datamodel = new Datamodel();

 Account myAccount = new Account();
 myAccount.setUsername("jlovas");
 myAccount.setEmail("jlovas@ualberta.ca");
 myAccount.setCity("Edmonton");

 Account friendAccount = new Account();
 friendAccount.setUsername("friend");
 friendAccount.setEmail("friend@ualberta.ca");
 friendAccount.setCity("Neatoville");
 friendAccount.addItem("Horton Hears a Who", friendAccount.getUsername(), 1, 4, 0, private, 0);
 dataModel.save(friendAccount.items); 

 myAccount.addFriend(friendAccount);
 
 Account publicFriendList = new Account();
 publicFriendList.setUsername("person");
 publicFriendList.setEmail("person@ualberta.ca");
 publicFriendList.setCity("Neatoville");

 publicFriendList.items = dataModel.loadPublicFriend();

 assertTrue(publicFriendList.items.size() ==0);
}

}
```