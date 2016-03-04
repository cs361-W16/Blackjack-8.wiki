# Deal
### Card
As a player, I want to be able to have cards dealt to myself and the dealer so that we can play.
### Conversation
The user should be able to hit deal and have two cards dealt to the dealer and the player.
The dealer will need to have one of their cards dealt face down and one face up.
The player's cards will both be face up.
### Confirmation
The user will be able to click deal, have a total of four cards dealt, and be able to start playing.

# Hit, Stay, Double Down, or Split
### Card
As a player, I want to be able to hit, stay, double down, or fold so that the game is able to progress.
## Conversation
The user could press the button hit and have one card dealt to their hand.
The user could press the button stay, have no more cards added, and their turn ended.
The user could press the button double down, have their bet doubled, and then receive one more card before having to stay on that total.
The user could press the button split, if they start with two cards of the same rank, and then get to play two separate games against the dealer. This will also double their bet for the second hand. 
### Confirmation
The user would be able to press any of the above buttons, assuming that it is a legal move, and have the subsequent action completed for them.

# Dealer Rules
### Card
As a player, I want the dealer to follow official dealer rules so that I can practice for Vegas.
### Conversation
The dealer will be only be allowed to hit if their total is lower than 16.
The dealer will lose if their total is lower or they bust.
The dealer will win if the player busts, the dealer has a higher total, or the dealer and the player tie.
### Confirmation
This will be confirmed by unit tests that will check to make sure the dealer's logic is correct.


# Anti
### Card
As a player, I want the betting system to have an initial anti so that it will more realistically resemble Vegas blackjack.
### Conversation
When the player starts a new game by pressing deal a $2 anti will automatically be taken from their money pool.
### Confirmation
This will be confirmed by a unit test that will check for a difference of 2 when a new game/hand is started.

# Betting
### Card
As a player, I want to be able to bet more than the anti when I start a new hand.
### Conversation
After the player clicks deal they will have the option to add more to their bet BEFORE their hand is dealt to them.
### Confirmation
This will be confirmed by a unit test that will simulate an add x amount button, add that amount to the bet, and not proceed until it is told that the player is satisfied with their bet.