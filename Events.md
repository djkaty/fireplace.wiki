Fireplace has an event system which allows any Entity to bind actions to various changes in the game state.

There are three tiers of event audiences:

 #. Game
 #. Player
 #. Card

Events broadcast to the first tier will be sent to all entities (Game, both Players and all Cards in PLAY including their own buffs, with some restrictions). Likewise, events broadcast to Player will be seen by the Player in question and all its entities (its own Cards in PLAY and their buffs). Finally, events broadcast to Card instances will only be seen by the Card and any of its own entities (Buffs, Enrage, etc).

As needed, global events are re-broadcast in a more localized fashion with a prefix for Player and Card objects. For example, the `DAMAGE` event is sent to Game with the `minion` and `amount` arguments. It is re-broadcast to the `Player` that owns the minion (and then chained down to its own Cards...) as an `OWN_DAMAGE` event. Finally, the Player will re-broadcast it to the Card in question as `SELF_DAMAGE` with only the `amount` argument.

This design allows cards to easily bind themselves to events concerning only themselves or the player (eg. `OWN_END_TURN` rather than `END_TURN`) without having to add filtering logic in their definitions.

Below is a list of events currently implemented.

#### Event list

##### UPDATE() 
_Audience: Game, Player, Card_
Sent whenever an event is broadcast (excluding the `UPDATE` event). Subject to change.

##### TURN_BEGIN(player)
_Audience: Game, Player, Card_
Sent whenever a turn begins. `player` is the player whose turn begins.

###### OWN_TURN_BEGIN()
_Audience: Player, Card_
Sent whenever the Player's turn begins.

##### TURN_END(player)
_Audience: Game, Player, Card_
Sent whenever a turn ends. `player` is the player whose turn begins.

###### OWN_TURN_END()
_Audience: Player, Card_
Sent whenever the Player's turn ends.

##### CARD_DRAW(player, card)
_Audience: Game, Player, Card_
Sent whenever a card is drawn. `player` is the player who draws the card. `card` is the card drawn.

###### OWN_CARD_DRAW(card)
_Audience: Player, Card_
Sent whenever a card is drawn by the Player. `card` is the card drawn.

##### BEFORE_ATTACK(source, target)
_Audience: Game, Player, Card_
Sent just before an attack is performed from `source` to `target`.

##### BEFORE_OWN_ATTACK(source, target)
_Audience: Player, Card_
Sent just before an attack is performed from `source` to `target` by a minion owned by the Player.

##### BEFORE_SELF_ATTACK(target)
_Audience: Card_
Sent just before an attack is performed by`source` to `target`.

##### ATTACK(source, target)
_Audience: Game, Player, Card_
Sent when an attack is performed from `source` to `target`.

##### OWN_ATTACK(source, target)
_Audience: Player, Card_
Sent when an attack is performed from `source` to `target` by a minion owned by the Player.

##### SELF_ATTACK(target)
_Audience: Card_
Sent when an attack is performed by`source` to `target`.

##### CARD_PLAYED
###### OWN_CARD_PLAYED
##### MINION_SUMMON
###### OWN_MINION_SUMMON
##### MINION_DESTROY
###### OWN_MINION_DESTROY
##### CARD_PLAYED
###### OWN_CARD_PLAYED
##### AFTER_CARD_PLAYED
###### AFTER_OWN_CARD_PLAYED
##### DAMAGE
###### OWN_DAMAGE
###### SELF_DAMAGE
##### HEAL
###### OWN_HEAL
###### SELF_HEAL