**Use Case:** Owner add an item to inventory    
**Use Case Name:** addItem   
**Primary Actor:** Owner  
**Goal:** Owner can add an item to their inventory    
**Trigger:** Owner chooses the Add Item option     
**Precondition:** Owner is logged in   
**Postcondition:** On success the item is added to inventory    
**Notes**:     
-OS1   
-OS4   
-OS7   
-OS8  
-OS24  
-OS25     
-SS1   
 
_**Basic Flow:**_     
       1. Owner choose Add Item option    
       2. System prompts the owner for name, author, quantity, quality, category, share preferences, and comments of the item     
       3. Owner Add the item    
       4. System stores the item on the server   
       5. Owner may add photograph of added item    
       6. System store photograph of item onto server     
       7. System directs owner to inventory page     
_**Exceptions:**_    
3.0: Text missing or invalid in one or more text field of name,author, quantity and comments   
    -3.1: System notifies the owner to fill out missing text fields or change input       
    -3.2: If correct, owner continues to step 4   
4.0: Owner does not have connection to the server   
    -4.1: System notifies owner that the item will be added when server connection is restored     
    -4.2: System stores the item on the local system   
    -4.3: System continues to step 5    
5.0: Owner uploads a non-photograph file   
-5.1: System notifies owner that file is not correct    
-5.2: Owner upload a correct file   
-5.3: continue to step 6   
5.0.1: Owner uploads a photo that is too large(>65536 bytes)   
-5.0.2: System notifies owner that the photo is too big   
-5.0.2: Owner upload a photo under 65536 bytes   
-5.0.3: continue to step 6   
6.0: Owner does not have connection to the server   
    -6.1: System notifies owner that the item will be added when server connection is restored     
    -6.2: System stores the item on the local system   
    -6.3: System continues to step 7  


_**Test:**_  

```
FILE 1 
public BookListTest extends ActivityinstrumentationTestCase {  
    //This class test the methods (here AddItem) of account.bookList
    //Assuming there is a class Book
  

    //The Items are in BookList (ArrayList<Book>)  
    //(much like TweetList is an ArrayList<Tweet>)   
    //There are many methods in BookList (ie. addItem, delete, hasItem, etc)   
    //But we only want to test AddItem  here, so other methods not included

    public void testAddItem(){

    //Need to create an account first to have an inventory to add to  
    Account testAccount = new Account("patricia", "patricia@gmail.com", "St.Albert");  
    testAccount.signup();  
    assertTrue(accounts.contains(testAccount)); 

        Book book = new Book("Eragon", "Christopher Paolini", 1, "Fantasy", 4, 0, 1, testphoto);
        books.add(book);  
        assertTrue(testAccount.books.hasItem(book));  
        
    } 

//tests to see that fields are correct when making a new item:
public void testsetTitle(){
Book book = new book("Eragon", "Christopher Paolini", 1, "Fantasy", 4, 0, 1, testphoto);
try{book.setTitle("");
} catch (InvalidArgumentException e){
showmessage("Book must have a title");
assertFalse(book.getTitle()=="");
      }
}  
    public void testsetAuthor(){
Book book = new book("Eragon", "Christopher Paolini", 1, "Fantasy", 4, 0, 1, testphoto);
try{book.setAuthor("");
} catch (InvalidArgumentException e){
showmessage("Book must have an author");
assertFalse(book.getAuthor()=="");
      }
}  
    public void testsetQuantity(){
Book book = new book("Eragon", "Christopher Paolini", 1, "Fantasy", 4, 0, 1, testphoto);
try{book.setQuantity(0); //should not accept quantities <1
} catch (InvalidArgumentException e){
showmessage("Book must have a valid quantity");
assertFalse(book.getQuantity()==0);
      }
}  
    public void testsetCategory(){
Book book = new book("Eragon", "Christopher Paolini", 1, "Fantasy", 4, 0, 1, testphoto);
try{book.setCategory("");
} catch (InvalidArgumentException e){
showmessage("Book must have a category");
assertFalse(book.getCategory()=="");
      }
}  
    public void testsetQuality(){
Book book = new book("Eragon", "Christopher Paolini", 1, "Fantasy", 4, 0, 1, testphoto);
try{book.setQuality("-1"); //should not allow qualities <0
} catch (InvalidArgumentException e){
showmessage("Book must have a valid quality");
assertFalse(book.getQuality()=="-1");
      }
}  
    public void testsetPrivate(){
Book book = new book("Eragon", "Christopher Paolini", 1, "Fantasy", 4, 0, 1, testphoto);
try{book.setPrivate(""); //user must pick one
} catch (InvalidArgumentException e){
showmessage("Book must have a privacy setting");
assertFalse(book.getPrivate()=="");
      }
} 
    public void testsetComments(){
Book book = new book("Eragon", "Christopher Paolini", 1, "Fantasy", 4, 0, 1, testphoto);
try{book.setComments(""); //cant be blank
} catch (InvalidArgumentException e){
showmessage("Book must have a comment");
assertFalse(book.getComment()=="");
      }
}   
```

BookList is composed of objects <Book>. The following are attributes and methods in the BookList class.  

```
public class BookList {  
    private ArrayList<Book> books = new ArrayList<Book>();  
     

    pubic void add(Book book){...}  
    pubic void delete(Book book){...}  
    pubic void hasBook(Book book){...}  
    pubic void getBook(){...}  
  
```

BookList is composed of objects <Book>. The following are attributes and methods in the Book class.  

```
public abstract class Book extends Object{  
    private String title;  
    private String author;   
    private int quantity;  
    private String category;  
    private int quality;   
    private boolean private;  
    private String comments; 
    private Bitmap photo; 
    
    public Book()  throws InvalidArgumentException{  
        this.setTitle();  
        this.setAuthor();  
        this.setQuantity();  
        this.setCategory();  
        this.setQuality();  
        this.setPrivate();  
        this.setComments();   
        this.setPhoto();
    }

    //The input for these methods comes from findbyView(R.id.__) code in {...}
    public void setTitle() throws InvalidArgumentException{...}  
    public void setAuthor() throws InvalidArgumentException{...}  
    public void setQuantity() throws InvalidArgumentException{...}  
    public void setCategory() throws InvalidArgumentException{...}  
    public void setQuality() throws InvalidArgumentException{...}  
    public void setPrivate() throws InvalidArgumentException{...} 
    public void setComments() throws InvalidArgumentException{...}   
    public void setPhoto() throws InvalidArgumentException{...}   
```
