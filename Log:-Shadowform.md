Playing Shadowform
```
D 16:44:28.1343060 GameState.SendOption() - selectedOption=4 selectedSubOption=-1 selectedTarget=0 selectedPosition=0
D 16:44:28.3159240 GameState.DebugPrintPowerList() - Count=17
D 16:44:28.3162320 GameState.DebugPrintPower() - ACTION_START Entity=[name=Shadowform id=18 zone=HAND zonePos=8 cardId=EX1_625 player=1] SubType=PLAY Index=0 Target=0
D 16:44:28.3167090 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=RESOURCES_USED value=3
D 16:44:28.3170810 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_CARDS_PLAYED_THIS_TURN value=1
D 16:44:28.3174700 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shadowform id=18 zone=HAND zonePos=8 cardId=EX1_625 player=1] tag=ZONE value=PLAY
D 16:44:28.3179320 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shadowform id=18 zone=HAND zonePos=8 cardId=EX1_625 player=1] tag=ZONE_POSITION value=0
D 16:44:28.3184090 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shadowform id=18 zone=HAND zonePos=8 cardId=EX1_625 player=1] tag=JUST_PLAYED value=1
D 16:44:28.3188760 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=LAST_CARD_PLAYED value=18
D 16:44:28.3192470 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Shadowform id=18 zone=HAND zonePos=8 cardId=EX1_625 player=1] SubType=POWER Index=-1 Target=0
D 16:44:28.3197290 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=72 CardID=EX1_625t
D 16:44:28.3200860 GameState.DebugPrintPower() -             tag=COST value=2
D 16:44:28.3204070 GameState.DebugPrintPower() -             tag=ZONE value=PLAY
D 16:44:28.3207290 GameState.DebugPrintPower() -             tag=CONTROLLER value=1
D 16:44:28.3210540 GameState.DebugPrintPower() -             tag=ENTITY_ID value=72
D 16:44:28.3213840 GameState.DebugPrintPower() -             tag=CARDTYPE value=HERO_POWER
D 16:44:28.3217220 GameState.DebugPrintPower() -             tag=CREATOR value=18
D 16:44:28.3220760 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Lesser Heal id=5 zone=PLAY zonePos=0 cardId=CS1h_001 player=1] tag=ZONE value=SETASIDE
D 16:44:28.3225620 GameState.DebugPrintPower() -         TAG_CHANGE Entity=72 tag=ZONE_POSITION value=2
D 16:44:28.3229240 GameState.DebugPrintPower() -     ACTION_END
D 16:44:28.3232210 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shadowform id=18 zone=HAND zonePos=8 cardId=EX1_625 player=1] tag=ZONE value=GRAVEYARD
D 16:44:28.3236940 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=COMBO_ACTIVE value=1
D 16:44:28.3240520 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_OPTIONS_PLAYED_THIS_TURN value=1
D 16:44:28.3244330 GameState.DebugPrintPower() - ACTION_END
D 16:44:28.3247180 GameState.DebugPrintPower() - TAG_CHANGE Entity=Adys tag=NUM_OPTIONS value=3
D 16:44:28.3253180 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=145
D 16:44:28.3256830 PowerProcessor.DoTaskListForCard() - actionStart has unhandled SubType PLAY for sourceEntity [name=Shadowform id=18 zone=HAND zonePos=8 cardId=EX1_625 player=1]
D 16:44:28.3348080 GameState.DebugPrintOptions() - id=14
D 16:44:28.3350980 GameState.DebugPrintOptions() -   option 0 type=END_TURN mainEntity=
D 16:44:28.3354510 GameState.DebugPrintOptions() -   option 1 type=POWER mainEntity=[name=Circle of Healing id=70 zone=HAND zonePos=5 cardId=EX1_621 player=1]
D 16:44:28.3361580 GameState.DebugPrintOptions() -   option 2 type=POWER mainEntity=[name=Jungle Panther id=19 zone=PLAY zonePos=1 cardId=EX1_017 player=1]
D 16:44:28.3367110 GameState.DebugPrintOptions() -     target 0 entity=[name=Anduin Wrynn id=36 zone=PLAY zonePos=0 cardId=HERO_09 player=2]
D 16:44:28.3371490 GameState.DebugPrintOptions() -     target 1 entity=[name=Gnomish Inventor id=58 zone=PLAY zonePos=1 cardId=CS2_147 player=2]
D 16:44:28.3479550 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=145
D 16:44:28.3508830 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=146
```

Playing it again:

```
D 16:45:21.6773130 GameState.SendOption() - selectedOption=8 selectedSubOption=-1 selectedTarget=0 selectedPosition=0
D 16:45:21.9610730 GameState.DebugPrintPowerList() - Count=18
D 16:45:21.9613840 GameState.DebugPrintPower() - ACTION_START Entity=[name=Shadowform id=6 zone=HAND zonePos=10 cardId=EX1_625 player=1] SubType=PLAY Index=0 Target=0
D 16:45:21.9618610 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=RESOURCES_USED value=3
D 16:45:21.9622220 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_CARDS_PLAYED_THIS_TURN value=1
D 16:45:21.9626090 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shadowform id=6 zone=HAND zonePos=10 cardId=EX1_625 player=1] tag=ZONE value=PLAY
D 16:45:21.9630720 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shadowform id=6 zone=HAND zonePos=10 cardId=EX1_625 player=1] tag=ZONE_POSITION value=0
D 16:45:21.9635510 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shadowform id=6 zone=HAND zonePos=10 cardId=EX1_625 player=1] tag=JUST_PLAYED value=1
D 16:45:21.9640180 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=LAST_CARD_PLAYED value=6
D 16:45:21.9643860 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Shadowform id=6 zone=HAND zonePos=10 cardId=EX1_625 player=1] SubType=POWER Index=-1 Target=0
D 16:45:21.9648790 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=73 CardID=EX1_625t2
D 16:45:21.9652420 GameState.DebugPrintPower() -             tag=COST value=2
D 16:45:21.9655590 GameState.DebugPrintPower() -             tag=ZONE value=PLAY
D 16:45:21.9658800 GameState.DebugPrintPower() -             tag=CONTROLLER value=1
D 16:45:21.9662060 GameState.DebugPrintPower() -             tag=ENTITY_ID value=73
D 16:45:21.9665340 GameState.DebugPrintPower() -             tag=CARDTYPE value=HERO_POWER
D 16:45:21.9668760 GameState.DebugPrintPower() -             tag=CREATOR value=6
D 16:45:21.9672060 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Mind Spike id=72 zone=PLAY zonePos=2 cardId=EX1_625t player=1] tag=ZONE value=SETASIDE
D 16:45:21.9676890 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Mind Spike id=72 zone=PLAY zonePos=2 cardId=EX1_625t player=1] tag=ZONE_POSITION value=0
D 16:45:21.9681680 GameState.DebugPrintPower() -         TAG_CHANGE Entity=73 tag=ZONE_POSITION value=2
D 16:45:21.9685280 GameState.DebugPrintPower() -     ACTION_END
D 16:45:21.9688250 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Shadowform id=6 zone=HAND zonePos=10 cardId=EX1_625 player=1] tag=ZONE value=GRAVEYARD
D 16:45:21.9692920 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=COMBO_ACTIVE value=1
D 16:45:21.9696570 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_OPTIONS_PLAYED_THIS_TURN value=1
D 16:45:21.9700400 GameState.DebugPrintPower() - ACTION_END
D 16:45:21.9703310 GameState.DebugPrintPower() - TAG_CHANGE Entity=Adys tag=NUM_OPTIONS value=7
```