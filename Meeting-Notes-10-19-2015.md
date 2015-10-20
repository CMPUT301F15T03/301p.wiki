# Attendance
- Michelle
- Quentin
- Ross
- John
- Kyle
- Udey
- Josh

# Status
### John
- part 2 stuff, started on UML for friends and profiles for p3
- next time: finish uml completely
- blocking: nothing except uml feedback

### Kyle
- test cases, finished use cases
- start uml
- no blockers

### Ross
- p2 feedback, minor changes to trading test cases, precondition, uml for trading, first draft
- no blockers

### Udey
- first draft review, wrote wiki doc containing state machine for trade 
- convert to uml, conceptualize how data retrieval will work and wrapped around cache mechanism for all models to use,
**TO DO: LOOK UP STATE DESIGN PATTERN IN LECTURES

### Quentin
- revision of feedback
- started uml for inventory items portion, finish second revision
- no blocks

### Michelle
- addressed feedback from p2
- started uml for photos
- blocked with two midterms

# Critique for UML
### Friends
- need View's notify() function
- haven't implemented Observer pattern
- need multiplicities
- looks like ok MVC
- get diamonds on both sides of the class => use a straight line to depict this!!
- a straight line is two white diamonds on both sides of the class
- Hindle said it was different? straight line is an arbitrary relationship between classes. i.e. A "goes well" with B.
- Josh says standard is straight line as double association.
- CLARIFY THIS ^

### Inventory
- views not associated with models
- can a view have more than one model? it shouldn't but sometimes it is convenient, so Josh won't be upset about it but try to avoid it. views should display some model instance. so have nested views instead. main view with separate child views that display different model. view is born, attached to a specific model and that's all it displays.
- no getters or setters. only put the attributes that have getters and setters (?) don't have to put any private anythings (i.e. +/-). just show how classes talk to each other.

### Design: Trade and Negotiation
- look up the state design pattern. basically make a class for every state in the state machine. have methods for every transition. returns the next state, or basically one object will replace itself with another object of the same class.
- ensures that you don't run into any weird inconsistencies. for all the things that can affect it, have an interface and have all states implement the interface so you don't forget corner cases (you have to implement the required methods).

### Other
- Every model should have a data provider. Is this a good idea? Yes. Clump models together and serialize them all at once. break it up into a sane fashion. Clump together all details of an item and just store that item in ElasticSearch. This is what JSON is for!
- Photos - stored with item in ElasticSearch. Get JSON to convert it into something reasonable. GSON gets raw jpeg data and convert it.
- When item has been accepted in a trade: Should all trades be cancelled involving that item? Yep? Ask Hindle or 
- Negotiations: tradeable item has isTraded() method. Item stays in inventory, but user has to manually delete the item after trade has been closed. See Udey's writeup for more details. 
- No dangling views! Has to be associated with something. Classes have to be associated with something.