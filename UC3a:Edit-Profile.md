**Use Case:** 
Users should be able to edit his profile

**Use Case Name:** 
editProfile

**Primary Actor:** 
all users having an account

**Goal:**

Enable users to edit his profile(must contain information about email address and city).

**Trigger:** 

The user presses the "Edit" button when viewing his personal information profile.

**Precondition:** 

1. The user has been logged in

2. The profile containing users's contact information and city is automatically created while the user creates a new account.

**Postcondition:**  

On success the user can check his modified profile.  

**Notes:** 

US2

**Basic Flow:**

1. The user presses the "Edit" button under his information profile

2. System checks if the user is the owner of this profile

3. System allows the user to edit the profile  

4. The user finishes editing the profile and presses the "Update" button

5. System checks whether the user leaves empty information

6. System overwrites the file that recording this user's profile (email,city)

7. System checks connectivity

8. System updates user's profile in app

**Exceptions:**

2. If the user is not the owner of this profile, then he fails to edit profile

   -System creates a toast to show "Only the owner of this profile can do modification"

5. If the user does not fill all information, system creates a toast to remind the user to finish editing
  
   -System continues to check whether the user fills all information until all information are completed

   -if completed, continue to 6

7. System notifies the borrower about connectivity error 

   - System notifies borrower that the request will send when server connection is restored

   - Once the borrower gets connectivity, update to local system 

**Comment:**

**Test:**