**Use Case**: Owner edit an item in inventory   
**Use Case Name**: editItem   
**Primary Actor**: Owner   
**Goal**: Owner can edit an item in their inventory   
**Trigger**: Owner chooses the Edit option   
**Precondition**: Owner is logged in and item already exists   
**Postcondition**: On success the item is edited and reloaded to inventory   
**Notes**:   
-OS1   
-OS5   
_**Basic Flow**_:    
1. User find item in inventory and select Info  
2. System requests item data from the server    
3. System directs the owner to the item's info page  
4. Owner select edit to edit this item  
5. Owner changes one or more text field and save        
6. System stores item with new data on server    
7. System directs owner to the item's info page  

_**Exceptions**_:   
1.0 Item does not exist   
-1.1: System notifies owner to add a new item   
-1.2: If added, owner continues to step 2   
2.0 Owner does not have connection to the server   
-2.1 System requests item data from local server instead    
-2.2 System continues to step 3   
5.0 Text missing in one or more text field of name, quantity, quality, category, share preferences, and comments    
-5.1: System notifies the owner to fill out missing text fields   
-5.2: If filled, owner continues to step 6   
6.0 Owner does not have connection to the server   
-6.1: System notifies owner that the item will be added when server connection is restored   
-6.2: System stores the item on the local system   
-6.3: System continues to step 7   

_**Test**_  
1. Owner can look up the existing item's info  
2. Owner can change any editable field on the item  
3. Item's info is updated    
4. Check for connection to the server

```
import android.test.ActivityInstrumentationTestCase2;

public class EditItemTest extends ActivityInstrumentationTestCase2{

    @Override
    public EditItemTest(){
        super(EditItem.class);
    }

   public void testLookAtItemInfo(){
//test to see if owner can access the info
   Account testAccount = new Account();
   Book booky = new Book();
        booky.setTitle("How to code good");  
        booky.setAuthor("Abram Hindle");  
        booky.setQuantity(1);  
        booky.setCategory("Textbook");  
        
        testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
        
        Book b = testAccount.getbooks().getbook();
        assertTrue(b.getAuthor()==booky.getAuthor() && b.getTitle()==booky.getTitle() && b.getQuantity()==booky.getQuantity() && b.getCategory()==booky.getCategory()); //is the book we retrieved the same as the one we stored
  }

//tests to see if any/all field can be changed:
    public void testUpdateTitle(){

   Account testAccount = new Account();
   Book booky = new Book();
        booky.setTitle("How to code good");  
          
        testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist

        String new_title = "Baking for Arsonists"
        UpdateTitle(testAccount.getbooks().getItem(0), new_title); //updates the book's title
        assertTrue(testAccount.getbooks().getItem(0).getTitle()==new_title);
           

}

   public void testUpdateAuthor(){
        Account testAccount = new Account();
        Book booky = new Book();
        booky.setAuthor("Abram Hindle");
        testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
String new_author = "Burnabee Burns"

}

   public void testUpdateQuantity(){
 Account testAccount = new Account();
   Book booky = new Book();
        booky.setQuantity(1);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
 int new_quantity =7; 

}

   public void testUpdateCategory(){
Account testAccount = new Account();
   Book booky = new Book();
booky.setCategory("textbook"); 
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
int new_category = 2;
}

   public void testUpdateQuality(){
   Account testAccount = new Account();
   Book booky = new Book();
   booky.setQuality(5);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
int new_quality = 25;
}

   public void testUpdatePrivate(){
Account testAccount = new Account();
   Book booky = new Book();
booky.setPrivate(false);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
boolean new_private = false;
}

   public void testUpdateComments(){
Account testAccount = new Account();
   Book booky = new Book();
booky.setComments(false);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
boolean new_comments = true;
}

   public void testUpdatePhoto(){
Account testAccount = new Account();
   Book booky = new Book();
booky.setPhoto(0);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
Photo new_photo = new Photo(0); //no photo

}

}
```