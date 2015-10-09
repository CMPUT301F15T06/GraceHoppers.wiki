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
public BookListTest extends ActivityinstrumentationTestCase implements MyObserver{  
    //This class test the methods (here AddItem) of account.bookList
    //Assuming there is a class Book

    //Need to create an account first to have an inventory to add to  
    Account testAccount = new Account();  
    testAccount.setUsername("patricia");  
    testAccount.setEmail("patricia@gmail.com");  
    testAccount.setCity("St.Albert");  
    testAccount.signup();  
    assertTrue(accounts.contains(testAccount));   

    //The Items are in BookList (ArrayList<Book>)  
    //(much like TweetList is an ArrayList<Tweet>)   
    //There are many methods in BookList (ie. addItem, delete, hasItem, etc)   
    //But we only want to test AddItem  here, so other methods not included
    public void testAddItem(Book book){
        books.add(book);  
        assertTrue(books.hasItem(book));  
        notifyObservers();  
    } 
```

BookList is composed of objects <Book>. The following are attributes and methods in the BookList class.  

```
public class BookList implements MyObservable {  
    private ArrayList<Book> books = new ArrayList<Book>();  
    private ArrayList<MyObserver> books = new ArrayList<MyObserver>();  

    pubic void add(Book book){...}  
    pubic void delete(Book book){...}  
    pubic void hasBook(Book book){...}  
    pubic void getBook(){...}  
    pubic void addOberver(MyObserver observer){...}  
    pubic void notifyObservers(){...}   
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
