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

1.0 User is on the screen of friends' publicly listed items (assume user has successfully navigated here)

2.0 The user uses a search bar located on the friends' publicly listed items screen to begin typing a query

2.1. The user may be searching for a textual query after they have chosen a category (ie, they are searching within a category). This narrows the search within the category.

3.0 The server is prompted to return a certain size of list of the specific textual query items for displaying to the user, found by matching either name or item description

4.0 The screen changes to a scrollable list of the textual query items listed by their owners (the user's friends)

5.0 The user can browse the textual query items as they appear (listed newest at the top of the screen and oldest at the bottom)

6.0 As the user scrolls, the list will update with more items as the server returns more when the user nears the end of the scrollable list

**Exceptions:**

1.0 User has no friends

-A mock item will appear in the list of items to tell the user that they have no friends yet and to add someone to view potential trades

3.0 No connection to the server upon sending textual query to search for matching items

-A popup will appear to inform the user that internet access is required to search the server and to try again when connectivity is restored

4.0 No items found for the textual query

-If no items match the query, display in list results that no items matching the textual query were found

6.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the user

**Extends:**

UC6: Browsing Public Items Listed by Friends, and (depending) UC6a: Searching Friends' Public Items by Category

**Tests:**