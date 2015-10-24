DEPRECATED: Please see the updated [UML](https://github.com/CMPUT301F15T03/301p/blob/master/docs/uml/trading.pdf).

Agenda: Review the UML/trading.pdf (as on Oct 19) to discuss possible improvements and additions

Design choices made:

* Negotiation:
    * A 'Negotiation' object (previously, 'Trade') corresponds to a single negotiation for a trade. 
    * It has a simple enum state: invalidated, created, offered, accepted, declined, or cancelled.
    * So a trade is just a linked list of Negotiation objects, with each node containing a reference to the previous Negotiation. The tail in this trade chain corresponds to the latest state of this trade process.
    * A Negotiation isClosed iff it's (accepted || cancelled || declined). It isOpen iff it's offered. If the state is created, then the negotiation is queued for offering. A Negotiation object should only ever be in created state if the user was offline when creating it, and it has been queued for offering.
    * If the Negotiation is closed at any stage, it can't be re-opened. That logically implies that a new Negotiation object needs to be created as the tail in the Trade chain.
    * A Negotiation object can be created on a collection of Items. The Negotiation should add itself to the Item's negotiators' collection.
    * A Negotiation can only be initiated on an item if the item's isTraded == false.
    * If a negotiation is completed, it should set the items' isTraded = true.
    * The Negotiation is an observer of the observable Item. So if an item is now traded, it should receive a notification that the Item is gone. That should set the notification to the state 'invalidated'. This should later be checked by the view for showing a pop-up (or something..).
   * When the negotiation (observable) is accepted, it will notify the observer (Trade) for its completion.
   * A Negotiation object uses a DataProvider (interface, see other wiki page) for creating itself using a GUID.


* Trade:
    * A Trade is the wrapper linked-list that contains the Negotiation objects. It observes the tail negotiation, and exposes out the entire chain of negotiations on demand (using Negotiation constructor)
    * It keeps a reference to the tail of a negotiation chain. On demand, it traverses the entire chain and provides the entire negotiation history by creating Negotiation objects using their GUIDs.
    * When the tail notifies the Trade of its acceptance (see Negotiation above), it will use a NotificationManager for sending the notifications.