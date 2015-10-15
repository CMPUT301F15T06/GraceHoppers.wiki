**Use Case**: Check Network Connection  
**Use Case Name**: isConnected   
**Primary Actor**: System   
**Goal**: Find out whether or not the device is connected to the network   
**Trigger**: Called when owner performs fundamental actions   
**Precondition**: Owner has opened the app   
**Postcondition**: System notifies the owner if they are not connected   
**Notes**:   
-OS24  
-BS12  

_**Basic Flow**_:  
1. User Performs a task that prompts the app to check its connection.
2. System checks the network connection.
3. System notifies owner whether or not the app has lost connection to the network.  
  

_**Exceptions**_:      
3.0 - If the connection has been lost, don't allow the user to make changes that affect others (i.e accept/make trades, accept/send friend requests)
3.1 User can still edit their own items and profile.

_**Test**_  
1. Check to see if the device is connected to the network or not.

```
import android.test.ActivityInstrumentationTestCase2;

public class IsConnectedTest extends ActivityInstrumentationTestCase2{

@Override
    public IsConnectedTest(){
        super(IsConnected.class);
    }

public void testCheckConnectivity(){
        MockNetWorkManager mockNetWorkManager = new MockNetworkManager();
        try{mockNetWorkManager.checkConnectivity();
        }
        catch(NetWorkNotAvailableException x){
            showMessage("network unavailable");

        }
      }
}
```

