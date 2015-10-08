**Use Case:**

Users can search friends' publicly listed items by textual query (ie, by item name or description)

**Use Case Name:**

browsePublicByTextualQuery

**Primary Actor:**

User

**Goal:**

User can browse friends' public items by a typed textual query to find something he/she wants to trade for

**Trigger:**

User uses a search bar located on the browse public listings screen and enters what they would like to search for

**Precondition:**

User must be logged in to browse

User must have at least one friend

User must have connection to the server

User wants to browse a specific textual query

**Postcondition:**

On success, a user can browse items listed under the query they searched to potentially trade with

**Notes:**

**OS14:** any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.

**BS4:** I want to search/browse the inventories of my friends by category.

**BS5:** I want to search/browse the inventories of my friends by textual query..

**Basic Flow:**

1.0 User is on the screen of friends' publicly listed items (assume user has successfully navigated here) and uses a search bar located on the friends' publicly listed items screen to begin typing a query

1.1. The user may be searching for a textual query after they have chosen a category (ie, they are searching within a category). This narrows the search within the category.

2.0 The system is prompted to return a certain size of list of the specific textual query items for displaying to the user, found by matching either name or item description

3.0 The user's screen changes to a scrollable list of the textual query items listed by their owners (the user's friends) which the user can browse as they appear (listed newest at the top of the screen and oldest at the bottom)

4.0 The system will update with more items as the user nears the end of the scrollable list

**Exceptions:**

1.0 User has no friends

-System notifies the user he does not have friends and to add friends to view potential trades  

2.0 No connection to the server upon sending textual query to search for matching items

-System informs user of connection status and to try again when connectivity is restored

3.0 No items found for the textual query

-If no items match the query, display in list results that no items matching the textual query were found

4.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-System display what is returned the end of the entries to the user   

**Extends:**

UC6: Browsing Public Items Listed by Friends, and (depending) UC6a: Searching Friends' Public Items by Category

**Tests:**