Fireplace pulls card definition data from two sources, registering and combining them together at Fireplace's initialization (first import of fireplace.cards).

The `data/TextAsset` directory contains the [game files](https://github.com/jleclanche/hearthstone-data) which uses the CardXML format. A parser for it is available in fireplace.cards.cardxml.

Hearthstone cards have four important data points:
 - Their ID
 - A dict of GameTag: value pairs (.tags)
 - A dict of PlayRequirement: value pairs (.requirements)
 - An Entourage list of card IDs (.entourage)

The tags dict contains most of the static data about cards such as their cost, rarity etc but also values such as Charge, Enrage etc.

[Fireplace's own Card Definitions](https://github.com/jleclanche/fireplace/tree/master/fireplace/cards) are Python classes which can define powers (such as battlecries and deathrattles), event listeners (eg, OWN_MINION_SUMMON, SELF_DAMAGE, ...) and tag attributes. A lot of cards are already implemented there, use those as a reference.

#### Tags
Tag attributes can be any of:
Atk, Aura, Charge, Chromatic, Durability, Deathrattle, Enrage, Health, Recall, Stealth, Taunt, Windfury, OneTurnEffect, cantAttack.

Note that this list is subject to change as implementation progresses.

#### Events
Cards can define event listeners of their own. See the [Events](https://github.com/jleclanche/fireplace/wiki/Events) page for more information. Please refer to the implemented Card Definitions for examples.

#### Powers
Powers are functionality which define Card logic. Note that functions are called with the Card entity as `self`, not the Card Definition! This may be a little confusing, but you need only look at them as unbound methods with an entity as the first argument. 

##### action(self), action(self, target)
The `action` power is triggered immediately after the card is played from the hand, once it is already in the PLAY Zone. It is the same one for Spells and **Battlecry** effects on other cards.
The target argument is only ever present if the action actually expects a target. Note that when no target is available for a playable card (eg. Big Game Hunter or The Black Knight), the action is simply not triggered, so no target checking needs to happen.

##### combo(self), combo(self, target)
The `combo` power is triggered in stead of the `action` power when the Player has `COMBO_ACTIVE` and the card has a `COMBO`. It works exactly the same as the `action` power.

##### deathrattle(self)
The `deathrattle` power is triggered immediately after the minion has been destroyed, when it is already in the GRAVEYARD Zone. Note that the minion must have the `DEATH_RATTLE` tag (which can be silenced, for example).

##### Enrage
Enrage is a class which behaves as a virtual Card and defines what a Minion receives when it has an `ENRAGED` tag and is not at full health.

> _Author's note:_ The apply() and destroy() powers for Enchantment are not listed here as their state is unclear. They may be merged with action() and deathrattle() later on.