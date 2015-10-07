
**Use Case:**
the borrower wants to offer a trade with a friend

**Use Case Name:**
createTrade

**Primary Actor:** 
the borrower

**Goal:**

enable the borrower to send trade request to owner's trade list and also save it into borrower's own trade list.

**Trigger:**

The borrower views his friend's item inventory and press the "create a trade" button under his friend's item inventory  

**Notes:**   
-BS6  
-BS12  

**Precondition:**

1. The borrower has at least one friend.

2. The owner (the person that the borrower wishes to create a trade with) must be a friend of the borrower.

3. The owner's item inventory must contain at least one item.

**Postcondition:** 

1. The borrower can find this new trade request in his trade list.

3. The owner can see the this new trade request in his trade list.

2. The owner will be notified by red color of his "trade list" button which prompts him to read request in his trade list.

**Basic Flow:**

1. The borrower views his friend's item inventory and presses the "create a trade" button under his friend's item inventory

2. System checks whether the owner is borrower's friend
  
3. System opens an EditText for editing trade request

3. The EditText prompts the borrower to enter information about 

   a:the items he wants to borrow   (necessary)

   b:the items he use as collateral (optional)

   b:expense information            (necessary)

   c:other notes                    (optional)

4. The borrower presses the "Send" button under the EditText

5. System saves data of trade request into file 

6. System checks connectivity 

7. System adds new trade request into borrower's and owner's trade list

8. System notifies owner there is new trade request by changing the color of "trade list" button 

**Exceptions:**

2. The item inventory belongs to the person that is not the borrower's friend.

   - Toast to show the borrower can not trade with the owner

3. The borrower does not enter necessary information 
   
   - System continues to check whether the borrower has completed necessary information 

5. File already exists

   - Overwrite the file if it already exists

6. Connection error
  
   - System notifies the borrower about connectivity error and save data in EditText for later use.
   6.1 Once the borrower gets connectivity, return to step 4

**Comments:**


**Test**
 