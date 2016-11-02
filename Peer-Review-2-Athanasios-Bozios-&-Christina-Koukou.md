# [Workshop 3 Athanasios Bozios & Christina Koukou](https://drive.google.com/open?id=0B9pGDnEMvJjGbkxCRnZrY3EzUVE)

## Try to compile/use the source code provided. Can you get it up and running? Is anything problematic?

The application runs and works as expected.

## Test the runnable version of the application in a realistic way. Note any problems/bugs.

Not that I noticed.

## Does the implementation and diagrams conform (do they show the same thing)? Are there any missing relations? Relations in the wrong direction?

Yes the implementation conforms to the diagram except for one missing relationship mentioned later on in this peer review.

## Is the dependency between controller and view handled? How? Good? Bad?

Controller is dependent on the view with "Low Coupling" [1, s.12] which is good for the reuse purpose of the view.

## Is the Strategy Pattern used correctly for the rule variant Soft17?

Soft17 is implemented correctly as a concrete strategy to the already existing "IHitStrategy" according to the strategy pattern structure [2].

## Is the Strategy Pattern used correctly for the variations of who wins the game?

It is implemented correctly in the same way as the example for the strategy pattern given in the startup code for the American and International game strategy.

## Is the duplicate code removed from everywhere and put in a place that does not add any dependencies (What class already knows about cards and the deck)? Are interfaces updated to reflect the change?

The duplicate code ```Card c = a_player.TakeCardFromDeck(m_deck);
			for (ICardDrawnObserver obs : m_subscribers) {
				obs.CardDrawn(c);
			}``` is not removed in the "Dealer" class. In the "AmericanNewGameStrategy" and "InternationalNewGameStrategy" the duplicate code is taken cared of with ```public Card TakeCardFromDeck(Deck a_deck)``` in the "Player" class. Doing it this way adds a dependency from the "Player" to the "Deck" class which is not shown in the class diagram.

## Is the Observer Pattern correctly implemented?

Yes the pattern is implemented with the controller as the subscriber using an interface and the "Dealer" class as the "publisher object" [3, p.631]. However they could have encapsulated the code ```for (ICardDrawnObserver obs : m_subscribers) { obs.CardDrawn(c); }``` in the "Dealer" class in a "notifyObservers" method kind of way:

![notifyObservers](https://upload.wikimedia.org/wikipedia/commons/thumb/8/8d/Observer.svg/854px-Observer.svg.png)
*[4]*
## Is the class diagram updated to reflect the changes?

Except for the missing dependency between the "Player" and the "Deck", yes.

## Do you think the design/implementation has passed the grade 2 criteria?

After removing some more duplicate code, adding a method like "notifyObservers" and updating the class diagram with the missing relationship between the "Player" and the "Deck" I think this submission will pass the grade 2 criteria.

## References:

1. Ohlsson T., GRASP
, 2016-11-01, https://docs.google.com/presentation/d/1B3AIYqpmbrknUceyD0zOF3RbHnoiY_gN2GiG5xGMWq4/edit#slide=id.p

2. Strategy_Pattern_in_UML.png
, 2013-10-04, https://upload.wikimedia.org/wikipedia/commons/3/39/Strategy_Pattern_in_UML.png

3. Larman C., Applying UML and Patterns: An Introduction to Object-Oriented Analysis and Design and Iterative Development, Third Edition, 2004-10-20, https://aanimesh.files.wordpress.com/2013/09/applying-uml-and-patterns-3rd.pdf

4. 854px-Observer.svg.png
, 2013-10-31, https://upload.wikimedia.org/wikipedia/commons/thumb/8/8d/Observer.svg/854px-Observer.svg.png