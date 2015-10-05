
**Use Case:**
user log in

**Use Case Name:**
logIn

**Primary Actor:** 
all users

**Goal:** 
enable users to log in at the start page

**Trigger:** 
the user opens the app 

**Precondition:**
the user remembers his username or wants to create a new account

**Postcondition:** 
On success the user should be logged in at the start page

**Notes:**
-OS9

**Basic Flow:**

1. The user opens the app

2. System prompts the user for username (or provides an option to create a new account)

3. case 1: if the user already has an account, the user will be logged in after correctly entering the username

   case 2: if the user wants to create a new account, the system prompts the user to enter username, email and city. After successfully creating a new account, go back to step 2

4. System displays start page with the user logged in   

**Exceptions:**

3.0.1: Systems notifies user of login error due to connection status

3.1.1: If the username does not exist , the system will prompt the user to try again

3.2.1: If the new username that the user wishes to create already exists, system prompts the user to use other usernames

3.2.2: If the user does not enter all informations, system prompts the user to complete information

**Comments**

use a toast to tell the user about all these exceptions.

3.2.1:System continues to check if the new username already exists until the user enters a username does not exist

3.2.2:A toast to show that the user successfully creates a new acount

**Test:**

