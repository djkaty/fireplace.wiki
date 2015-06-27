Using Sabotage on a Death's Bite and Grim Patron, regardless of order of play, works like this: The minion is targeted and set 'pending destroy', then the weapon is instantly destroyed and triggered, then the Spell Text Phase is over.

https://www.youtube.com/watch?v=DLJ6G7fsq-I&t=0m00s


```
D 20:52:07.0158503 GameState.DebugPrintPower() - ACTION_START Entity=[name=Sabotage id=25 zone=HAND zonePos=2 cardId=GVG_047 player=1] SubType=PLAY Index=0 Target=0
D 20:52:07.0178504 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Patashu tag=RESOURCES_USED value=4
D 20:52:07.0188505 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Patashu tag=NUM_CARDS_PLAYED_THIS_TURN value=2
D 20:52:07.0198506 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Loot Hoarder id=17 zone=HAND zonePos=8 cardId=EX1_096 player=1] tag=ZONE_POSITION value=7
D 20:52:07.0208506 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Conceal id=35 zone=HAND zonePos=7 cardId=EX1_128 player=1] tag=ZONE_POSITION value=6
D 20:52:07.0228507 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Novice Engineer id=18 zone=HAND zonePos=6 cardId=EX1_015 player=1] tag=ZONE_POSITION value=5
D 20:52:07.0238508 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Deadly Poison id=13 zone=HAND zonePos=5 cardId=CS2_074 player=1] tag=ZONE_POSITION value=4
D 20:52:07.0248508 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Sinister Strike id=29 zone=HAND zonePos=4 cardId=CS2_075 player=1] tag=ZONE_POSITION value=3
D 20:52:07.0258509 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Coldlight Oracle id=34 zone=HAND zonePos=3 cardId=EX1_050 player=1] tag=ZONE_POSITION value=2
D 20:52:07.0268510 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Sabotage id=25 zone=HAND zonePos=2 cardId=GVG_047 player=1] tag=ZONE value=PLAY
D 20:52:07.0278510 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Sabotage id=25 zone=HAND zonePos=2 cardId=GVG_047 player=1] tag=ZONE_POSITION value=0
D 20:52:07.0298511 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Sabotage id=25 zone=HAND zonePos=2 cardId=GVG_047 player=1] tag=JUST_PLAYED value=1
D 20:52:07.0308512 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Patashu tag=LAST_CARD_PLAYED value=25
D 20:52:07.0318512 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Sabotage id=25 zone=HAND zonePos=2 cardId=GVG_047 player=1] SubType=POWER Index=-1 Target=0
D 20:52:07.0328513 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=1
D 20:52:07.0338514 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=TO_BE_DESTROYED value=1
D 20:52:07.0348514 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=1
D 20:52:07.0358515 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Death's Bite id=50 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=LAST_AFFECTED_BY value=25
D 20:52:07.0368515 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Death's Bite id=50 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=EXHAUSTED value=0
D 20:52:07.0378516 GameState.DebugPrintPower() -         TAG_CHANGE Entity=NightKev tag=334 value=0
D 20:52:07.0388516 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Death's Bite id=50 zone=PLAY zonePos=0 cardId=FP1_021 player=2] tag=ZONE value=GRAVEYARD
D 20:52:07.0398517 GameState.DebugPrintPower() -     ACTION_END
D 20:52:07.0398517 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Sabotage id=25 zone=HAND zonePos=2 cardId=GVG_047 player=1] tag=ZONE value=GRAVEYARD
D 20:52:07.0408518 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Death's Bite id=50 zone=PLAY zonePos=0 cardId=FP1_021 player=2] SubType=TRIGGER Index=0 Target=0
D 20:52:07.0418518 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=2
D 20:52:07.0428519 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=PREDAMAGE value=1
D 20:52:07.0438519 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=PREDAMAGE value=0
D 20:52:07.0458520 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 20:52:07.0468521 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=LAST_AFFECTED_BY value=50
D 20:52:07.0478522 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=DAMAGE value=1
D 20:52:07.0488522 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=PREDAMAGE value=1
D 20:52:07.0498523 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=PREDAMAGE value=0
D 20:52:07.0508523 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 20:52:07.0518524 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=LAST_AFFECTED_BY value=50
D 20:52:07.0528524 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=DAMAGE value=1
D 20:52:07.0538525 GameState.DebugPrintPower() -         ACTION_START Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] SubType=TRIGGER Index=0 Target=0
D 20:52:07.0548526 GameState.DebugPrintPower() -             FULL_ENTITY - Creating ID=74 CardID=BRM_019
D 20:52:07.0548526 GameState.DebugPrintPower() -                 tag=TRIGGER_VISUAL value=1
D 20:52:07.0558526 GameState.DebugPrintPower() -                 tag=EXHAUSTED value=1
D 20:52:07.0568527 GameState.DebugPrintPower() -                 tag=HEALTH value=3
D 20:52:07.0578527 GameState.DebugPrintPower() -                 tag=ATK value=3
D 20:52:07.0578527 GameState.DebugPrintPower() -                 tag=COST value=5
D 20:52:07.0588528 GameState.DebugPrintPower() -                 tag=ZONE value=PLAY
D 20:52:07.0598528 GameState.DebugPrintPower() -                 tag=CONTROLLER value=2
D 20:52:07.0608529 GameState.DebugPrintPower() -                 tag=ENTITY_ID value=74
D 20:52:07.0608529 GameState.DebugPrintPower() -                 tag=CARDTYPE value=MINION
D 20:52:07.0628530 GameState.DebugPrintPower() -                 tag=RARITY value=RARE
D 20:52:07.0638531 GameState.DebugPrintPower() -                 tag=ZONE_POSITION value=2
D 20:52:07.0638531 GameState.DebugPrintPower() -                 tag=CREATOR value=46
D 20:52:07.0648531 GameState.DebugPrintPower() -         ACTION_END
D 20:52:07.0658532 GameState.DebugPrintPower() -     ACTION_END
D 20:52:07.0668532 GameState.DebugPrintPower() -     TAG_CHANGE Entity=74 tag=AI_ONE_SHOT_KILL value=1
D 20:52:07.0668532 GameState.DebugPrintPower() -     ACTION_START Entity=GameEntity SubType=DEATHS Index=0 Target=0
D 20:52:07.0678533 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=TO_BE_DESTROYED value=0
D 20:52:07.0688534 GameState.DebugPrintPower() -         TAG_CHANGE Entity=NightKev tag=NUM_MINIONS_PLAYER_KILLED_THIS_TURN value=1
D 20:52:07.0698534 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=NUM_MINIONS_KILLED_THIS_TURN value=1
D 20:52:07.0708535 GameState.DebugPrintPower() -         TAG_CHANGE Entity=74 tag=ZONE_POSITION value=1
D 20:52:07.0718535 GameState.DebugPrintPower() -         TAG_CHANGE Entity=NightKev tag=NUM_FRIENDLY_MINIONS_THAT_DIED_THIS_TURN value=1
D 20:52:07.0728536 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=ZONE value=GRAVEYARD
D 20:52:07.0738536 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=IGNORE_DAMAGE value=1
D 20:52:07.0748537 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=DAMAGE value=0
D 20:52:07.0758538 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=IGNORE_DAMAGE_OFF value=1
D 20:52:07.0768538 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=ZONE_POSITION value=0
D 20:52:07.0778539 GameState.DebugPrintPower() -         TAG_CHANGE Entity=Patashu tag=NUM_MINIONS_PLAYER_KILLED_THIS_TURN value=1
D 20:52:07.0788539 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=NUM_MINIONS_KILLED_THIS_TURN value=2
D 20:52:07.0798540 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=EXHAUSTED value=0
D 20:52:07.0808540 GameState.DebugPrintPower() -         TAG_CHANGE Entity=Patashu tag=NUM_FRIENDLY_MINIONS_THAT_DIED_THIS_TURN value=1
D 20:52:07.0818541 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=ZONE value=GRAVEYARD
D 20:52:07.0828542 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=IGNORE_DAMAGE value=1
D 20:52:07.0838542 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=DAMAGE value=0
D 20:52:07.0848543 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=IGNORE_DAMAGE_OFF value=1
D 20:52:07.0858543 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=ZONE_POSITION value=0
D 20:52:07.0868544 GameState.DebugPrintPower() -     ACTION_END
D 20:52:07.0878545 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=AI_ONE_SHOT_KILL value=0
D 20:52:07.0888545 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=IGNORE_DAMAGE value=0
D 20:52:07.0898546 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Grim Patron id=46 zone=PLAY zonePos=1 cardId=BRM_019 player=2] tag=IGNORE_DAMAGE_OFF value=0
D 20:52:07.0908546 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=IGNORE_DAMAGE value=0
D 20:52:07.0918547 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Wisp id=10 zone=PLAY zonePos=1 cardId=CS2_231 player=1] tag=IGNORE_DAMAGE_OFF value=0
D 20:52:07.1068555 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Patashu tag=NUM_OPTIONS_PLAYED_THIS_TURN value=2
D 20:52:07.1078556 GameState.DebugPrintPower() - ACTION_END
D 20:52:07.1088557 GameState.DebugPrintPower() - TAG_CHANGE Entity=Patashu tag=NUM_OPTIONS value=10
D 20:52:07.1098557 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=300
D 20:52:07.1108558 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=300
D 20:52:07.1118558 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=301
D 20:52:07.1128559 PowerProcessor.DoTaskListForCard() - actionStart has unhandled SubType PLAY for sourceEntity [name=Sabotage id=25 zone=HAND zonePos=2 cardId=GVG_047 player=1]
D 20:52:07.1398574 GameState.DebugPrintOptions() - id=28
D 20:52:07.1408575 GameState.DebugPrintOptions() -   option 0 type=END_TURN mainEntity=
D 20:52:07.1418575 GameState.DebugPrintOptions() -   option 1 type=POWER mainEntity=[name=Bloodmage Thalnos id=6 zone=HAND zonePos=1 cardId=EX1_012 player=1]
D 20:52:07.1428576 GameState.DebugPrintOptions() -   option 2 type=POWER mainEntity=[name=Coldlight Oracle id=34 zone=HAND zonePos=2 cardId=EX1_050 player=1]
D 20:52:07.1438577 GameState.DebugPrintOptions() -   option 3 type=POWER mainEntity=[name=Sinister Strike id=29 zone=HAND zonePos=3 cardId=CS2_075 player=1]
D 20:52:07.1458578 GameState.DebugPrintOptions() -   option 4 type=POWER mainEntity=[name=Deadly Poison id=13 zone=HAND zonePos=4 cardId=CS2_074 player=1]
D 20:52:07.1468578 GameState.DebugPrintOptions() -   option 5 type=POWER mainEntity=[name=Novice Engineer id=18 zone=HAND zonePos=5 cardId=EX1_015 player=1]
D 20:52:07.1478579 GameState.DebugPrintOptions() -   option 6 type=POWER mainEntity=[name=Conceal id=35 zone=HAND zonePos=6 cardId=EX1_128 player=1]
D 20:52:07.1488579 GameState.DebugPrintOptions() -   option 7 type=POWER mainEntity=[name=Loot Hoarder id=17 zone=HAND zonePos=7 cardId=EX1_096 player=1]
D 20:52:07.1508581 GameState.DebugPrintOptions() -   option 8 type=POWER mainEntity=[name=Valeera Sanguinar id=4 zone=PLAY zonePos=0 cardId=HERO_03 player=1]
D 20:52:07.1518581 GameState.DebugPrintOptions() -     target 0 entity=[name=Garrosh Hellscream id=36 zone=PLAY zonePos=0 cardId=HERO_01 player=2]
D 20:52:07.1528582 GameState.DebugPrintOptions() -     target 1 entity=[name=Grim Patron id=74 zone=PLAY zonePos=2 cardId=BRM_019 player=2]
D 20:52:07.1538582 GameState.DebugPrintOptions() -   option 9 type=POWER mainEntity=[name=Dagger Mastery id=5 zone=PLAY zonePos=0 cardId=CS2_083b player=1]
D 20:52:07.1588585 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=301
D 20:52:07.1638588 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=302
D 20:52:08.2769225 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=302
D 20:52:08.2809227 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=303
D 20:52:08.2819227 PowerProcessor.DoTaskListForCard() - actionStart has unhandled SubType PLAY for sourceEntity [name=Sabotage id=25 zone=PLAY zonePos=0 cardId=GVG_047 player=1]
D 20:52:08.3059241 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=303
D 20:52:08.3259253 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=304
D 20:52:09.4419891 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=304
D 20:52:09.4619902 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=305
D 20:52:11.3760997 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=305
D 20:52:11.3911006 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=306
D 20:52:11.3921006 TriggerSpellController1 (TriggerSpellController).InitTriggerSpell() - FAILED to add targets to spell for [name=Death's Bite id=50 zone=GRAVEYARD zonePos=0 cardId=FP1_021 player=2]
D 20:52:11.3931007 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=306
D 20:52:11.3941008 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=307
D 20:52:11.3951008 PowerProcessor.DoTaskListForCard() - actionStart has unhandled SubType PLAY for sourceEntity [name=Sabotage id=25 zone=GRAVEYARD zonePos=0 cardId=GVG_047 player=1]
D 20:52:11.3961009 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=307
D 20:52:11.3971009 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=308
D 20:52:11.4921064 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=308
D 20:52:11.5081073 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=309
D 20:52:11.5091073 PowerProcessor.DoTaskListForCard() - actionStart has unhandled SubType PLAY for sourceEntity [name=Sabotage id=25 zone=GRAVEYARD zonePos=0 cardId=GVG_047 player=1]
D 20:52:11.5101074 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=309
D 20:52:11.5111074 PowerProcessor.PrepareHistoryForCurrentTaskList() - m_currentTaskList=310
D 20:52:11.5121075 PowerProcessor.EndCurrentTaskList() - m_currentTaskList=310
D 20:52:16.1303717 GameState.DebugPrintPowerList() - Count=11
D 20:52:16.1313717 GameState.DebugPrintPower() - TAG_CHANGE Entity=Patashu tag=PLAYSTATE value=QUIT
D 20:52:16.1323718 GameState.DebugPrintPower() - TAG_CHANGE Entity=Patashu tag=PLAYSTATE value=LOSING
D 20:52:16.1333718 GameState.DebugPrintPower() - TAG_CHANGE Entity=Patashu tag=PLAYSTATE value=LOST
D 20:52:16.1343719 GameState.DebugPrintPower() - TAG_CHANGE Entity=NightKev tag=PLAYSTATE value=WON
D 20:52:16.1353719 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=FINAL_WRAPUP
D 20:52:16.1363720 GameState.DebugPrintPower() - TAG_CHANGE Entity=GameEntity tag=STEP value=FINAL_WRAPUP
D 20:52:16.1363720 GameState.DebugPrintPower() - ACTION_START Entity=GameEntity SubType=TRIGGER Index=-1 Target=0
D 20:52:16.1373721 GameState.DebugPrintPower() -     TAG_CHANGE Entity=GameEntity tag=NEXT_STEP value=FINAL_GAMEOVER
D 20:52:16.1383721 GameState.DebugPrintPower() - ACTION_END
```