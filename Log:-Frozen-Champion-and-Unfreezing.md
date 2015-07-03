It looks like unfreezing happens during MAIN_CLEANUP and Frozen Champion re-freezes during MAIN_NEXT.

===

```
D 20:52:33.7200088 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_END
D 20:52:33.7210089 GameState.DebugPrintPower() - ACTION_START Entity=culinko SubType=TRIGGER Index=-1 Target=0
D 20:52:33.7220089 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_CLEANUP
D 20:52:33.7230090 GameState.DebugPrintPower() - ACTION_END
D 20:52:33.7240090 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_CLEANUP
D 20:52:33.7250091 GameState.DebugPrintPower() - ACTION_START Entity=culinko SubType=TRIGGER Index=-1 Target=0
D 20:52:33.7260091 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Frozen Champion id=69 zone=PLAY zonePos=2 cardId=NAX14_03 player=1] tag=FROZEN value=0
D 20:52:33.7270092 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Northshire Cleric id=8 zone=PLAY zonePos=3 cardId=CS2_235 player=1] tag=FROZEN value=0
D 20:52:33.7290093 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Novice Engineer id=27 zone=PLAY zonePos=1 cardId=EX1_015 player=1] tag=JUST_PLAYED value=0
D 20:52:33.7310094 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_NEXT
D 20:52:33.7320095 GameState.DebugPrintPower() - ACTION_END
D 20:52:33.7340096 GameState.DebugPrintPower() - TAG_CHANGE Entity=[name=Frozen Champion id=69 zone=PLAY zonePos=2 cardId=NAX14_03 player=1] tag=FROZEN value=1
D 20:52:33.7350097 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_NEXT
D 20:52:33.7370098 GameState.DebugPrintPower() - ACTION_START Entity=GameEntity SubType=TRIGGER Index=-1 Target=0
D 20:52:33.7380098 GameState.DebugPrintPower() -     TAG_CHANGE Entity=culinko tag=NUM_TURNS_LEFT value=0
D 20:52:33.7390099 GameState.DebugPrintPower() -     TAG_CHANGE Entity=culinko tag=NUM_TURNS_LEFT value=1
D 20:52:33.7400099 GameState.DebugPrintPower() -     TAG_CHANGE Entity=culinko tag=CURRENT_PLAYER value=0
D 20:52:33.7410100 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=CURRENT_PLAYER value=1
D 20:52:33.7420101 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=TURN value=4
D 20:52:33.7430101 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_READY
D 20:52:33.7440102 GameState.DebugPrintPower() - ACTION_END
D 20:52:33.7450102 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_READY
D 20:52:33.7460103 GameState.DebugPrintPower() - ACTION_START Entity=Sapphiron SubType=TRIGGER Index=-1 Target=0
D 20:52:33.7460103 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Sapphiron id=36 zone=PLAY zonePos=0 cardId=NAX14_01 player=2] tag=NUM_TURNS_IN_PLAY value=2
D 20:52:33.7480104 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Frost Breath id=37 zone=PLAY zonePos=0 cardId=NAX14_02 player=2] tag=NUM_TURNS_IN_PLAY value=2
D 20:52:33.7490105 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=RESOURCES value=2
D 20:52:33.7500105 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=RESOURCES_USED value=0
D 20:52:33.7510106 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=COMBO_ACTIVE value=0
D 20:52:33.7520106 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=NUM_CARDS_PLAYED_THIS_TURN value=0
D 20:52:33.7530107 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=NUM_OPTIONS_PLAYED_THIS_TURN value=0
D 20:52:33.7540107 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Frost Breath id=37 zone=PLAY zonePos=0 cardId=NAX14_02 player=2] tag=EXHAUSTED value=0
D 20:52:33.7550108 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=NUM_CARDS_DRAWN_THIS_TURN value=0
D 20:52:33.7560109 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_START_TRIGGERS
D 20:52:33.7570109 GameState.DebugPrintPower() - ACTION_END
D 20:52:33.7580110 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_START_TRIGGERS
D 20:52:33.7580110 GameState.DebugPrintPower() - ACTION_START Entity=Sapphiron SubType=TRIGGER Index=-1 Target=0
D 20:52:33.7590110 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_START
D 20:52:33.7600111 GameState.DebugPrintPower() - ACTION_END
D 20:52:33.7610111 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_START
D 20:52:33.7620112 GameState.DebugPrintPower() - ACTION_START Entity=Sapphiron SubType=TRIGGER Index=-1 Target=0
D 20:52:33.7620112 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[id=39 cardId= type=INVALID zone=DECK zonePos=0 player=2] tag=ZONE value=HAND
D 20:52:33.7630113 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[id=39 cardId= type=INVALID zone=DECK zonePos=0 player=2] tag=ZONE_POSITION value=6
D 20:52:33.7650114 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=NUM_CARDS_DRAWN_THIS_TURN value=1
D 20:52:33.7660114 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=HEROPOWER_ACTIVATIONS_THIS_TURN value=0
D 20:52:33.7660114 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_ACTION
D 20:52:33.7670115 GameState.DebugPrintPower() - ACTION_END
D 20:52:33.7680115 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=MAIN_ACTION
D 20:52:33.7690116 GameState.DebugPrintPower() - ACTION_START Entity=Sapphiron SubType=TRIGGER Index=-1 Target=0
D 20:52:33.7700117 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=MAIN_END
D 20:52:33.7710117 GameState.DebugPrintPower() - ACTION_END
D 20:52:33.7710117 GameState.DebugPrintPower() - TAG_CHANGE Entity=Sapphiron tag=NUM_OPTIONS value=4
D 20:52:33.7750119 GameState.DebugPrintPowerList() - Count=15
D 20:52:33.7760120 GameState.DebugPrintPower() - ACTION_START Entity=[name=Frost Breath id=37 zone=PLAY zonePos=0 cardId=NAX14_02 player=2] SubType=PLAY Index=0 Target=0
D 20:52:33.7780121 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Frost Breath id=37 zone=PLAY zonePos=0 cardId=NAX14_02 player=2] SubType=POWER Index=-1 Target=0
D 20:52:33.7800122 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=MISSION_EVENT value=1
D 20:52:33.7810123 GameState.DebugPrintPower() -     ACTION_END
D 20:52:33.7820123 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=HEROPOWER_ACTIVATIONS_THIS_TURN value=1
D 20:52:33.7830124 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Frost Breath id=37 zone=PLAY zonePos=0 cardId=NAX14_02 player=2] tag=EXHAUSTED value=1
D 20:52:33.7850125 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Frost Breath id=37 zone=PLAY zonePos=0 cardId=NAX14_02 player=2] SubType=TRIGGER Index=0 Target=0
D 20:52:33.7860126 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=MISSION_EVENT value=0
D 20:52:33.7880127 GameState.DebugPrintPower() -     ACTION_END
D 20:52:33.7890127 GameState.DebugPrintPower() -     ACTION_START Entity=Sapphiron SubType=TRIGGER Index=-1 Target=0
D 20:52:33.7900128 GameState.DebugPrintPower() -         TAG_CHANGE Entity=Sapphiron tag=NUM_TIMES_HERO_POWER_USED_THIS_GAME value=2
D 20:52:33.7920129 GameState.DebugPrintPower() -     ACTION_END
D 20:52:33.7930130 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Sapphiron tag=NUM_OPTIONS_PLAYED_THIS_TURN value=1
D 20:52:33.7940130 GameState.DebugPrintPower() - ACTION_END
```