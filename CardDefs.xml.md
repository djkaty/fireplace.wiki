Fireplace uses the [CardDefs.xml file](https://github.com/hearthsim/hs-data) to generate the static data for all the cards in Hearthstone.

A parser is available [here](https://github.com/jleclanche/fireplace/blob/master/fireplace/cardxml.py).

## Filtering the card data

A filter interface is available as `fireplace.cards.filter`. It can filter based on any attribute available in the `CardXML` class.

For example, to get all collectible minions that cost 3 mana:

```python
import fireplace.cards
from fireplace.enums import CardType

minions = fireplace.cards.filter(
	collectible=True,
	cost=3,
	card_type=CardType.MINION
)
```

Note that this will return a list of [Card IDs](https://github.com/jleclanche/fireplace/wiki/Card-IDs), not Card objects themselves.