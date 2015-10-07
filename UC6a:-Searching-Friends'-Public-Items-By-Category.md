**Use Case:**

Users can search friends' publicly listed items by one of ten categories at a time

**Use Case Name:**

browsePublicByCategory

**Primary Actor:**

User

**Goal:**

User can browse friends' public items by a category to find something he/she wants to trade for

**Trigger:**

User picks from a list of the 10 categories

**Precondition:**

User must be logged in to browse

User must have at least one friend

User must have connection to the server

User wants to browse a particular category

**Postcondition:**

On success, a user can browse friends' items listed under the specific category picked to potentially trade with

**Notes:**

**OS14:** any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.

**BS4:** I want to search/browse the inventories of my friends by category.


**Basic Flow:**

1. User is on the screen of publicly listed items (assume user has successfully navigated here)

2. The user taps a small drop-down menu which expands so the user can read it

3. The user picks one category from the pre-listed ten available

4. The server is prompted to return a certain size of list of chosen category items for displaying to the user

5. The screen changes to a scrollable list of the chosen category's items listed by their owners

6. The user can browse friends' category items as they appear (listed newest at the top of the screen and oldest at the bottom)

7. As the user scrolls, the list will update with more items as the server returns more when the user nears the end of the scrollable list

**Exceptions:**

1.0 User has no friends

-A mock item will appear in the list of items to tell the user that they have no friends yet and to add someone to view potential trades

3.0 No connection to the server upon category selection

-A popup will appear to inform the user that internet access is required to search the server and to try again when connectivity is restored

4.0 Friends have no items listed in that category

-If no public items currently up for trade in chosen category by friends, in list area have a mock listing asking the user if they would like to put an item up for trade

6.0 List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the user

**Extends:**

UC6: Browsing Public Items Listed By Friends

**Tests:**