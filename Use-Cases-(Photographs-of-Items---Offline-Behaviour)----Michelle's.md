#####US06.01.01 - As a claimant, I want to optionally attach photographs of items to the item. Photos are optional for items.
| Title                 | UCX|
|:----------------------|:---|
| Primary Actor         |TEXT|
| Goal                  |TEXT|
| Trigger               |TEXT|
| Precondition          |TEXT|
| Postcondition         |TEXT|
| Main Success Scenario |TEXT|
| Exceptions            |TEXT|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|

#US06.02.01 - As an owner, I want to view any attached photograph for an item.
| Title                 | UCX|
|:----------------------|:---|
| Primary Actor         |TEXT|
| Goal                  |TEXT|
| Trigger               |TEXT|
| Precondition          |TEXT|
| Postcondition         |TEXT|
| Main Success Scenario |TEXT|
| Exceptions            |TEXT|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|

#### US06.03.01 - As an owner, I want to delete any attached photograph receipt on an item, so that unclear images can be re-taken.
| Title                 | UCX|
|:----------------------|:---|
| Primary Actor         |TEXT|
| Goal                  |TEXT|
| Trigger               |TEXT|
| Precondition          |TEXT|
| Postcondition         |TEXT|
| Main Success Scenario |TEXT|
| Exceptions            |TEXT|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|

####US06.04.01 - As a sysadmin, I want each receipt image file to be under 65536 bytes in size.
| Title                 | Add an Item|
|:----------------------|:---|
| Primary Actor         | Owner |
| Goal                  | Add an item to the owner's inventory with:<br><ul><li>Name</li><li>Quantity</li><li>Quality</li><li>Category</li><li>Private/public status</li><li>comments</li></ul>|
| Trigger               | Owner presses add button in the inventory browse UI |
| Precondition          | User has been created and does not have particular item |
| Postcondition         | User now has the item they have added in their inventory |
| Main Success Scenario |<ol><li>ElasticSearch server has a record of the item in inventory</li><li>Friends of owner can also see the item if it is not private</li></ol>|
| Exceptions            |<ul><li>Issue with server</li><li>Not all required fields are filled out</li><li>Any invalid input</li></ul>|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|

#### US09.01.01 As an owner, I want to make inventory items while offline, and push application and expense information online once I get connectivity.
| Title                 | UCX|
|:----------------------|:---|
| Primary Actor         |TEXT|
| Goal                  |TEXT|
| Trigger               |TEXT|
| Precondition          |TEXT|
| Postcondition         |TEXT|
| Main Success Scenario |TEXT|
| Exceptions            |TEXT|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|