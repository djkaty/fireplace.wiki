Draws into 2 fatigue damage

```
D 07:06:45.2040900 GameState.SendOption() - selectedOption=0 selectedSubOption=-1 selectedTarget=0 selectedPosition=0
D 07:06:45.6540020 GameState.DebugPrintPowerList() - Count=50
D 07:06:45.6543150 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_END
D 07:06:45.6546860 GameState.DebugPrintPower() - ACTION_START Entity=Adys SubType=TRIGGER Index=-1 Target=0
D 07:06:45.6550700 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_CLEANUP
D 07:06:45.6554560 GameState.DebugPrintPower() - ACTION_END
D 07:06:45.6557490 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_CLEANUP
D 07:06:45.6561200 GameState.DebugPrintPower() - ACTION_START Entity=Adys SubType=TRIGGER Index=-1 Target=0
D 07:06:45.6564930 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_NEXT
D 07:06:45.6568680 GameState.DebugPrintPower() - ACTION_END
D 07:06:45.6571570 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_NEXT
D 07:06:45.6575200 GameState.DebugPrintPower() - ACTION_START Entity=GameEntity SubType=TRIGGER Index=-1 Target=0
D 07:06:45.6579010 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_TURNS_LEFT value=0
D 07:06:45.6582670 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_TURNS_LEFT value=1
D 07:06:45.6586310 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=CURRENT_PLAYER value=0
D 07:06:45.6590320 GameState.DebugPrintPower() -     TAG_CHANGE Entity=thewizzer tag=CURRENT_PLAYER value=1
D 07:06:45.6594080 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=TURN value=23
D 07:06:45.6597850 GameState.DebugPrintPower() -     TAG_CHANGE Entity=thewizzer tag=TURN_START value=1428383199
D 07:06:45.6601700 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_READY
D 07:06:45.6605510 GameState.DebugPrintPower() - ACTION_END
D 07:06:45.6608420 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_READY
D 07:06:45.6612080 GameState.DebugPrintPower() - ACTION_START Entity=thewizzer SubType=TRIGGER Index=-1 Target=0
D 07:06:45.6616020 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Anduin Wrynn id=4 zone=PLAY zonePos=0 cardId=HERO_09 player=1] tag=NUM_TURNS_IN_PLAY value=12
D 07:06:45.6620930 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Lesser Heal id=5 zone=PLAY zonePos=0 cardId=CS1h_001 player=1] tag=NUM_TURNS_IN_PLAY value=12
D 07:06:45.6625790 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Northshire Cleric id=32 zone=PLAY zonePos=1 cardId=CS2_235 player=1] tag=NUM_TURNS_IN_PLAY value=10
D 07:06:45.6630720 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Northshire Cleric id=18 zone=PLAY zonePos=2 cardId=CS2_235 player=1] tag=NUM_TURNS_IN_PLAY value=6
D 07:06:45.6635620 GameState.DebugPrintPower() -     TAG_CHANGE Entity=thewizzer tag=RESOURCES_USED value=0
D 07:06:45.6639350 GameState.DebugPrintPower() -     TAG_CHANGE Entity=thewizzer tag=NUM_OPTIONS_PLAYED_THIS_TURN value=0
D 07:06:45.6643360 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Lesser Heal id=5 zone=PLAY zonePos=0 cardId=CS1h_001 player=1] tag=EXHAUSTED value=0
D 07:06:45.6648020 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_START_TRIGGERS
D 07:06:45.6652000 GameState.DebugPrintPower() - ACTION_END
D 07:06:45.6654910 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_START_TRIGGERS
D 07:06:45.6658710 GameState.DebugPrintPower() - ACTION_START Entity=thewizzer SubType=TRIGGER Index=-1 Target=0
D 07:06:45.6662510 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_START
D 07:06:45.6666270 GameState.DebugPrintPower() - ACTION_END
D 07:06:45.6669140 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_START
D 07:06:45.6672780 GameState.DebugPrintPower() - ACTION_START Entity=thewizzer SubType=TRIGGER Index=-1 Target=0
D 07:06:45.6676700 GameState.DebugPrintPower() -     ACTION_START Entity=GameEntity SubType=FATIGUE Index=0 Target=0
D 07:06:45.6680600 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=1
D 07:06:45.6684230 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Anduin Wrynn id=4 zone=PLAY zonePos=0 cardId=HERO_09 player=1] tag=FATIGUE value=2
D 07:06:45.6689010 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Anduin Wrynn id=4 zone=PLAY zonePos=0 cardId=HERO_09 player=1] tag=PREDAMAGE value=2
D 07:06:45.6694000 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Anduin Wrynn id=4 zone=PLAY zonePos=0 cardId=HERO_09 player=1] tag=PREDAMAGE value=0
D 07:06:45.6698720 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=2 Info=1
D 07:06:45.6702330 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Anduin Wrynn id=4 zone=PLAY zonePos=0 cardId=HERO_09 player=1] tag=DAMAGE value=3
D 07:06:45.6706950 GameState.DebugPrintPower() -     ACTION_END
D 07:06:45.6709880 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_ACTION
D 07:06:45.6713690 GameState.DebugPrintPower() - ACTION_END
D 07:06:45.6716620 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_ACTION
D 07:06:45.6720320 GameState.DebugPrintPower() - ACTION_START Entity=thewizzer SubType=TRIGGER Index=-1 Target=0
D 07:06:45.6724140 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_END
D 07:06:45.6727860 GameState.DebugPrintPower() - ACTION_END
D 07:06:45.6730710 GameState.DebugPrintPower() - TAG_CHANGE Entity=thewizzer tag=NUM_OPTIONS value=14
```