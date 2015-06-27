Death's Bite, Acolyte of Pain. Hitting the Death's Bite on it's last durability into the Acolyte of Pain only causes one card to be drawn, because weapon destruction by durability loss is handled in the next Death Phase, not instantly, by which point the Acolyte of Pain is removed from play already.

https://www.youtube.com/watch?v=DLJ6G7fsq-I&t=1m38s

```
D 11:56:58.4155426 GameState.DebugPrintPower() - ACTION_START Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] SubType=ATTACK Index=-1 Target=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1]
D 11:56:58.4165426 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=PROPOSED_ATTACKER value=36
D 11:56:58.4175427 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=PROPOSED_DEFENDER value=20
D 11:56:58.4185427 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=ATTACKING value=1
D 11:56:58.4195428 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_ACTION
D 11:56:58.4205429 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_COMBAT
D 11:56:58.4215429 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_OPTIONS_PLAYED_THIS_TURN value=1
D 11:56:58.4225430 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=DEFENDING value=1
D 11:56:58.4235430 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=PREDAMAGE value=4
D 11:56:58.4245431 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=PREDAMAGE value=0
D 11:56:58.4255431 GameState.DebugPrintPower() -     META_DATA - Meta=META_DAMAGE Data=4 Info=1
D 11:56:58.4265432 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=LAST_AFFECTED_BY value=36
D 11:56:58.4275433 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=DAMAGE value=4
D 11:56:58.4285433 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=PREDAMAGE value=1
D 11:56:58.4295434 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=PREDAMAGE value=0
D 11:56:58.4305434 GameState.DebugPrintPower() -     META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 11:56:58.4315435 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=LAST_AFFECTED_BY value=20
D 11:56:58.4325435 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=DAMAGE value=2
D 11:56:58.4335436 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] SubType=TRIGGER Index=0 Target=0
D 11:56:58.4345437 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[id=17 cardId= type=INVALID zone=DECK zonePos=0 player=1] tag=ZONE value=HAND
D 11:56:58.4355437 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[id=17 cardId= type=INVALID zone=DECK zonePos=0 player=1] tag=ZONE_POSITION value=8
D 11:56:58.4365438 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_CARDS_DRAWN_THIS_TURN value=2
D 11:56:58.4375438 GameState.DebugPrintPower() -     ACTION_END
D 11:56:58.4385439 GameState.DebugPrintPower() -     ACTION_START Entity=Adys SubType=TRIGGER Index=-1 Target=0
D 11:56:58.4395439 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=PREDAMAGE value=1
D 11:56:58.4405440 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=PREDAMAGE value=0
D 11:56:58.4415441 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 11:56:58.4415441 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=DAMAGE value=2
D 11:56:58.4425441 GameState.DebugPrintPower() -     ACTION_END
D 11:56:58.4435442 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=NUM_ATTACKS_THIS_TURN value=1
D 11:56:58.4445442 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=EXHAUSTED value=1
D 11:56:58.4455443 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=PROPOSED_ATTACKER value=0
D 11:56:58.4465443 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=PROPOSED_DEFENDER value=0
D 11:56:58.4475444 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=ATTACKING value=0
D 11:56:58.4485445 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=DEFENDING value=0
D 11:56:58.4495445 GameState.DebugPrintPower() - ACTION_END
D 11:56:58.4505446 GameState.DebugPrintPower() - ACTION_START Entity=GameEntity SubType=DEATHS Index=0 Target=0
D 11:56:58.4515446 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=334 value=0
D 11:56:58.4515446 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=ZONE value=GRAVEYARD
D 11:56:58.4525447 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=IGNORE_DAMAGE value=1
D 11:56:58.4535447 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=DAMAGE value=0
D 11:56:58.4545448 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=IGNORE_DAMAGE_OFF value=1
D 11:56:58.4555449 GameState.DebugPrintPower() -     TAG_CHANGE Entity=culinko tag=NUM_MINIONS_PLAYER_KILLED_THIS_TURN value=1
D 11:56:58.4565449 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NUM_MINIONS_KILLED_THIS_TURN value=1
D 11:56:58.4575450 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=EXHAUSTED value=0
D 11:56:58.4585450 GameState.DebugPrintPower() -     TAG_CHANGE Entity=culinko tag=NUM_FRIENDLY_MINIONS_THAT_DIED_THIS_TURN value=1
D 11:56:58.4595451 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=ZONE value=GRAVEYARD
D 11:56:58.4605451 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=IGNORE_DAMAGE value=1
D 11:56:58.4625453 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=DAMAGE value=0
D 11:56:58.4635453 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=IGNORE_DAMAGE_OFF value=1
D 11:56:58.4645454 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=ZONE_POSITION value=0
D 11:56:58.4655454 GameState.DebugPrintPower() - ACTION_END
D 11:56:58.4665455 GameState.DebugPrintPower() - TAG_CHANGE Entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2] tag=ATK value=0
D 11:56:58.4675455 GameState.DebugPrintPower() - TAG_CHANGE Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=IGNORE_DAMAGE value=0
D 11:56:58.4685456 GameState.DebugPrintPower() - ACTION_START Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] SubType=TRIGGER Index=0 Target=0
D 11:56:58.4695457 GameState.DebugPrintPower() - ACTION_END
D 11:56:58.4695457 GameState.DebugPrintPower() - TAG_CHANGE Entity=[name=Death's Bite id=67 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=IGNORE_DAMAGE_OFF value=0
D 11:56:58.4705457 GameState.DebugPrintPower() - TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=IGNORE_DAMAGE value=0
D 11:56:58.4715458 GameState.DebugPrintPower() - TAG_CHANGE Entity=[name=Acolyte of Pain id=20 zone=PLAY zonePos=1 cardId=EX1_007 player=1] tag=IGNORE_DAMAGE_OFF value=0
D 11:56:58.4725458 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_ACTION
D 11:56:58.4735459 GameState.DebugPrintPower() - ACTION_START Entity=Adys SubType=TRIGGER Index=-1 Target=0
D 11:56:58.4745459 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_END
D 11:56:58.4755460 GameState.DebugPrintPower() - ACTION_END
```