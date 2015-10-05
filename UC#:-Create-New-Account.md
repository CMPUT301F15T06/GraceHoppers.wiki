

**Use Case:** 
users wishes to create a new account

**Use Case Name:** 
createAccount

**Primary Actor:** 
all users want to create a new account

**Goal:**
enable users to create a new account


**Trigger:** 
the user presses the "create new account" button on logIn page.

**Precondition:** 

the username and email that the user wants to use does not exist in system

**Postcondition:** 

On success the user should have an account with unique username and email address and return to logIn page

**Notes:** 
-OS9

**Basic Flow:**

1. System prompts the user to enter username, email and city

2. System records user's information about username, email and city into file named "username.sav"

3. After successfully creating a new account, return to logIn page

**Exceptions:**

Systems notifies user of error due to connection status

1.1: If the new username that the user wishes to create already exists, system prompts the user to use other usernames

1.2: If the user does not enter all information, system prompts the user to complete information

**Comments**

use a toast to tell the user about all these exceptions.

1.1: System continues to check if the username exists until the user enters a username that does not exist

2.2: A toast to show that the user successfully creates a new acount

**Test:**

1. whether the file is successfully created



