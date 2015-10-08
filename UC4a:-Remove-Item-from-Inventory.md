**Use Case**: owner removes an item from item inventory     
**Use Case Name**: removeItem      
**Primary Actor**: Owner  
**Goal**: Owner can remove an item from his inventory   
**Trigger**: Owner chooses the "Remove Item" option      
**Precondition**: Owner is logged in and has at least one item in his inventory     
**Postcondition**: On success the item is removed from owner's item inventory         
**Notes**:   
-OS1   
-OS6   
  
_**Basic Flow**_:   
1. Owner finds this item in his item inventory and selects "Info"      
2. System loads data from local server and lists info of this item     
3. Owner selects "Remove Item" under info of this item    
5. System removes this item from owner's item inventory on server       
6. System directs owner to item inventory page           
_**Exception**_:       
5.0 Owner does not have connection to the server   
  -5.1:System notifies owner that the item will be removed when server connection is restored   
  -5.2:System removes the item from user's item inventory on the local system   
  -5.3:System continues to step 6   

_**Test**_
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
    //But we only want to test deleteItem  here, so other methods not included
    public void testDeleteItem(Book book){
        books.delete(book);  
        assertFalse(books.hasItem(book));  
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
    
    public Book(){  
        this.setTitle();  
        this.setAuthor();  
        this.setQuantity();  
        this.setCategory();  
        this.setQuality();  
        this.setPrivate();  
        this.setComments();   
    }

    //The input for these methods comes from findbyView(R.id.__) code in {...}
    public void setTitle(){...}  
    public void setAuthor(){...}  
    public void setQuantity(){...}  
    public void setCategory(){...}  
    public void setQuality(){...}  
    public void setPrivate(){...} 
    public void setComments(){...}   
```
