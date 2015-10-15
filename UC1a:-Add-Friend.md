**Use Case**: Owner add friend   
**Use Case Name**: addFriend   
**Primary Actor**: Owner   
**Goal**: Owner can add a friend   
**Trigger**: Owner chooses the Add Friend option   
**Precondition**: Owner is logged in   
**Postcondition**: On success the user is added to the owner's friendlist   
**Notes**:   
-OS10  

_**Basic Flow**_:   
1. Owner search for friend's username in Add Friend   
2. System requests username from server   
3. System displays searched user   
4. Owner press Add next to username    
5. System stores added user in friendlist on server   
6. System directs owner to friend list  

_**Exceptions**_:      
2.0 Owner does not have connection to the server   
-2.1: System notifies owner he cannot search due to connection status   
-2.2: System continues to step 6  
3.0 username does not exist   
-3.1: System notifies the owner that searched username does not exist      
-3.2: Go back to step 1  
5.0 Owner does not have connection to the server   
-5.1: System notifies owner he cannot add friend due to connection status   
-5.2: System continues to step 6  
5.0.01 Desired friend is already in Owner's friendlist  
-5.1.01: System tells owner that they are already friends  
-5.2.01: Go back to step 1

_**Test**_  
1.Find a friend in the database  
2.Check network connection  
3.Successfully add a new friend

```
import android.test.ActivityInstrumentationTestCase2;

public class AddFriendTest extends ActivityInstrumentationTestCase2{

@Override
    public AddFriendTest(){
        super(AddFriend.class);
    }

    public void testFindFriend(){
   //test if it can add a friend from 
    Account friendo = new Account("yourfriend","friendly@ualberta.ca","Montreal");
    DataModel dataModel =new DataModel();
    datamodel.save(friendo); //save the friend onto the database

    DataManager datamanager = new DataManager();

   assertTrue(searchForFriend(friendo.getUsername())); //check to see if friend exists in database

   

    try{searchForFriend("notarealusername"); //check to see if friend exists in database
   } catch (FriendNotFoundException e){
     showmessage("username does not exist");
     assertFalse(datamanager.getInfoByUsername("notarealusername"); //will have to write more on how this method works
    }  

}

public void testcheckConnectivity(){
        //if theres no connectivity, direct user to friendlist
        DataModel dataModel =new DataModel();

        MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
        try{mockNetWorkManager.connect();
        }
        catch(NetWorkNotAvailableException x){
            showMessage("network unavailable"); //will write method for this

            goToFriendList(); //sends user to friend list

        }

    }

public void testaddFriend(){
//test to add a new friend
   Account friendo = new Account("yourfriend","friendly@ualberta.ca","Montreal");
   Account me = new Account("myself","memer@ualberta.ca","Grande Prairie");

   me.addFriend(friendo);
   assertTrue(me.hasFriend(friendo));
   int numfriends = me.getFriendListSize();
   assertTrue(numfriends==1)

  try{me.addFriend(friendo);
} catch( AlreadyFriendedException e){ //ensure they're not your friend already
   showmessage("User is already in your friends list");
   assertTrue(me.hasFriend(friendo)&&numfriends==1);
   
   }
}


}
```