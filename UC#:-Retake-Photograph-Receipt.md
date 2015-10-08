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