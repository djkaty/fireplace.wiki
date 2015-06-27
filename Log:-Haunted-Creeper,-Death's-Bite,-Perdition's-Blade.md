Haunted Creeper, Death's Bite, Perdition's Blade. The order of events is exactly the same: The Haunted Creeper gets the damage from both the Perdition's Blade and Death's Bite before finally death processing runs.

https://www.youtube.com/watch?v=eoEEeCYg0j4&t=2m44s

```
D 12:38:36.6884356 GameState.DebugPrintPower() - ACTION_START Entity=[name=Perdition's Blade id=60 zone=HAND zonePos=2 cardId=EX1_133 player=2] SubType=PLAY Index=0 Target=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1]
D 12:38:36.6894357 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=RESOURCES_USED value=3
D 12:38:36.6904357 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_CARDS_PLAYED_THIS_TURN value=2
D 12:38:36.6914358 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Blingtron 3000 id=117 zone=HAND zonePos=9 cardId=GVG_119 player=2] tag=ZONE_POSITION value=8
D 12:38:36.6944359 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Blingtron 3000 id=154 zone=HAND zonePos=8 cardId=GVG_119 player=2] tag=ZONE_POSITION value=7
D 12:38:36.6954360 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Blingtron 3000 id=155 zone=HAND zonePos=7 cardId=GVG_119 player=2] tag=ZONE_POSITION value=6
D 12:38:36.6964361 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shiv id=56 zone=HAND zonePos=6 cardId=EX1_278 player=2] tag=ZONE_POSITION value=5
D 12:38:36.6974361 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Gang Up id=194 zone=HAND zonePos=5 cardId=BRM_007 player=2] tag=ZONE_POSITION value=4
D 12:38:36.6984362 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Fan of Knives id=44 zone=HAND zonePos=4 cardId=EX1_129 player=2] tag=ZONE_POSITION value=3
D 12:38:36.7004363 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Perdition's Blade id=49 zone=HAND zonePos=3 cardId=EX1_133 player=2] tag=ZONE_POSITION value=2
D 12:38:36.7014363 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Perdition's Blade id=60 zone=HAND zonePos=2 cardId=EX1_133 player=2] tag=ZONE value=PLAY
D 12:38:36.7024364 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Perdition's Blade id=60 zone=HAND zonePos=2 cardId=EX1_133 player=2] tag=ZONE_POSITION value=0
D 12:38:36.7034365 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Perdition's Blade id=60 zone=HAND zonePos=2 cardId=EX1_133 player=2] tag=JUST_PLAYED value=1
D 12:38:36.7044365 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=LAST_CARD_PLAYED value=60
D 12:38:36.7054366 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Perdition's Blade id=60 zone=HAND zonePos=2 cardId=EX1_133 player=2] tag=CARD_TARGET value=22
D 12:38:36.7064366 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Perdition's Blade id=60 zone=HAND zonePos=2 cardId=EX1_133 player=2] SubType=POWER Index=-1 Target=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1]
D 12:38:36.7074367 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=1
D 12:38:36.7084367 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=PREDAMAGE value=2
D 12:38:36.7094368 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=PREDAMAGE value=0
D 12:38:36.7104369 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=2 Info=1
D 12:38:36.7114369 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=LAST_AFFECTED_BY value=60
D 12:38:36.7124370 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=DAMAGE value=2
D 12:38:36.7134370 GameState.DebugPrintPower() -     ACTION_END
D 12:38:36.7144371 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Death's Bite id=200 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=LAST_AFFECTED_BY value=60
D 12:38:36.7154371 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=334 value=0
D 12:38:36.7164372 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Death's Bite id=200 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=ZONE value=GRAVEYARD
D 12:38:36.7174373 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Valeera Sanguinar id=36 zone=PLAY zonePos=0 cardId=HERO_03 player=2] tag=ATK value=0
D 12:38:36.7194374 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=334 value=60
D 12:38:36.7204374 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Valeera Sanguinar id=36 zone=PLAY zonePos=0 cardId=HERO_03 player=2] tag=ATK value=2
D 12:38:36.7214375 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Death's Bite id=200 zone=PLAY zonePos=0 cardId=FP1_021 player=2] SubType=TRIGGER Index=0 Target=0
D 12:38:36.7234376 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=2
D 12:38:36.7234376 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=PREDAMAGE value=1
D 12:38:36.7254377 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=PREDAMAGE value=0
D 12:38:36.7264378 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 12:38:36.7274378 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=LAST_AFFECTED_BY value=200
D 12:38:36.7284379 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=DAMAGE value=3
D 12:38:36.7294379 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Blingtron 3000 id=123 zone=PLAY zonePos=2 cardId=GVG_119 player=1] tag=PREDAMAGE value=1
D 12:38:36.7304380 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Blingtron 3000 id=123 zone=PLAY zonePos=2 cardId=GVG_119 player=1] tag=PREDAMAGE value=0
D 12:38:36.7314381 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 12:38:36.7324381 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Blingtron 3000 id=123 zone=PLAY zonePos=2 cardId=GVG_119 player=1] tag=LAST_AFFECTED_BY value=200
D 12:38:36.7334382 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Blingtron 3000 id=123 zone=PLAY zonePos=2 cardId=GVG_119 player=1] tag=DAMAGE value=1
D 12:38:36.7344382 GameState.DebugPrintPower() -     ACTION_END
D 12:38:36.7364384 GameState.DebugPrintPower() -     ACTION_START Entity=GameEntity SubType=DEATHS Index=0 Target=0
D 12:38:36.7374384 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_MINIONS_PLAYER_KILLED_THIS_TURN value=1
D 12:38:36.7384385 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=NUM_MINIONS_KILLED_THIS_TURN value=1
D 12:38:36.7394385 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=EXHAUSTED value=0
D 12:38:36.7404386 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Blingtron 3000 id=123 zone=PLAY zonePos=2 cardId=GVG_119 player=1] tag=ZONE_POSITION value=1
D 12:38:36.7414386 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_FRIENDLY_MINIONS_THAT_DIED_THIS_TURN value=1
D 12:38:36.7424387 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=ZONE value=GRAVEYARD
D 12:38:36.7434388 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=IGNORE_DAMAGE value=1
D 12:38:36.7444388 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=DAMAGE value=0
D 12:38:36.7454389 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=IGNORE_DAMAGE_OFF value=1
D 12:38:36.7464389 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=ZONE_POSITION value=0
D 12:38:36.7474390 GameState.DebugPrintPower() -     ACTION_END
D 12:38:36.7484390 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=IGNORE_DAMAGE value=0
D 12:38:36.7494391 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] SubType=TRIGGER Index=0 Target=0
D 12:38:36.7514392 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Blingtron 3000 id=123 zone=PLAY zonePos=2 cardId=GVG_119 player=1] tag=ZONE_POSITION value=2
D 12:38:36.7524393 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=201 CardID=FP1_002t
D 12:38:36.7534393 GameState.DebugPrintPower() -             tag=EXHAUSTED value=1
D 12:38:36.7544394 GameState.DebugPrintPower() -             tag=HEALTH value=1
D 12:38:36.7544394 GameState.DebugPrintPower() -             tag=ATK value=1
D 12:38:36.7554394 GameState.DebugPrintPower() -             tag=COST value=1
D 12:38:36.7564395 GameState.DebugPrintPower() -             tag=ZONE value=PLAY
D 12:38:36.7574396 GameState.DebugPrintPower() -             tag=CONTROLLER value=1
D 12:38:36.7574396 GameState.DebugPrintPower() -             tag=ENTITY_ID value=201
D 12:38:36.7584396 GameState.DebugPrintPower() -             tag=CARDTYPE value=MINION
D 12:38:36.7594397 GameState.DebugPrintPower() -             tag=ZONE_POSITION value=1
D 12:38:36.7604397 GameState.DebugPrintPower() -             tag=CREATOR value=22
D 12:38:36.7614398 GameState.DebugPrintPower() -         TAG_CHANGE Entity=201 tag=ZONE_POSITION value=2
D 12:38:36.7614398 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Blingtron 3000 id=123 zone=PLAY zonePos=2 cardId=GVG_119 player=1] tag=ZONE_POSITION value=3
D 12:38:36.7624398 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=202 CardID=FP1_002t
D 12:38:36.7634399 GameState.DebugPrintPower() -             tag=EXHAUSTED value=1
D 12:38:36.7644400 GameState.DebugPrintPower() -             tag=HEALTH value=1
D 12:38:36.7654400 GameState.DebugPrintPower() -             tag=ATK value=1
D 12:38:36.7664401 GameState.DebugPrintPower() -             tag=COST value=1
D 12:38:36.7674401 GameState.DebugPrintPower() -             tag=ZONE value=PLAY
D 12:38:36.7674401 GameState.DebugPrintPower() -             tag=CONTROLLER value=1
D 12:38:36.7684402 GameState.DebugPrintPower() -             tag=ENTITY_ID value=202
D 12:38:36.7694402 GameState.DebugPrintPower() -             tag=CARDTYPE value=MINION
D 12:38:36.7704403 GameState.DebugPrintPower() -             tag=ZONE_POSITION value=1
D 12:38:36.7704403 GameState.DebugPrintPower() -             tag=CREATOR value=22
D 12:38:36.7714404 GameState.DebugPrintPower() -     ACTION_END
D 12:38:36.7724404 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Haunted Creeper id=22 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=IGNORE_DAMAGE_OFF value=0
D 12:38:36.7734405 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_OPTIONS_PLAYED_THIS_TURN value=2
D 12:38:36.7744405 GameState.DebugPrintPower() - ACTION_END
```