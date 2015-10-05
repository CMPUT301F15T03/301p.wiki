#####US06.01.01 - As a claimant, I want to optionally attach photographs of items to the item. Photos are optional for items.
| Title                 | UCX|
|:----------------------|:---|
| Primary Actor         |Claimant|
| Goal                  |Optionally attach photographs of items to an item.|
| Trigger               |TEXT|
| Precondition          |TEXT|
| Postcondition         |TEXT|
| Main Success Scenario |TEXT|
| Exceptions            |TEXT|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|

####US06.02.01 - As an owner, I want to view any attached photograph for an item.
| Title                 | UCX|
|:----------------------|:---|
| Primary Actor         |Owner|
| Goal                  |View any attached photograph for an item.|
| Trigger               |Owner clicks an item from their own inventory or a friend's inventory view.|
| Precondition          |Item exists and the photograph is attached to the item.|
| Postcondition         |Owner has the photograph of the item in view.|
| Main Success Scenario |TEXT|
| Exceptions            |* Photograph is not attached to the item. * Problems with retrieving the photograph from file.|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|

#### US06.03.01 - As an owner, I want to delete any attached photograph receipt on an item, so that unclear images can be re-taken.
| Title                 | UCX|
|:----------------------|:---|
| Primary Actor         |Owner|
| Goal                  |Delete attached photograph on an item.|
| Trigger               |Owner presses delete button in UI for the item view|
| Precondition          |Photograph exists and is attached to the item|
| Postcondition         |Photograph is no longer attached to the item and is deleted.|
| Main Success Scenario |Photograph is deleted and can no longer be accessed when viewing the item details.|
| Exceptions            |TEXT|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|

####US06.04.01 - As a sysadmin, I want each receipt image file to be under 65536 bytes in size.
| Title                 | UCX|
|:----------------------|:---|
| Primary Actor         |Sysadmin|
| Goal                  |A receipt image file is under 65536 bytes in size.|
| Trigger               |TEXT|
| Precondition          |TEXT|
| Postcondition         |TEXT|
| Main Success Scenario |TEXT|
| Exceptions            |TEXT|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|

#### US09.01.01 As an owner, I want to make inventory items while offline, and push application and expense information online once I get connectivity.
| Title                 | UCX|
|:----------------------|:---|
| Primary Actor         |OWner|
| Goal                  |TEXT|
| Trigger               |TEXT|
| Precondition          |TEXT|
| Postcondition         |TEXT|
| Main Success Scenario |TEXT|
| Exceptions            |TEXT|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|