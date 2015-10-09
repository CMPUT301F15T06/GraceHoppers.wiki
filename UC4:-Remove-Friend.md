**Use Case**: user removes a friend from friendlist   
**Use Case Name**: removeFriend   
**Primary Actor**: User
**Goal**: Users can remove a friend from their friendlist   
**Trigger**: User chooses the "Remove friend" option   
**Precondition**: User have at least one friend  
**Postcondition**: On success the friend is removed from the user's friendlist   
**Notes**:   
-OS11   
  
_**Basic Flow**_:   
1. User find this friend in his friendlist and chooses "Remove friend" option beside friend's name   
2. System asks user to confirm removal of friend   
3. User confirms to remove this friend     
5. System removes this friend from user's friendlist on server   
6. System directs owner to friendlist page       
_**Exception**_:   
2.0 User does not confirm the deletion of this friend
  -2.1 Request cancelled    
5.0 User does not have connection to the server   
  -5.1:System notifies user that the friend will be removed when server connection is restored   
  -5.2:System removes the friend from user's friendliest on the local system   
  -5.3:System continues to step 6   

_**Test**_

```
import android.test.ActivityInstrumentationTestCase2;

public class RemoveFriendTest extends ActivityInstrumentationTestCase2{

@Override
    public RemoveFriendTest(){
        super(RemoveFriend.class);
    }

    public void testFindFriend(){
    Account friendo = new Account("yourfriend","friendly@ualberta.ca","Montreal");
    DataModel dataModel = new DataModel();
    datamodel.save(friendo); //save the friend onto the database

   assertTrue(searchForFriend(friendo.getUsername())); //check to see if friend exists in database

   

    try{searchForFriend("notarealusername"); //check to see if friend exists in database
   } catch (FriendNotFoundException e){
     showmessage("username does not exist");
    }  

}

public void testcheckConnectivity(){
        //if theres no connectivity, direct user to login page
        DataModel dataModel =new DataModel();

        MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
        try{mockNetWorkManager.connect();
        }
        catch(NetWorkNotAvailableException x){
            showMessage("network unavailable"); //will write method for this

            goToFriendList(); //sends user to friend list

        }

    }

public void testRemoveFriend(){

}


}
```