**Use Case:** 
Users should be able to edit his profile

**Use Case Name:** 
editProfile

**Primary Actor:** 
all users having an account

**Goal:**

Enable users to edit his profile( which contains information about email address and city).

**Trigger:** 

The user presses the "Edit" button when viewing his personal information profile.

**Precondition:** 

1. The user already has an account 

2. The user has been logged in

3. The profile contains users's contact information and city is automatically created while creating a new account.

**Postcondition:**  

On success the user can check his modified profile and data in file are also updated.  

**Notes:** 

US2

**Basic Flow:**

1. The user presses the "Edit" button under his information profile

2. System checks if the user is the owner of this profile

3. System allows the user to edit the profile(which is an EditText)

   3.1 EditText contains email address and city (which can not be empty)

4. The user finishes editing the profile and presses the "Update" button

5. System checks whether the user leaves empty information

6. System overwrites the file that recording this user's profile (email,city)

7. System checks connectivity

8. System updates user's profile in app

**Exceptions:**

1. If the profile does not exist, then create a new file to record data for profile

2. If the user is not the owner of this profile, then he fails to edit profile

5.1 If the user does not fill all information, system creates a toast to remind the user to finish editing
  
5.2 System continues to check whether the user fills all information until all information are completed

8. System notifies the borrower about connectivity error 
   6.1 Once the borrower gets connectivity, return to step 4 

**Comment:**

2. System creates a toast to show "Only the owner of this profile can do modification"

8. System creates a toast to show "Connectivity error, try later"
 
**Test:**

