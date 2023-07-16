# Version 0.1

- Search all legal standard cards using the Pokemon TCG API. 
- Basic search filters to find certain cards like expansions, pokemon, pokemon types, trainers, or energy cards.

# Version 0.2

- Create and delete decks, update deck names
- Add and remove cards from decks
- Deck details include number of cards, and the count of each different supertype/subtype of card in the deck (pokemon, trainers, energy)

# Version 0.2.1

- Improved deck building experience by allowing users to easily navigate between their last search and the deck they are currently editing. No longer need to start a new search every time you try to view your deck.
- Automatically goes to deck tab after selecting a deck
- Changed search button to "Add cards" when building a deck
- Fixed next page bug on search results, next page button now only appears if there is another page of data
- Fixed bug that would always change the deck page 1 if you removed a card on pages 2 or 3
- Added the following notifications when adding cards to a deck: 
   1. If a deck has 60 cards display an error toast
   2. When adding a card is successful a success toast is displayed



