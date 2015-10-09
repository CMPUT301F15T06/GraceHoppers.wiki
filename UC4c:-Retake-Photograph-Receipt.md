**Use Case**: Owner deletes attached photograph receipt and re-takes another image.   
**Use Case Name**: retakeReceipt   
**Primary Actor**: Owner   
**Goal**:  Owner can delete any attached photograph receipt on an item, so that unclear images can be re-taken.   
**Trigger**: Owner chooses "re-take photograph" option below photograph receipt of this item    
**Precondition**:   
1. Owner has uploaded at least one photograph receipt for this item     
2. Owner knows the path of photograph receipt that he wants to retake     
**Postcondition**:   
On success the chosen photograph receipt is deleted and is replaced by another photograph    
**Notes**:   
-OS23   
  
_**Basic Flow**_:   
1. Owner finds this photograph receipt for item and chooses "Retake Photograph" option     
2. System gets camera to re-take photo    
3. Owner retakes photo     
4. System shows owner preview of photo     
5. Owner approves of retaken photo      
6. System deletes former photograph receipt for item and uploads new photograph onto server    
7. System directs owner to page that contains this photograph         

_**Exception**_:   
6.0 Owner does not have connection to the server    
  -6.1:System notifies owner that the photograph receipt will be updated when server connection is restored     
  -6.2:System deletes former photograph receipt for item and uploads new photograph onto the local system     
  -6.3:System continues to step 5   

_**Test**_

```
public testRetakePhoto extends ActivityInstrumentationTestCase{  

//this test checks if the RetakePhoto class updates the according photo to the retaken photo  

//this function checks if you get the new photos instead of the old one
public void testNewPhotoRecipt(){  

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

    RetakePhotoReceipt retakeNewReceipt = new RetakePhoto();

    Book bookA = new Book();  
    bookA.setTitle("AAAA");
    Bitmap oldPhoto = new Bitmap(1);  //when the photo list is empty, add an old photo to bookA  

    bookA.addPhotoToList(oldPhoto);
    retakeNewReceipt.replaceOldPhoto("AAAA", 0, encImage);  //it takes in the book tile, image index and new encoded photo receipt and replace it with the new one  

    datamodel.save(bookA);  

    assertFalse(bookA.getPhotoList().get(0) == oldPhoto);  
    assertTrue(bookA.getPhotoList().get(0) == encImage);  
    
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