Fireplace uses the [CardDefs.xml file](https://github.com/hearthsim/hs-data) to generate the static data for all the cards in Hearthstone.

A Python parser is available in the [python-hearthstone repository](https://github.com/hearthsim/python-hearthstone) in [`hearthstone.cardxml`](https://github.com/HearthSim/python-hearthstone/blob/master/hearthstone/cardxml.py).

## Filtering the card data

A filter interface is available as `fireplace.cards.filter`. It can filter based on any attribute available in the `CardXML` class.

For example, to get all collectible minions that cost 3 mana:

```python
import fireplace.cards
from hearthstone.enums import CardType

minions = fireplace.cards.filter(
	collectible=True,
	cost=3,
	type=CardType.MINION
)
```

Note that this will return a list of [Card IDs](https://github.com/jleclanche/fireplace/wiki/Card-IDs), not Card objects themselves.

## Fireplace-specific enhancements

Fireplace pulls card definition data from two sources, registering and combining them together at Fireplace's initialization (first import of fireplace.cards).

The `fireplace/cards/data/` directory contains the [game files](https://github.com/HearthSim/hs-data) which uses the CardDefs.xml (CardXML) format. A parser for it is available in fireplace.cards.cardxml.

Hearthstone cards have four important data points:
 - Their ID
 - A dict of GameTag: value pairs (.tags)
 - A dict of PlayRequirement: value pairs (.requirements)
 - An Entourage list of card IDs (.entourage)

The tags dict contains most of the static data about cards such as their cost, rarity etc but also values such as Charge, Enrage etc.

[Fireplace's own Card Definitions](https://github.com/jleclanche/fireplace/tree/master/fireplace/cards) are Python classes which can define [actions](https://github.com/jleclanche/fireplace/wiki/Actions) (such as battlecries and deathrattles), [event listeners](https://github.com/jleclanche/fireplace/wiki/Events), etc.

For an introduction to the DSL used to write cards, see [The Fireplace DSL](https://github.com/jleclanche/fireplace/wiki/2:-The-Fireplace-DSL).