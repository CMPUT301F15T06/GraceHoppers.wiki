

**Use Case:** 
users wish to create a new account

**Use Case Name:** 
createAccount

**Primary Actor:** 
all users who want to create a new account

**Goal:**
enable users to create a new account


**Trigger:** 
the user presses the "create new account" button on logIn page.

**Precondition:** 

the username and email that the user wants to use does not exist in the system   

**Postcondition:**  

On success the user should have an account with a unique username and email address  

**Notes:** 
-OS9  
-OS12  
-BS1  

**Basic Flow:**

1. System prompts the user to enter username, email and city 

2. System stores the user's username, email and city (into a file named "username.sav") (or onto the server?)

3. System directs the user to logIn page

**Exceptions:**

1.a.0 System already has the username or email the user entered stored on server  
-1.a.1 System notifies user that the username or email already exist   
-1.a.2 Go back to step 1  
1.b.0 Text missing in one or more text field of username, email, and city   
-1.b.1: System notifies user to fill out missing text fields  
-1.b.2: If filled, owner continues to step 2   
2.0: User does not have connection to the server
-2.1: System notifies user that account will be created when server connection restores   
-2.2: System stores the user info on the local system   
-2.3: System directs the user to logIn page   


**Test:**

1. whether the file is successfully created and saved
2. That you cannot create an account with an already-existing email or username
3. The account will not accept blank fields
4. Check for connection to the server

```
import android.test.ActivityInstrumentationTestCase2;

public class CreateAccountTest extends ActivityInstrumentationTestCase2{

@Override
public CreateAccountTest(){
super(CreateAccount.class);
}

public void testSaveAccount(){
Account testa = new Account();
testa.setUsername("cmput301");
testa.setEmail("cmput301@ualberta.ca");
testa.setCity("Edmonton");

saveInFile(testa);

asserttrue(loadfromFile()==testa);

Account testb = new Account();
testb.setUsername("cmput301");
testb.setEmail("cmput301@ualberta.ca");
testb.setCity("Edmonton");

try {saveInFile(testb);
} catch (AlreadyExistsException e){

Context context = getApplicationContext();
CharSequence text = "Username or email already exists";
int duration = Toast.LENGTH_SHORT;

Toast toast = Toast.makeText(context, text, duration);
toast.show();

}

Account testc = new Account();
testc = loadFromFile();

assertfalse(testc==testb);

}
}
```