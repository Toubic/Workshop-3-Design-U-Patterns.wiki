# [Workshop 3 Daniel Sundberg & Christoffer Ekberg](https://github.com/ce222pc/1dv607-workshop3)

## Try to compile/use the source code provided. Can you get it up and running? Is anything problematic?

I can run the application and it works as expected. 

## Test the runnable version of the application in a realistic way. Note any problems/bugs.

Not really.

## Does the implementation and diagrams conform (do they show the same thing)? Are there any missing relations? Relations in the wrong direction?

No, they missed the association in the class diagram between the "Dealer" and "IGameWinnerStrategy" in ```private rules.IGameWinnerStrategy m_winnerStrategy;``` [1]

Also they missed the realization relationship between "Soft17HitStrategy" and "IHitStrategy" ```class Soft17HitStrategy : IHitStrategy``` [1]

![Missed realtionships](http://i.imgur.com/Jl69pxX.png)
*Selective screenshot taken 2016-11-01 from "class-diagram-simplified.pdf"* [2] 

There is another diagram in the source code but since the first one is referred to as "Simplifed Class Diagram with changes" [3] I take for granted that this diagram contains all changes.

## Is the dependency between controller and view handled? How? Good? Bad?

They controller is dependent on the view and not vice versa. Which means it easier to reuse the views which is a good thing. However they added an extra dependency from the controller to view to an constant class for options "MenuChoice". Which increases the coupling from the controller and makes the controller harder to reuse according to "Low Coupling" [4, s.12]. 

## Is the Strategy Pattern used correctly for the rule variant Soft17?

Yes they added a concrete strategy to the already existing and relevant strategy "IHitStrategy" according to the structure of the strategy pattern [5]. Missing a realization relationship in the class diagram though.

## Is the Strategy Pattern used correctly for the variations of who wins the game?

It is implemented correctly in the same manner as the example for the strategy pattern given in the startup code for the American or International game strategy. Missing an association in the class diagram though.

## Is the duplicate code removed from everywhere and put in a place that does not add any dependencies (What class already knows about cards and the deck)? Are interfaces updated to reflect the change?

Yes and the solution is placed in the same class where the dublicate code is.

## Is the Observer Pattern correctly implemented?

The Observer pattern is correctly implemented with the controller as the subscriber using an interface and the "Player" class as the "publisher object" [6, p.631]

## Is the class diagram updated to reflect the changes?

No as mentioned earlier on in this review there are some relationships missing in the class diagram.

## Do you think the design/implementation has passed the grade 2 criteria?

I think the class diagram should be updated with all relationships for the changes made. Other than that I think this submission has passed the grade 2 criteria. 

## References:

1. Ekberg C., BlackJack
, 2016-10-28, https://github.com/ce222pc/1dv607-workshop3/tree/master/BlackJack

2. Ekberg C., class-diagram-simplified.pdf
, 2016-10-28, https://github.com/ce222pc/1dv607-workshop3/blob/master/BlackJack/documentation/class-diagram-simplified.pdf

3. Sundberg D., README.md
, 2016-10-28, https://github.com/ce222pc/1dv607-workshop3/blob/master/README.md

4. Ohlsson T., GRASP
, 2016-11-01, https://docs.google.com/presentation/d/1B3AIYqpmbrknUceyD0zOF3RbHnoiY_gN2GiG5xGMWq4/edit#slide=id.p

5. Strategy_Pattern_in_UML.png
, 2013-10-04, https://upload.wikimedia.org/wikipedia/commons/3/39/Strategy_Pattern_in_UML.png

6. Larman C., Applying UML and Patterns: An Introduction to Object-Oriented Analysis and Design and Iterative Development, Third Edition, 2004-10-20, https://aanimesh.files.wordpress.com/2013/09/applying-uml-and-patterns-3rd.pdf
