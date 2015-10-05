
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
On success the user should be logged in at the start page

**Notes:**
-OS9

**Basic Flow:**

1. The user opens the app

2. System prompts the user for a username 

3. System displays start page with the user logged in   

**Exceptions:**

1: Systems notifies user of login error due to connection status

2: If the username does not exist ,the system will prompt the user to try again

**Comments**

use a toast to tell the user about all these exceptions.

2.System continues to check if the username exists until the user enters a correct username

**Test:**

