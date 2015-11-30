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
1. User find item in inventory and views it 
2. System requests item data from local storage    
3. System directs the owner to the item's info page  
4. Owner select edit to edit this item 
4.5 System directs the user to the edit page 
5. Owner changes one or more text field and save        
6. System updates item with the new data on server    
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

//tests to see if any/all fields can be changed:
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

UpdateAuthor(testAccount.getbooks().getItem(0), new_author); //updates the book's author
        assertTrue(testAccount.getbooks().getItem(0).getAuthor()==new_author);

}

   public void testUpdateQuantity(){
 Account testAccount = new Account();
   Book booky = new Book();
        booky.setQuantity(1);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
 int new_quantity =7; 

UpdateQuantity(testAccount.getbooks().getItem(0), new_quantity); //updates the book's quantity
        assertTrue(testAccount.getbooks().getItem(0).getQuantity()==new_quantity);

}

   public void testUpdateCategory(){
Account testAccount = new Account();
   Book booky = new Book();
booky.setCategory("textbook"); 
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
int new_category = 2;

UpdateCategory(testAccount.getbooks().getItem(0), new_category); //updates the book's category
        assertTrue(testAccount.getbooks().getItem(0).getCategory()==new_category);
}

   public void testUpdateQuality(){
   Account testAccount = new Account();
   Book booky = new Book();
   booky.setQuality(5);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
int new_quality = 1;

UpdateQuality(testAccount.getbooks().getItem(0), new_quality); //updates the book's quality
        assertTrue(testAccount.getbooks().getItem(0).getQuality()==new_quality);
}

   public void testUpdatePrivate(){
Account testAccount = new Account();
   Book booky = new Book();
booky.setPrivate(false);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
boolean new_private = true;

UpdatePrivate(testAccount.getbooks().getItem(0), new_private); //updates the book's private
        assertTrue(testAccount.getbooks().getItem(0).getPrivate()==new_private);
}

   public void testUpdateComments(){
Account testAccount = new Account();
   Book booky = new Book();
booky.setComments(false);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
boolean new_comments = true;

UpdateComments(testAccount.getbooks().getItem(0), new_comments); //updates the book's comments
        assertTrue(testAccount.getbooks().getItem(0).getComments()==new_comments);
}

   public void testUpdatePhoto(){
Account testAccount = new Account();
   Book booky = new Book();
booky.setPhoto(0);
testAccount.addItem(booky); 
        assertTrue(testAccount.getbooks().hasItem(booky)); //booky is in the account's booklist
Bitmap new_photo = new Bitmap(1); 

UpdatePhoto(testAccount.getbooks().getItem(0), new_photo); //updates the book's photo
        assertTrue(testAccount.getbooks().getItem(0).getPhoto()==new_photo);

}

public void testcheckConnectivity(){
        //if theres no connectivity, direct user to login page

        MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
        try{mockNetWorkManager.connect();
        }
        catch(NetWorkNotAvailableException x){
            showMessage("network unavailable, info change stored"); //will write method for this
            DataModel datamodel = new DataModel();
            Datamodel.saveLocal(); //stores changes locally to update when theres a connection
            goToInfoPage(); //sends user to info page

        }

    }

}
```