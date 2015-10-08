**Use Case:**

Users can  navigate to their friends' pages and search their publicly listed items up for trade by textual query, matching to either the item name or description

**Use Case Name:**

browseFriendByTextualQuery

**Primary Actor:**

User

**Goal:**

User can browse a specific friends' public items by matching textual query to find something he/she wants to trade for

**Trigger:**

User enters a search when on a friends' items page

**Precondition:**

User must be logged in to browse

User must have at least one friend

User must be looking at a friends' list of items

User must have connection to the server

User wants to browse a friend's items by a textual query

**Postcondition:**

On success, a user can browse a specific friends' items matching the searched textual query to potentially trade with

**Notes:**

**OS14:** any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.

**BS5:** I want to search/browse the inventories of my friends by textual query..


**Basic Flow:**

1.0 User is on a friend's page of publicly listed items (assume user has successfully navigated here) and begins a search by typing what they are looking for

1.1. The user may be searching for a textual query after they have chosen a category (ie, they are searching within a category). This narrows the search within the category.

2.0 The system is prompted to return a certain size of list of items matching the query for displaying to the user

3.0 The user's screen changes to a scrollable list of the items matching the query which the user can browse a specific friends' items matching the query as they appear (listed newest at the top of the screen and oldest at the bottom)

4.0 The system will update with more items as the server returns more when the user nears the end of the scrollable list

**Exceptions:**

2.1 No connection to the server upon category selection

-A popup will appear to inform the user that internet access is required to search the server and to try again when connectivity is restored

2.2 The specific friend has no items matching the textual query

-If no public items are currently up for trade in chosen category by the specific friend, in list area have a mock listing telling the user there are no items listed in that category

4.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the user

**Extends:**

UC6: Browsing Public Items Listed By Friends, and (depending) UC6a: Searching Friends' Public Items by Category

**Tests:**