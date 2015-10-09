**Use Case:** 
Users should be able to edit his profile

**Use Case Name:** 
editProfile

**Primary Actor:** 
all users having an account

**Goal:**

Enable users to edit his profile(must contain information about email address and city) and photo download preference.   

**Trigger:** 

The user chooses "Edit" option when viewing his personal information profile.

**Precondition:** 

1. The user has been logged in  
2. The profile containing users' contact information and city is automatically created while the user creates a new account.  

**Postcondition:**  

On success the user can check his modified profile.  

**Notes:**   
BS11   
US1   
US2   

**Basic Flow:**  
1. User chooses "Edit" option under his profile  
2. System prompts the user to edit the profile     
3. User finishes editing the profile and selects update option  
4. System stores user information onto server     
5. System directs user to profile

**Exceptions:**  
3.0 If the user gives an invalid email  
   -3.1: System tells user that the email is invalid  
   -3.2: System continues to check whether the user fills all information  
   -3.3: If completed, continue to 5  
3.1 If the user does not fill all required information  
   -3.1.1: System notifies the user to finish editing    
   -3.1.2: System continues to check whether the user fills all information  
   -3.1.3: If completed, continue to 5  
4.0 User does not have connection to the server   
  -4.1: System notifies user that the profile will be updated when server connection is restored  
  -4.2: System stores the modified profile on the local system  
  -4.3: Continue to step 5  

**Comment:**

**Test:**  
1. Owner can change editable information on their profile  
2. Profile is updated  
3. Check for connection to the server  

```
import android.test.ActivityInstrumentationTestCase2;

public class EditProfileTest extends ActivityInstrumentationTestCase2{
//does not give the option to change the username as the username must be permenant
    @Override
    public EditProfileTest(){
        super(EditProfile.class);
    }

   public void testEditEmail(){
//test to change user's email
   Account testAccount = new Account("coolperson", "cool@ualberta.ca", "Calgary");
   String new_email = "uncool@ualberta.ca";
   String bad_email = "what";
   String blank_email = "";

   EditEmail(testAccount, new_email);
   assertTrue(testAccount.getEmail()==new_email);

   //cant change email to something invalid
   try{EditEmail(testAccount, bad_email);
} catch (InvalidEmailException e){
   showmessage("Invalid email");
   assertFalse(testAccount.getEmail()==bad_email);
   
}

   //cant leave it blank
   try{EditEmail(testAccount, blank_email);
} catch (InvalidEmailException e){
   showmessage("Must fill in field");
   assertFalse(testAccount.getEmail()==blank_email);
   
}

}


   public void testEditCity(){
//test to change user's city
   Account testAccount = new Account("coolperson", "cool@ualberta.ca", "Calgary");
   String new_city = "Toronto";
   String blank_city = "";

   EditCity(testAccount, new_city);
   assertTrue(testAccount.getCity()==new_city);


   //cant leave it blank
   try{EditCity(testAccount, blank_city);
} catch (InvalidCityException e){
   showmessage("Must fill in field");
   assertFalse(testAccount.getCity()==blank_city);
   
}

}


public void testcheckConnectivity(){
        //if theres no connectivity, direct user to login page

        MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
        try{mockNetWorkManager.connect();
        }
        catch(NetWorkNotAvailableException x){
            showMessage("network unavailable, changes will be stored"); //will write method for this

            DataModel datamodel = new DataModel();
           Account testAccount = new Account("coolperson", "cool@ualberta.ca", "Calgary");
           String new_email = "uncool@ualberta.ca";
           String new_city = "Toronto";
            EditEmail(testAccount, new_email);
            EditCity(testAccount, new_city);
            datamodel.savelocal(testAccount);

           assertTrue(datamodel.loadlocal().getEmail()==new_email && datamodel.loadlocal().getCity()==new_city);

        }

    }


}
```