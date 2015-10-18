
#Glossary

Define any special terminology in the application domain (i.e., not programming terms). Provide a list of useful informational references or links to related or competitive products.

| Term                         | Definition | Reference |
|:-----------------------------|:-----------|:----------|
| System                       |The software system, including the client and server||
| User                         |Someone who uses the app||
| Profile                      |Every User has a Profile, which is a browseable representation of that User. the Profile contains certain information about the User. Profiles can be viewed by other users.||
| Friend                       |Another User, that has a mutual relationship with the current User||
| Friends list                 |A list which contains any given User's Friends||
| Borrower                     |A User that has borrowed an item from another User||
| Owner                        |A User that has leant an item to another User||
| Username                     |A textual String that uniquely identifies a User||
| Offline                      |No network connectivity||
| Mutable user profile field   |A user profile field that can be edited by the user any number of times. Examples: Name, phone number, address (tentative).||
| Immutable user profile field |A user profile field that is only set when creating the new user, and stays the same thereafter. The user can not then edit it. Examples: unique user ID (tentative).||
| Inventory                    |A collection of items owned by a User ||
| Item                         |An object owned by a User ||
| Item Quantity                |The number of things the item contains, ie) cannon lens x 50 could be one item||
| Item Quality                 |One of ten distinct qualities for an item, this indicate the items condition state; pristine, good, moderately used, would all be examples of an item's quality ||
| Item Category                | The type of <Thing> that the item is, for photography a valid category would be lenses, or flash for example. This should be a generic identifier for the type of photography equipment the item represents that should blur the line between photography equipment and its unique identifier or name ||
| Item private/public status   | If an item is private then it should only be in the viewable scope of the owner who has it in thier inventory. If an item is public then the item can be viewed by both the Owner and friends of the owner ||
| Item Comments                | Blocks of text that can be edited by the owner and viewed by the user that can help to convery further details about the item ||
| ElasticSearch Server         | This is the webserver external to our application that will be used for persistance of data, Applications will poll this server for updates to their local data ||
| Browse                       | "to look over or through an aggregate of things casually especially in search of something of interest" - Meriam Webster; in the context of our application this is meant to be a verb used in relation to the item inventory. A user can browse the inventory of a friend ||
| Application                  | The package the trading program will be presented under, contains all core libraries and interfaces. For our application, the package will be in the form of an android apk ||
| Invalid Value                | A value for an item attribute that does not conform to the guidelines of the application, an invalid category choide for example ||
| Edit item                    | The ability for the owner to go back to an item and change its non-final attributes such as category, and condition ||
| Remove item                  | To delete the reference of an item from a user's inventory ||
| Item active/inactive state   | if an item is listed as inactive this means the item has been delisted or removed from the user's inventory; active indicates that the item is still in the users inventory and is still active in any pending trades ||
| ListView                     | a data structure that references a view element in the Android sdk ||
| Trade                        | An offer to exchange items between a Borrower and an Owner||
| Counter Trade                | A trade offer made in response to another trade||
| Counter Offer                | See "Counter Trade" ||
| Closed (Trade)               | A trade which is no longer available to Accept or Decline||
| Open (Trade)                 | A trade which is currently available and can be Accepted or Declined||
| Local/Local Storage          | Phone's internal persistant storage||
| Filter                       | A label or string provided to refine a search ||
| Textual Query                | A word or string provided to a filter in the refinement of a search  ||
| Cache                        | A local storage of non-local data. ||
  
--- 

# References
- [Kijiji](http://www.kijiji.ca/)
- [Ebay](http://www.ebay.ca/)
- [PopPhoto](http://www.popphoto.com/gear)