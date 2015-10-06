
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

2. The owner will be notified by "unread request" in his inbox which prompts him to read request in his trade list.

**Notes:**
BS6
BS9
BS10
BS12
BS13

**Basic Flow:**

1. The borrower views his friend's item inventory and press the "create a trade" button under his friend's item inventory

2. 

**Exceptions:**

1.1: The item inventory belongs to the person that is not the borrower's friend.

1.2: The owner of item inventory do not contain any item

**Comments: **

1.1: If the owner is not borrower's friend, the borrower can not trade with the owner

1.2: If the owner does not have any publicly shared item in his item inventory, the borrower can not trade with the owner.
