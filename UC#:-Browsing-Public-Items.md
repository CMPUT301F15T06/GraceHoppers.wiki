**Use Case:**
Users browse the items owners have put up for trade publicly

**Use Case Name:**
browsePublic

**Primary Actor:**
User

**Goal:**
User can browse public items to find something he/she wants to trade for

**Trigger:**
User taps a tab to view public items

**Precondition:**
User must be logged in to browse

User must have connection to the server

User wants to browse from newest to oldest without particularity over category/textual query

**Postcondition:**
On success, a user can browse all publicly posted items to potentially trade with

**Notes:**
**OS14:** Any of my publicly shared items will be browseable / searchable by my friends

**BS3:** I want to search the inventories of my friends.

**BS4:** I want to search/browse the inventories of my friends by category.

**BS5:** I want to search/browse the inventories of my friends by textual query..

**Basic Flow:**
1. User taps a tab on the screen to initiate viewing of the publicly listed items

2. The server is prompted to return a certain size of list of publicly listed items for displaying to the user

3. The screen changes to a scrollable list of public items listed by their owners

4. The user can browse public items as they appear (listed newest at the top of the screen and oldest at the bottom)

5. As the user scrolls, the list will update with more items as the server returns more when the user nears the end of the scrollable list

**Exceptions:**
2.1 No connection to the server at entry(offline activity)

-A popup will appear to inform the user that internet access is required to search the server and to try again when connectivity is restored

3. No publicly listed items

-If no items currently up for trade publicly, in list area have a mock listing asking the user if they would like to put an item up for trade

5. List is short; ie, not enough items to continue updating the scroll or to fill first list return from the server

-Display what is returned, at the end have a mock list entry that indicates the end of the entries to the user

**Test:**