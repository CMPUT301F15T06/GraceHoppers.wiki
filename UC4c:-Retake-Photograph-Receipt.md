**Use Case**: Owner deletes attached photograph receipt and re-takes another image.   
**Use Case Name**: retakeReceipt   
**Primary Actor**: Owner   
**Goal**:  Owner can delete any attached photograph receipt on an item, so that unclear images can be re-taken.   
**Trigger**: Owner chooses "re-take photograph" option below photograph receipt of this item    
**Precondition**:   
1. Owner has uploaded at least one photograph receipt for this item in trade history   
2. Owner knows the path of photograph receipt that he wants to retake     
**Postcondition**:   
On success the choosed photograph receipt is deleted and replaced by another photograph    
**Notes**:   
-OS23   
  
_**Basic Flow**_:   
1. Owner finds this photograph receipt for item in trade request (in trade history) and chooses "Retake Photograph" option     
2. System prompts owner to enter complete path of the re-taked photograph file in his device  
3. Owner enters correct path of photograph receipt that he wants to retake       
4. System deletes former photograph receipt for item and uploads new photograph onto server    
5. System directs owner to trade request page that containing this photograph         

_**Exception**_:   
3.0.0 The path of photograph that owner enters does not exists    
   -3.0.1: System notifies owner that "the path of photograph does not exist"  
   -3.0.2: System prompts owner to re-enter path of photograph  
   -3.0.3: System continues to check whether the path of photograph exists  
   -3.0.4: If the path exists, continue to step 4  

3.1.0 The file that owner wants to upload is not photograph file    
   -3.1.1: System notifies owner that "you should upload a photograph file"    
   -3.1.2: System prompts owner to re-enter path of photograph       
   -3.1.3: System continues to check whether the file is photograph    
   -3.1.4: If the file is photograph file, continue to step 4  
 
4.0 Owner does not have connection to the server    
  -4.1:System notifies owner that the photograph receipt will be updated when server connection is restored     
  -4.2:System deletes former photograph receipt for item and uploads new photograph onto the local system     
  -4.3:System continues to step 5   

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
// if there was no photo receipt, then the replace returns an invalid boolean
public void testNoPhotoRecipt(){  
    Book bookB = new Book();  
    bookB.setTitle("BBBB");
    RetakePhotoReceipt retakeNoReceipt = new RetakePhoto();
    Bitmap aReceipt = new Bitmap(1);

    retakeNoReceipt("BBBB",0, aReceipt);
    assertTrue(invalid);
}
```   


