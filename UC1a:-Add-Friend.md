**Use Case**: Owner add friend   
**Use Case Name**: addFriend   
**Primary Actor**: Owner   
**Goal**: Owner can add a friend   
**Trigger**: Owner chooses the Add Friend option   
**Precondition**: Owner is logged in   
**Postcondition**: On success the user sends a Friend Request to the other user  
**Notes**:   
-OS10  

_**Basic Flow**_:   
1. Owner search for friend's username in Add Friend   
2. System requests username from server    
3. Owner press Add next to username    
4. System creates a FriendRequest on server   
5. System informs user that FriendRequest has been submitted    

_**Exceptions**_:      
2.0 Owner does not have connection to the server   
-2.1: System notifies owner he cannot search due to connection status   
-2.2: System continues to step 6  
3.0.1 username does not exist   
-3.0.1.1: System notifies the owner that searched username does not exist      
-3.0.1.2: Go back to step 1  
3.0.2 username is user's own username   
-3.0.2.1. System notifies the owner that adding oneself as friend is not possible  
-3.0.2.2. Go back to step 1   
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