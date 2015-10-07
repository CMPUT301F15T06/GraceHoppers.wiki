Use Case: User view inventory of other users  

Use Case Name: viewItem  

Primary Actor: All users that have logged in  

Goal: Allow users to view the publicly shared items of any other users and privately shared items of friends  

Trigger: when the user opens other users' accounts and clicks on "view his/her inventory" option in the menu  

Precondition: the viewer has already logged in and has the right to view items of certain levels of privacy  

Postcondition: the viewer is able to view a list of items  

Notes: ??  

Basic Flow:  
1.The user opens another user's profile  
2.The user chooses "view his/her item" from the menu in the user's profile page  
3.The systems sends request to the database  
4.The database management system returns the items of all publicly shared items, and private items as well if the view is a friend of the owner  


Exceptions:  
2. The viewer is not a friend  
-2.1. It shows "You do not have the right to view his private items" under "shared with friends"  
-2.2. The viewer could go back to his/her profile page and sends a friend request  
-2.3. Empty inventory, then it shows up under "publicly shared" or "shared with friends"(if friends, otherwise it's no-right-to-view warning) accordingly  

3. there is no internet connection  
-3.1. it doesn't show any items of strange users, only an offline warning, but retrieves from local storage the inventory of friends

(no automatic page redirecting)  

Test:
