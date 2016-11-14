## Changes - Feedback 1 - Peer review on Tobias Johansson (tj22fe) By Fredriks Group:

* Removed duplication in "AmericanNewGameStrategy" & "InternationalNewGameStrategy" classes because it is not needed.

"Duplicated code has not been removed in the international rule and the american rule classes which can just call the method in the dealer class." [1]

* Fixed soft seventeen rule to apply to one ace.

"The soft17 rule is not going to work because of the fact that they don’t check if there are one or several aces. In soft 17 rule the soft hand can only contain one ace and either the combination of ace + 6, ace + 3 + 3, ace + 2 + 2 +2 and so on. If there are two aces or value higher than 6 then it is considered as a hard hand." [1]

* Put the observer pattern inside the MVC so it is a part of the MVC.

"The observer pattern is located outside of the model package that goes against the whole MVC principle." [1]

* Changed what is the subject and the subscriber in the observer pattern for it was reversed.

"It should be a message sent from the model to the controller which handles the view and view redraw with a pause in between. Not the controller just calling a method notifying everyone that a card has been dealt, this is getting you unwanted and unnecessary dependencies." [1]

* Removed string dependency.

"The hidden dependency does still exist in the get input method." [1]

## Passing Grade fixes

* Menu options defined in the view instead of the controller. These options are then used in the controller:

"Tanken är att menyalternativ ska definieras i View och endast användas i Controller. Fixa till detta och lämna in en ny version." [2]

## References:

1. Sundberg D. & Ekberg C., Peer review on Tobias Johansson (tj22fe)
By Fredriks Group, 2016-11-01, https://docs.google.com/document/d/10OCI6y_rj7jCQdh5iT4xdyPHAGrHmUiOxkOkplU2nT4/edit?usp=sharing

2. Hagelbäck J., Feedback Workshop 3(personal communication), 2016-11-09