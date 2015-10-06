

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

1.2: If the user does not enter all information, system prompts the user to complete information

**Comments**

use a toast to tell the user about all these exceptions.

1.1: System continues to check if the username exists until the user enters a username that does not exist

2.2: A toast to show that the user successfully creates a new acount

**Test:**

1. whether the file is successfully created



