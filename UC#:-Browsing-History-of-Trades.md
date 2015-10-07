**Use Case:**

Users can browse the history of their trades involving themselves or go to another user's profile and browse their history of trades

**Use Case Name:**

browseTradeHistory

**Primary Actor:**

User

**Goal:**

User can browse all personal past trading history on their profile, or browse another user's trade history on their profile 

**Trigger:**

User taps a tab on their own profile or another user's to view the trading history

**Precondition:**

User must be logged in to browse history

User must have connection to the server

User wants to see the history of themselves or another user

**Postcondition:**

On success, a user will be able to browse the trading history of themselves/another user

**Notes:**

**OS20:** I can browse all past and current trades involving me.

**OS21:** I can browse all past and current trades involving me as either borrower or owner. I should look at my trades and trades offered to me.

**BS9:** I can browse all past and current trades involving me.

**Basic Flow:**

1. User is on their profile or someone else's profile

2. The user taps a tab to view history of trades

3. The server is prompted to return a certain size of list of history of the user's trades

4. The screen changes to a scrollable list of the history of the chosen user (themselves or someone else)

5. The user can browse the textual query items as they appear (listed newest at the top of the screen and oldest at the bottom)

6. As the user scrolls, the list will update with more items as the server returns more when the user nears the end of the scrollable list

**Exceptions:**

2.0 No past history of trades

-Display a mock entry stating that the user has not made any trades yet

3.0 No connection to the server upon sending textual query to search for matching items

-A popup will appear to inform the user that internet access is required to search the server and to try again when connectivity is restored

6.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the user

**Extends:**

UC6: Browsing Public Items

**Tests:**