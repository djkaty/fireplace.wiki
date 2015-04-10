Innkeeper procing Ice Block by attacking with Dragonling Mechanic

```
D 09:14:53.3832720 GameState.DebugPrintPower() - ACTION_START Entity=[name=Dragonling Mechanic id=47 zone=PLAY zonePos=1 cardId=EX1_025 player=2] SubType=ATTACK Index=-1 Target=[name=Jaina Proudmoore id=4 zone=PLAY zonePos=0 cardId=HERO_08 player=1]
D 09:14:53.3839680 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=PROPOSED_ATTACKER value=47
D 09:14:53.3843940 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=PROPOSED_DEFENDER value=4
D 09:14:53.3854920 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Dragonling Mechanic id=47 zone=PLAY zonePos=1 cardId=EX1_025 player=2] tag=ATTACKING value=1
D 09:14:53.3860520 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_ACTION
D 09:14:53.3864410 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_COMBAT
D 09:14:53.3868210 GameState.DebugPrintPower() -     TAG_CHANGE Entity=The Innkeeper tag=NUM_OPTIONS_PLAYED_THIS_TURN value=3
D 09:14:53.3872530 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Jaina Proudmoore id=4 zone=PLAY zonePos=0 cardId=HERO_08 player=1] tag=DEFENDING value=1
D 09:14:53.3877490 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Jaina Proudmoore id=4 zone=PLAY zonePos=0 cardId=HERO_08 player=1] tag=PREDAMAGE value=4
D 09:14:53.3882860 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Ice Block id=10 zone=SECRET zonePos=0 cardId=EX1_295 player=1] SubType=TRIGGER Index=0 Target=0
D 09:14:53.3888290 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Jaina Proudmoore id=4 zone=PLAY zonePos=0 cardId=HERO_08 player=1] tag=PREDAMAGE value=0
D 09:14:53.3896840 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=95 CardID=EX1_295o
D 09:14:53.3902420 GameState.DebugPrintPower() -             tag=ZONE value=SETASIDE
D 09:14:53.3907480 GameState.DebugPrintPower() -             tag=CONTROLLER value=1
D 09:14:53.3912640 GameState.DebugPrintPower() -             tag=ENTITY_ID value=95
D 09:14:53.3917980 GameState.DebugPrintPower() -             tag=CARDTYPE value=ENCHANTMENT
D 09:14:53.3923330 GameState.DebugPrintPower() -             tag=CREATOR value=10
D 09:14:53.3928420 GameState.DebugPrintPower() -             tag=338 value=1
D 09:14:53.3933420 GameState.DebugPrintPower() -         TAG_CHANGE Entity=95 tag=ATTACHED value=4
D 09:14:53.3939340 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Jaina Proudmoore id=4 zone=PLAY zonePos=0 cardId=HERO_08 player=1] tag=338 value=1
D 09:14:53.3945970 GameState.DebugPrintPower() -         TAG_CHANGE Entity=95 tag=ZONE value=PLAY
D 09:14:53.3949890 GameState.DebugPrintPower() -     ACTION_END
D 09:14:53.3953130 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Ice Block id=10 zone=SECRET zonePos=0 cardId=EX1_295 player=1] tag=ZONE value=GRAVEYARD
D 09:14:53.3958260 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Dragonling Mechanic id=47 zone=PLAY zonePos=1 cardId=EX1_025 player=2] tag=NUM_ATTACKS_THIS_TURN value=1
D 09:14:53.3963670 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Dragonling Mechanic id=47 zone=PLAY zonePos=1 cardId=EX1_025 player=2] tag=EXHAUSTED value=1
D 09:14:53.3968810 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=PROPOSED_ATTACKER value=0
D 09:14:53.3972930 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=PROPOSED_DEFENDER value=0
D 09:14:53.3977080 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Dragonling Mechanic id=47 zone=PLAY zonePos=1 cardId=EX1_025 player=2] tag=ATTACKING value=0
D 09:14:53.3982440 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Jaina Proudmoore id=4 zone=PLAY zonePos=0 cardId=HERO_08 player=1] tag=DEFENDING value=0
D 09:14:53.3987500 GameState.DebugPrintPower() - ACTION_END
D 09:14:53.3990650 GameState.DebugPrintPower() - TAG_CHANGE Entity=[name=Jaina Proudmoore id=4 zone=PLAY zonePos=0 cardId=HERO_08 player=1] tag=CANT_BE_DAMAGED value=1
D 09:14:53.3999100 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_ACTION
D 09:14:53.4004680 GameState.DebugPrintPower() - ACTION_START Entity=The Innkeeper SubType=TRIGGER Index=-1 Target=0
D 09:14:53.4009050 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_END
D 09:14:53.4013070 GameState.DebugPrintPower() - ACTION_END
D 09:14:53.4016230 GameState.DebugPrintPower() - TAG_CHANGE Entity=The Innkeeper tag=NUM_OPTIONS value=1
D 09:14:53.7987600 GameState.DebugPrintPowerList() - Count=61
D 09:14:53.7991080 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_END
D 09:14:53.7994940 GameState.DebugPrintPower() - ACTION_START Entity=The Innkeeper SubType=TRIGGER Index=-1 Target=0
D 09:14:53.7999040 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_CLEANUP
D 09:14:53.8003020 GameState.DebugPrintPower() - ACTION_END
D 09:14:53.8007100 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_CLEANUP
D 09:14:53.8013540 GameState.DebugPrintPower() - ACTION_START Entity=[name=Ice Block id=95 zone=SETASIDE zonePos=0 cardId=EX1_295o player=1] SubType=TRIGGER Index=-1 Target=0
D 09:14:53.8019150 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Ice Block id=95 zone=SETASIDE zonePos=0 cardId=EX1_295o player=1] tag=LAST_AFFECTED_BY value=95
D 09:14:53.8024550 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Ice Block id=95 zone=SETASIDE zonePos=0 cardId=EX1_295o player=1] tag=ZONE value=GRAVEYARD
D 09:14:53.8031070 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Jaina Proudmoore id=4 zone=PLAY zonePos=0 cardId=HERO_08 player=1] tag=338 value=0
D 09:14:53.8038820 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Ice Block id=95 zone=SETASIDE zonePos=0 cardId=EX1_295o player=1] tag=ATTACHED value=0
D 09:14:53.8046570 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Jaina Proudmoore id=4 zone=PLAY zonePos=0 cardId=HERO_08 player=1] tag=CANT_BE_DAMAGED value=0
D 09:14:53.8054210 GameState.DebugPrintPower() - ACTION_END
```