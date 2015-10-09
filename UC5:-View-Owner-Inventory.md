**Use Case**: view owner inventory  

**Use Case Name**: viewOwnerInventory  

**Primary Actor**: owner  

**Goal**: Allow the owner to view his own inventory and individual items in inventory   

**Trigger**: Owner chooses view inventory option   

**Precondition**: Owner has logged in    

**Postcondition**: on success, a list of owner's inventory items are displayed   

**Notes**:  
-OS2  
-OS3

_**Basic Flow**_:  
1.Owner chooses inventory option     
2.Systems request data from server   
3.System directs the owner to the inventory page   
4.Owner select item to view in detail  
5.System request item data from server   

_**Exceptions**_:  
2.0 Owner does not have connection to the server  
-2.1 System requests item data from local server instead  
-2.2 System continues to step 3    
4.0 Owner does not have an item in inventory  
-4.1: System notifies owner to add a new item   
-4.2: If added, owner continues to step 2   
5.0 Owner does not have connection to the server  
-5.1 System requests item data from local server instead  
-5.2 System continues to step 3    

Test:

```

public ViewOwnerInventroyTest extends ActivityInstrumentationTestCase{  

//this test checks if the ViewOwnerInventory class returns the right Inventory  

//this function checks if you can view your own inventory   
public void checkMyOwnInventory(){  
        Account testAccount = new Account();
        testAccount.setUserName("Owner");
        Book bookA = new Book();
        Book bookB = new Book();
        Book bookC = new Book();

        bookA.setTitle("AAAA");  
        bookA.setAuthor("AuthorA");  
        bookA.setCategory("ABC");  

        bookB.setTitle("BBBB");  
        bookB.setAuthor("AuthorB");  
        bookB.setCategory("BCA");  

        bookC.setTitle("CCCC");  
        bookC.setAuthor("AuthorC");  
        bookC.setCategory("CAB"); 

        testAccount.addToInventoryByTitle("AAAA");
        testAccount.addToInventoryByTitle("BBBB");
        testAccount.addToInventoryByTitle("CCCC");

        ViewInventory viewInventory = new ViewInventory();

        assertTrue(viewInventory.getInventoryOfOwner("Owner").get(0) == "AAAA" && viewInventory.getInventoryOfOwner("Owner").get(1) == "BBBB" && viewInventory.getInventoryOfOwner("Owner").get(2) == "CCCC");      
}  
 
```   

```   
//test for empty Inventory
public void testEmptyInventory(){ 
        Account testAccount = new Account();
        testAccount.setUserName("OwnerB");
 
        ViewInventory viewInventory = new ViewInventory();

        assertTrue(viewInventory.getInventoryOfOwner("OwnerB").size() == 0);    
}  
```   

```   
//this function tests for connectivity
public void testcheckConnectivity(){
                    
MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
          try{mockNetWorkManager.connect();
          assertTrue(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
       }
       catch(NetWorkNotAvailableException x){
            showMessage("Network unavailable, user will be notified when connection returns"); //will write method for this
            assertFalse(mockNetWorkManager.connect()); //will have to sort out our return value and what to assert
          }//end of catch
          
    }
```   