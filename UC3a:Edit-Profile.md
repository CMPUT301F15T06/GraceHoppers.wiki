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

2. System prompts the user to edit the profile  

3. The user finishes editing the profile and presses the "Update" option

4. System stores user information onto server  

5. System directs user to profile

**Exceptions:**

1.0 If the user is not the owner of this profile
   -1.1: System notifies user that he cannot edit this profile
   -1.2: Continues to step 5 

3.0 If the user does not fill all information, system creates a toast to remind the user to finish editing 
   -3.1: System continues to check whether the user fills all information
   -3.2: If completed, continues to 6

5.0 System notifies the borrower about connectivity error 
   - 5.1: System notifies borrower that  

   - Once the borrower gets connectivity, update to local system 

**Comment:**

**Test:**