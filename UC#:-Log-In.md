
**Use Case:**
user log in

**Use Case Name:**
logIn

**Primary Actor:** 
all users that already have an account

**Goal:** 
enable users to log in at the start page

**Trigger:** 
the user opens the app 

**Precondition:**
the user already has an account and remembers his username   

**Postcondition:** 
On success the user should be logged in be directed to the start page

**Notes:** 
-OS9

**Basic Flow:**

1. The user opens the app   
2. System prompts the user for a username  
3. System retrieves username from server   
4. System displays start page with the user logged in   

**Exceptions:**   
3.0 User does not have connection to the server    
-3.1: System notifies owner of login error due to connection   
-3.2: Go back to step 2   
4.0 Username does not exist   
-4.1: System notifies the user that searched username does not exist   
-4.2: Go back to step 2  

**Test:**

1. That the username exists

```
import android.test.ActivityInstrumentationTestCase2;

public class LogInTest extends ActivityInstrumentationTestCase2{

    @Override
    public LogInTest(){
        super(LogIn.class);
    }

       public void testLogIn(){
//check to see if a username exists
DataModel dataModel =new DataModel();
username_input= "cmput301";
Account testa = new Account();
testa.setUsername(username_input);
testa.setEmail("cmput301@ualberta.ca");
testa.setCity("Edmonton");
dataModel.save(testa); //saving it to the server

assertTrue(checkAccountDBS(username_input));

username_input2= "funtimes";

       try{(checkAccountDBS(username_input2)); //check the database of accounts for this username
}    catch(UsernameNotFoundException e){
       showmessage("username does not exist");
       goToLogin(); //sends user to login page

       }
}

public void testcheckConnectivity(){
        //stop users from signing in if theres no network
        DataModel dataModel =new DataModel();
        MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
        try{mockNetWorkManager.connect();
        }
        catch(NetWorkNotAvailableException x){
            showMessage("network unavailable"); //will write method for this

            goToLogin(); //sends user to login page

        }
    }

}