Fireplace pulls card definition data from two sources, registering and combining them together at Fireplace's initialization (first import of fireplace.cards).

The `data/TextAsset` directory contains the [game files](https://github.com/jleclanche/hearthstone-data) which uses the CardXML format. A parser for it is available in fireplace.cards.cardxml.

Hearthstone cards have four important data points:
 - Their ID
 - A dict of GameTag: value pairs (.tags)
 - A dict of PlayRequirement: value pairs (.requirements)
 - An Entourage list of card IDs (.entourage)

The tags dict contains most of the static data about cards such as their cost, rarity etc but also values such as Charge, Enrage etc.

[Fireplace's own Card Definitions](https://github.com/jleclanche/fireplace/tree/master/fireplace/cards) are Python classes which can define powers (such as battlecries and deathrattles), event listeners (eg, OWN_MINION_SUMMON, SELF_DAMAGE, ...) and tag attributes. A lot of cards are already implemented there, use those as a reference.