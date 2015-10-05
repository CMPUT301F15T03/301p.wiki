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