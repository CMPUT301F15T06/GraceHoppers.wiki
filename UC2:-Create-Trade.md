
**Use Case:**
the borrower wants to offer a trade with a friend

**Use Case Name:**
createTrade

**Primary Actor:** 
the borrower

**Goal:**
enable the borrower to send trade requests to his friends  

**Trigger:**
selecting the Trade option on his friend's (inventory or profile)?

**Precondition:**  
-the borrower have at least one friend   
-the said friend have at least one item to trade   

**Postcondition:** 
On success the borrower and the owner is able to see trade details including:  
-the item(s) that the borrower wants to borrow   
-the item(s) that the borrower is willing to trade  
-profile link of the borrower and the owner  

**Notes:**
-BS6  
-BS12  

**Basic Flow:**


**Goal:** 
enable the borrower to send trade request to owner's trade list and also save it into borrower's own trade list.

**Trigger:** 
The borrower views his friend's item inventory and press the "create a trade" button under his friend's item inventory

**Precondition:**

1. The borrower has at least one friend.

2. The borrower can view his friend's item inventory while even offline.

3. The owner (the person that the borrower wishes to create a trade with) must be borrower's friend.

4. The item inventory of the owner must contains at least one item.

5. If the borrower wishes to review this owner's item inventory while offline, he needs to view the owner's inventory before.

6. If the borrower wishes to push application and expense information, he needs to get connectivity. 

**Postcondition:** 

1. The borrower can find this new trade request in his trade list.

3. The owner can see the this new trade request in his trade list.

2. The owner will be notified by red color of his "trade list" button which prompts him to read request in his trade list.

**Notes:**

BS6
BS9
BS10
BS12
BS13

**Basic Flow:**

1. The borrower views his friend's item inventory and press the "create a trade" button under his friend's item inventory

2. System checks whether the owner is borrower's friend
   2-1: if the owner is not borrower's friend, show a toast "can not create a trade with stranger"
   2-2: if the owner is borrower's friend, system opens an EditText 

3. The EditText prompts the borrower to enter information about 
   a:the items he wants to borrow   (necessary)
   b:the items he use as collateral (optional)
   b:expense information            (necessary)
   c:other notes                    (optional)

4. The borrower presses the "Send" button under the EditText

5. System saves data of trade request into file 

6. System checks connectivity 

7. System add new trade request into borrower's and owner's trade list

8. System notifies owner there is new trade request by changing the color of "trade list" button 

**Exceptions:**

1. The owner of item inventory do not contain any item

2. The item inventory belongs to the person that is not the borrower's friend.

3. The borrower does not enter necessary information 

5. File already exists

6. Connection error

**Comments:**

1: If the owner does not have any publicly shared item in his item inventory, then there is no "create a trade" button under owner's item inventory, thus the borrower can not trade with the owner.

2.1: If the owner is not borrower's friend, the borrower can not trade with the owner

3: System continues to check whether the borrower has completed necessary information 

5: Overwrite the file if it already exists

6: System notifies the borrower about connectivity error and save data in EditText for later use.
   6.1 Once the borrower gets connectivity, return to step 4
 
