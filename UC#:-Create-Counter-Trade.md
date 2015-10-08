**Use Case:**
Borrower/Owner wants to compose a counter trade initialized with the items of the former trade (only for declined or unprocessed trades).

**Use Case Name:**
CreateCounterTrade

**Primary Actor:** 
Borrower/Owner

**Goal:**

Enable borrower/owner to compose counter trade initialized with the items of the former trade.

**Trigger:**

The borrower/owner views his trade(unprocessed trade in current trade list or declined trade in trade history) and press the "create counter trade" button under this trade  

**Notes:**   
-OS17

**Precondition:**    
The former trade that new counter-trade is based on should be unprocessed(within current trade) or declined (in trade history)     
     
**Postcondition:**    
1. The new counter trade is initialized with items of the former trade   
2. Former trade request is deleted from trade history or trade list     
3. Both parties can find new counter trade request in their trade lists          
 
**Basic Flow:**

1. The borrower/owner views his trade(unprocessed trade in current trade list or declined trade in trade history) and presses the "create counter trade" button under this trade    
2. System initializes the counter trade request with items in former trade
3. System prompts borrower/owner to fill other information including    
   a:items used as collateral       (optional)       
   b:expense information            (necessary)     
   d:other notes                    (optional)     
4. Borrower/Owner fills information and presses "save" upon completion    
5. System deletes former trade and stores data of counter trade request onto server    
6. System adds new counter trade request into borrower's and owner's trade list   
7. System notifies borrower/owner there is new counter trade

**Exceptions:**  
4.0 Text missing in one or more of necessary fields    
   -4.1: System notifies borrower/owner to complete necessary information   
   -4.2: if completed, continue to step 5    
 
4.0 Borrower/Owner does not have connection to the server   
   -4.1: System notifies borrower/owner that the counter request will be sent when server connection is   restored    
   -4.2: System stores the counter trade request on the local system 
