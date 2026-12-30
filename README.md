# pycards    
[![MIT Licence](https://badges.frapsoft.com/os/mit/mit.png?v=103)](https://opensource.org/licenses/mit-license.php)

A module consisting of objects to represent a standard pack of 52 playing cards.

## The Basics

`Deck.build()` creates a pack of 52 cards in a fixed order. Shuffle the list of
remaining cards with Python's `random.shuffle` whenever you want to mix them.

```python
import random
from pycards.card import Deck

deck = Deck.build()
random.shuffle(deck.cards)
card = deck.draw()
assert len(deck.cards) == 51

# Return the card before shuffling the whole pack again.
deck += card
random.shuffle(deck.cards)
assert len(deck.cards) == 52
```

### Dealing and combining hands

`deal_cards` returns a tuple of hands. Use `Hand.draw_hand` to draw just one
hand. You can combine hands drawn from the same deck.

```python
from pycards import deal_cards
from pycards.card import Deck
from pycards.hand import Hand

deck = Deck.build()
hands = deal_cards(deck, n_cards=7, n_players=3)
assert len(hands) == 3

extra = Hand.draw_hand(deck=deck, n_cards=2)
combined = hands[0] + extra
assert len(combined.cards) == 9
```

### Scoring cards

Use `ace_high` to count an ace as 11. To customise a score, copy the default
mapping so that all other ranks keep their values.

```python
from pycards.card import Card, DEFAULT_SCORING

ace = Card(suit="H", rank="A")
assert ace.score() == 1
assert ace.score(ace_high=True) == 11

scores = {**DEFAULT_SCORING, "A": 5, "K": 2}
assert ace.score(score_dict=scores) == 5
```

### Discarding cards

By default `discard` returns cards to the original deck. Pass an empty deck
as `to_deck` to start a separate discard pile.

```python
from pycards.card import Deck
from pycards.hand import Hand

deck = Deck.build()
discard_pile = Deck.build(n_packs=0)
hand = Hand.draw_hand(deck=deck, n_cards=6)

hand.discard(1)
hand.discard(1, to_deck=discard_pile, random=True)
assert len(hand.cards) == 4
assert len(discard_pile.cards) == 1
```

## Testing
| Branch | Test Status |
|--------|-------------|
| main | [![CI](https://github.com/zarethrex/pycards/actions/workflows/test_build.yml/badge.svg?branch=main)](https://github.com/zarethrex/pycards/actions/workflows/test_build.yml)|