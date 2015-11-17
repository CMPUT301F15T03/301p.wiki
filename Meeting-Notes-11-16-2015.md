###Attendance
- everyone

###Updates
- Kyle
- Worked on: Models, initialize user, Observer pattern between everything, UML, tests, everything!!!
- Going to work on: use cases for option we're NOT doing, use cases for new user stories
- Blockers: none

- Udey
- Worked on: Finished cache data manager for offline access updated uml, javadocs, test cases, QDM implemented and ready to use. 
- This week: talk to team because back end is done. work on queries for second option (statistically getting top traders, etc)
- Blockers: nothing.

- Quentin
- Worked on: Inventory and Browsables, tests, javadocs.
- This week: Filters on browsables and inventory (public/private items, etc). Photos on items, serializing and auto-resizing.
- Blockers: nothing

- John
- Worked on: Everything for Friends, FriendsList, User, UserProfile, tests for all their associated use cases. Wrote use cases for Option 1. UML multiplicities and fixed PDF and PNG. Consistent way of setup/teardown test cases for all.
- This week: Working on whichever option (2?), implementing data manager functionality for this option. Teamwork!
- Blockers: nothing, out of time two days this week

- Ross
- Worked on: Implementation and uml and javadocs for Trading. Offering trades, no editing trades, trade history shows up. Unit and UI tests for trading
- This week: Implementing rest of trading stuff, with Top Traders. Trade tile view. Editing trade while proposing it. Counter trades.
- Blockers: none.

- Michelle
- Worked on: Items, editing and adding items: javadocs, uml, etc.
- This week: Photos and cloning items.
- Blockers: none

### Notes
- Advice from Josh: Don't do GPS. Why? Finding distance between things.
- Might not be that hard: can do inaccurate distances.

- We'll probably do Option 2: Top traders and cloning items. Seems to be easier.

#### Photos
- Android can give you JPEG files base 64 encode them and GSON will do the rest.
- Enforcing sizes? Decrease to half resolution until it's below file size requirement. Might look like crap? Maybe not. 
- Photo will store a base64. Getters and setters will do the "magic". Getter -> Gets base 64 and converts to jpeg / Android photo. Setter takes a path and encodes to base 64.

#### Feedback
- JAVADOCS: Provide examples for setters and getters. EX. setName - what kind of name? first, last, etc. So list examples for Javadocs. 
- P5 is worth a lot! 
- Anything easily extracted from Java code should not be in Javadoc.

- Threading Issues: Sorted out for write and delete operations for QDM (can run it directly in UI Thread)

- ONE Easy point: YouTube video. Make it fun, not difficult.