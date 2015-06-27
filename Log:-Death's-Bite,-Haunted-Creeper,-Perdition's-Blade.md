Death's Bite, Haunted Creeper, Perdition's Blade. Again, the instant weapon destruction occurs in the same Phase the new weapon is equipped, so the Haunted Creeper is hit to -1 Health by the Death's Bite Deathrattle before death processing gets to run.

https://www.youtube.com/watch?v=eoEEeCYg0j4&t=2m25s

```
D 12:19:31.4329307 GameState.DebugPrintPower() - ACTION_START Entity=[name=Perdition's Blade id=39 zone=HAND zonePos=1 cardId=EX1_133 player=2] SubType=PLAY Index=0 Target=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1]
D 12:19:31.4339308 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=RESOURCES_USED value=3
D 12:19:31.4359309 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_CARDS_PLAYED_THIS_TURN value=2
D 12:19:31.4359309 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Anub'ar Ambusher id=49 zone=HAND zonePos=9 cardId=FP1_026 player=2] tag=ZONE_POSITION value=8
D 12:19:31.4379310 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Ancient Brewmaster id=50 zone=HAND zonePos=8 cardId=EX1_057 player=2] tag=ZONE_POSITION value=7
D 12:19:31.4389311 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Sap id=48 zone=HAND zonePos=7 cardId=EX1_581 player=2] tag=ZONE_POSITION value=6
D 12:19:31.4399311 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Gang Up id=52 zone=HAND zonePos=6 cardId=BRM_007 player=2] tag=ZONE_POSITION value=5
D 12:19:31.4409312 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Kidnapper id=56 zone=HAND zonePos=5 cardId=NEW1_005 player=2] tag=ZONE_POSITION value=4
D 12:19:31.4419313 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shadowstep id=45 zone=HAND zonePos=4 cardId=EX1_144 player=2] tag=ZONE_POSITION value=3
D 12:19:31.4429313 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Lorewalker Cho id=67 zone=HAND zonePos=3 cardId=EX1_100 player=2] tag=ZONE_POSITION value=2
D 12:19:31.4439314 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Dancing Swords id=59 zone=HAND zonePos=2 cardId=FP1_029 player=2] tag=ZONE_POSITION value=1
D 12:19:31.4459315 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Perdition's Blade id=39 zone=HAND zonePos=1 cardId=EX1_133 player=2] tag=ZONE value=PLAY
D 12:19:31.4469315 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Perdition's Blade id=39 zone=HAND zonePos=1 cardId=EX1_133 player=2] tag=ZONE_POSITION value=0
D 12:19:31.4489317 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Perdition's Blade id=39 zone=HAND zonePos=1 cardId=EX1_133 player=2] tag=JUST_PLAYED value=1
D 12:19:31.4499317 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=LAST_CARD_PLAYED value=39
D 12:19:31.4509318 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Perdition's Blade id=39 zone=HAND zonePos=1 cardId=EX1_133 player=2] tag=CARD_TARGET value=15
D 12:19:31.4519318 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Perdition's Blade id=39 zone=HAND zonePos=1 cardId=EX1_133 player=2] SubType=POWER Index=-1 Target=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1]
D 12:19:31.4529319 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=1
D 12:19:31.4539319 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=PREDAMAGE value=2
D 12:19:31.4549320 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=PREDAMAGE value=0
D 12:19:31.4559321 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=2 Info=1
D 12:19:31.4569321 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=LAST_AFFECTED_BY value=39
D 12:19:31.4579322 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=DAMAGE value=2
D 12:19:31.4589322 GameState.DebugPrintPower() -     ACTION_END
D 12:19:31.4599323 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Death's Bite id=69 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=LAST_AFFECTED_BY value=39
D 12:19:31.4609323 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=334 value=0
D 12:19:31.4619324 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Death's Bite id=69 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=ZONE value=GRAVEYARD
D 12:19:31.4629325 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Valeera Sanguinar id=36 zone=PLAY zonePos=0 cardId=HERO_03 player=2] tag=ATK value=0
D 12:19:31.4649326 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=334 value=39
D 12:19:31.4659326 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Valeera Sanguinar id=36 zone=PLAY zonePos=0 cardId=HERO_03 player=2] tag=ATK value=2
D 12:19:31.4669327 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Death's Bite id=69 zone=PLAY zonePos=0 cardId=FP1_021 player=2] SubType=TRIGGER Index=0 Target=0
D 12:19:31.4689328 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=1
D 12:19:31.4699329 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=PREDAMAGE value=1
D 12:19:31.4709329 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=PREDAMAGE value=0
D 12:19:31.4719330 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 12:19:31.4729330 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=LAST_AFFECTED_BY value=69
D 12:19:31.4749331 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=DAMAGE value=3
D 12:19:31.4759332 GameState.DebugPrintPower() -     ACTION_END
D 12:19:31.4769333 GameState.DebugPrintPower() -     ACTION_START Entity=GameEntity SubType=DEATHS Index=0 Target=0
D 12:19:31.4779333 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_MINIONS_PLAYER_KILLED_THIS_TURN value=1
D 12:19:31.4789334 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=NUM_MINIONS_KILLED_THIS_TURN value=1
D 12:19:31.4799334 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=EXHAUSTED value=0
D 12:19:31.4809335 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_FRIENDLY_MINIONS_THAT_DIED_THIS_TURN value=1
D 12:19:31.4819335 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=ZONE value=GRAVEYARD
D 12:19:31.4829336 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=IGNORE_DAMAGE value=1
D 12:19:31.4839337 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=DAMAGE value=0
D 12:19:31.4849337 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=IGNORE_DAMAGE_OFF value=1
D 12:19:31.4859338 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=ZONE_POSITION value=0
D 12:19:31.4869338 GameState.DebugPrintPower() -     ACTION_END
D 12:19:31.4879339 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=IGNORE_DAMAGE value=0
D 12:19:31.4889339 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] SubType=TRIGGER Index=0 Target=0
D 12:19:31.4899340 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=71 CardID=FP1_002t
D 12:19:31.4909341 GameState.DebugPrintPower() -             tag=EXHAUSTED value=1
D 12:19:31.4919341 GameState.DebugPrintPower() -             tag=HEALTH value=1
D 12:19:31.4929342 GameState.DebugPrintPower() -             tag=ATK value=1
D 12:19:31.4929342 GameState.DebugPrintPower() -             tag=COST value=1
D 12:19:31.4939342 GameState.DebugPrintPower() -             tag=ZONE value=PLAY
D 12:19:31.4949343 GameState.DebugPrintPower() -             tag=CONTROLLER value=1
D 12:19:31.4949343 GameState.DebugPrintPower() -             tag=ENTITY_ID value=71
D 12:19:31.4959343 GameState.DebugPrintPower() -             tag=CARDTYPE value=MINION
D 12:19:31.4969344 GameState.DebugPrintPower() -             tag=ZONE_POSITION value=1
D 12:19:31.4979345 GameState.DebugPrintPower() -             tag=CREATOR value=15
D 12:19:31.4989345 GameState.DebugPrintPower() -         TAG_CHANGE Entity=71 tag=ZONE_POSITION value=2
D 12:19:31.4989345 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=72 CardID=FP1_002t
D 12:19:31.4999346 GameState.DebugPrintPower() -             tag=EXHAUSTED value=1
D 12:19:31.5009346 GameState.DebugPrintPower() -             tag=HEALTH value=1
D 12:19:31.5019347 GameState.DebugPrintPower() -             tag=ATK value=1
D 12:19:31.5029347 GameState.DebugPrintPower() -             tag=COST value=1
D 12:19:31.5039348 GameState.DebugPrintPower() -             tag=ZONE value=PLAY
D 12:19:31.5039348 GameState.DebugPrintPower() -             tag=CONTROLLER value=1
D 12:19:31.5049349 GameState.DebugPrintPower() -             tag=ENTITY_ID value=72
D 12:19:31.5059349 GameState.DebugPrintPower() -             tag=CARDTYPE value=MINION
D 12:19:31.5069350 GameState.DebugPrintPower() -             tag=ZONE_POSITION value=1
D 12:19:31.5069350 GameState.DebugPrintPower() -             tag=CREATOR value=15
D 12:19:31.5079350 GameState.DebugPrintPower() -     ACTION_END
D 12:19:31.5089351 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Haunted Creeper id=15 zone=PLAY zonePos=1 cardId=FP1_002 player=1] tag=IGNORE_DAMAGE_OFF value=0
D 12:19:31.5099351 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_OPTIONS_PLAYED_THIS_TURN value=2
D 12:19:31.5109352 GameState.DebugPrintPower() - ACTION_END
```