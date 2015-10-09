**Use Case**: view any attached photograph for an item

**Use Case Name**: viewPhoto  

**Primary Actor**: owner and borrower  

**Goal**: Allow the users to view photos of any items that he/she is allowed to see   

**Trigger**: User chooses views the item description   

**Precondition**: User has logged in and the user has the right to view the item

**Postcondition**: On success, the photos are displayed at the end of the inventory description   

**Notes**:  
-OS22  
-BS14

_**Basic Flow**_:  
1.User chooses to view the item description     
2.Systems request data from server including the photos   
3.System attaches the photos to the end of the description if automatic download photo is enabled  
3a.User chooses to manually download the photo is automatic download is disabled   
4.System directs the owner to the item description page  

_**Exceptions**_:  
2.0 Owner does not have connection to the server  
-2.1 System requests item data from local server instead   
-2.2 System continues to step 3    
3.0 The photo does not exist  
-3.1 System notifies the user that there is no photo for the item at the end of the description  
-3.2 System returns the description without photo   
-3.3 System continues to step 4
 

Test:

```
public ViewPhotoTest extends ActivityInstrumentationTestCase{  

//this test checks if the ViewPhoto class returns the right photo  

//this function checks if you can view the photos added into the item attributes
public void checkPhoto(){  

     DataModel datamodel = new DataModel();   
     String filepath = "/sdcard/temp.png";  
     File imagefile = new File(filepath); 
 
     FileInputStream fis = null;  
     try {  
         fis = new FileInputStream(imagefile);
         } catch (FileNotFoundException e) {  
         e.printStackTrace();  
     }  

    //Reference: http://stackoverflow.com/questions/8710515/reading-an-image-file-into-bitmap-from-sdcard-why-am-i-getting-a-nullpointerexc   
    Bitmap bm = BitmapFactory.decodeStream(fis);  
    ByteArrayOutputStream baos = new ByteArrayOutputStream(); 
    bm.compress(Bitmap.CompressFormat.JPEG, 100 , baos);    
    byte[] b = baos.toByteArray();   
    encImage = Base64.encodeToString(b, Base64.DEFAULT);  

    Book bookA = new Book();  
    bookA.addPhotoToList(encImage);  
    datamodel.save(bookA);  

    ViewPhoto viewPhotoA = new ViewPhoto();  
    viewPhotoA.retrievePhotoByID(bookA.getID());  
    assertTrue(viewPhotoA.getImageList().get(0) == bookA.getPhotoList().get(0));  
    
}  
 
```   

```   
//test for getting an item without photos  
public void testNotExist(){  

     Book bookB = new Book();  
     datamodel.save(bookB);  

     ViewPhoto viewNoPhotoItem = new ViewPhoto();  
     viewNoPhotoItem.retrievePhotoByID(bookB.getID());  //or by title
     assertTrue(viewNoPhotoItem.getImageList().size() == 0);  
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