#TODO numbering
#####US02.05.01 - As an owner or borrower, I will be able to view the profile of anyone I know of including friends.
| Title                 | UC2.05.01.01 View Profile of a User|
|:----------------------|:---|
| Primary Actor         |Owner|
| Goal                  |View another User's profile|
| Trigger               |Search for a User|
| Precondition          |User exists on server|
| Postcondition         |Owner sees User's profile|
| Main Success Scenario |Owner sees User's profile|
| Exceptions            |User does not exist|
| Includes              |TEXT|
| Extends               |TEXT|
| Tested By             |TEXT|

| Title                 | UC2.05.01.02 View Profile of a Friend|
|:----------------------|:---|
| Primary Actor         |Owner|
| Goal                  |View Friend's profile|
| Trigger               |Navigate to a Friend via the Friends List|
| Precondition          |User exists on server|
| Postcondition         |Owner sees User's profile|
| Main Success Scenario |Owner sees User's profile|
| Exceptions            |User does not exist|
| Includes              |UC2.05.01.01|
| Extends               |TEXT|
| Tested By             |TEXT|