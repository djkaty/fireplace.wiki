## Action Sequences

Hearthstone defines sequences of actions that can happen at certain times. For example, a Battlecry will happen when a card was played from the hand. A Deathrattle will happen when a card with the DEATHRATTLE tag dies.

Those sequences can be defined in two ways. The recommended way is using the Fireplace [DSL](https://en.wikipedia.org/wiki/Domain-specific_language). Sequences which are too complex to be implemented using the DSL can be implemented as callables, which return an iterable of actions. An **Action Sequence** refers to an argument which can be an iterable of actions, or a callable that returns an iterable of actions.


### Actions

The full Action reference is available [here](https://github.com/jleclanche/fireplace/wiki/Actions).

Action sequences are supported in the following card handlers:

* `action`: The main action (Battlecry or spell action). Triggers when the card is played from the hand.
* `combo`: Same as `action`, but triggers when at least one more card was played this turn, and the `COMBO` tag is set on the card.
* `deathrattle`: The main death action. Triggers when the card dies, if it has the `DEATHRATTLE` tag. Can be used in Enchantment cards to attach a deathrattle to a buff (Note: the `DEATHRATTLE` tag still needs to be set on the buff for it to work).

### Card Generators

When generating a card dynamically is needed, such as summoning a random minion of some sort, card generators can declaratively describe how the card should be picked. 
The base generator is `fireplace.actions.RandomCardGenerator`. The following generators build on top of it:

 * `RandomCard()`
 * `RandomCollectible()`
 * `RandomMinion()`
 * `RandomSpell()`
 * `RandomWeapon()`
 * `RandomSparePart()`

Each of those generators can take further filters. For example, to give the controller a random Dream Card, you would do:

```python
Give(CONTROLLER, RandomCard(card_class=CardClass.DREAM))
```

To summon a random legendary minion that costs 5 mana, you would do:

```python
Summon(CONTROLLER, RandomMinion(cost=5, rarity=Rarity.LEGENDARY))
```

### Events

Event listeners can be specified in `events`. The full Events reference is available [here](https://github.com/jleclanche/fireplace/wiki/Events). 

### Attribute scripts

Attribute scripts are callable functions that take the form `func(self, i)`. `self` is the card object, and `i` is the current value of the attribute at the level of the call. They can be used to dynamically increase/decrease certain values or set certain tags.

The following attribute scripts are supported:

 * `atk`
 * `charge`
 * `cost`
 * `max_health`

**Note**: When an attribute script that modifies `max_health` is set on a character, that character will immediately reset all its `DAMAGE`.