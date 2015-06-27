Acolyte of Pain, Acolyte of Pain, Death's Bite is played (see side-bar for proof of order), then Blade Flurry is cast. Both the Blade Flurry AoE and Death's Bite Deathrattle hit the Acolytes of Pain, thus each one draws two cards.

https://www.youtube.com/watch?v=DLJ6G7fsq-I&t=0m34s

```
D 11:25:28.2634321 GameState.DebugPrintPower() - ACTION_START Entity=[name=Blade Flurry id=104 zone=HAND zonePos=7 cardId=CS2_233 player=1] SubType=PLAY Index=0 Target=0
D 11:25:28.2644321 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=RESOURCES_USED value=6
D 11:25:28.2654322 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_CARDS_PLAYED_THIS_TURN value=2
D 11:25:28.2664322 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Nat Pagle id=34 zone=HAND zonePos=8 cardId=EX1_557 player=1] tag=ZONE_POSITION value=7
D 11:25:28.2674323 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Blade Flurry id=104 zone=HAND zonePos=7 cardId=CS2_233 player=1] tag=ZONE value=PLAY
D 11:25:28.2684323 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Blade Flurry id=104 zone=HAND zonePos=7 cardId=CS2_233 player=1] tag=ZONE_POSITION value=0
D 11:25:28.2704325 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Blade Flurry id=104 zone=HAND zonePos=7 cardId=CS2_233 player=1] tag=JUST_PLAYED value=1
D 11:25:28.2714325 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=LAST_CARD_PLAYED value=104
D 11:25:28.2734326 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Lorewalker Cho id=31 zone=PLAY zonePos=1 cardId=EX1_100 player=1] SubType=TRIGGER Index=0 Target=0
D 11:25:28.2744327 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=106 CardID=CS2_233
D 11:25:28.2754327 GameState.DebugPrintPower() -             tag=COST value=2
D 11:25:28.2764328 GameState.DebugPrintPower() -             tag=ZONE value=HAND
D 11:25:28.2774329 GameState.DebugPrintPower() -             tag=CONTROLLER value=2
D 11:25:28.2774329 GameState.DebugPrintPower() -             tag=ENTITY_ID value=106
D 11:25:28.2784329 GameState.DebugPrintPower() -             tag=FACTION value=NEUTRAL
D 11:25:28.2794330 GameState.DebugPrintPower() -             tag=CARDTYPE value=ABILITY
D 11:25:28.2804330 GameState.DebugPrintPower() -             tag=RARITY value=RARE
D 11:25:28.2814331 GameState.DebugPrintPower() -             tag=ZONE_POSITION value=7
D 11:25:28.2824331 GameState.DebugPrintPower() -             tag=CREATOR value=3
D 11:25:28.2824331 GameState.DebugPrintPower() -             tag=AFFECTED_BY_SPELL_POWER value=1
D 11:25:28.2834332 GameState.DebugPrintPower() -     ACTION_END
D 11:25:28.2844333 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Blade Flurry id=104 zone=HAND zonePos=7 cardId=CS2_233 player=1] SubType=POWER Index=-1 Target=0
D 11:25:28.2854333 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Death's Bite id=33 zone=PLAY zonePos=0 cardId=FP1_021 player=1] tag=LAST_AFFECTED_BY value=104
D 11:25:28.2864334 GameState.DebugPrintPower() -         TAG_CHANGE Entity=Adys tag=334 value=0
D 11:25:28.2874334 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Death's Bite id=33 zone=PLAY zonePos=0 cardId=FP1_021 player=1] tag=ZONE value=GRAVEYARD
D 11:25:28.2894335 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Garrosh Hellscream id=4 zone=PLAY zonePos=0 cardId=HERO_01 player=1] tag=ATK value=0
D 11:25:28.2904336 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=5
D 11:25:28.2914337 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Valeera Sanguinar id=36 zone=PLAY zonePos=0 cardId=HERO_03 player=2] tag=PREDAMAGE value=4
D 11:25:28.2924337 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Valeera Sanguinar id=36 zone=PLAY zonePos=0 cardId=HERO_03 player=2] tag=PREDAMAGE value=0
D 11:25:28.2944338 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=4 Info=1
D 11:25:28.2954339 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Valeera Sanguinar id=36 zone=PLAY zonePos=0 cardId=HERO_03 player=2] tag=LAST_AFFECTED_BY value=104
D 11:25:28.2964339 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Valeera Sanguinar id=36 zone=PLAY zonePos=0 cardId=HERO_03 player=2] tag=DAMAGE value=4
D 11:25:28.2974340 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=PREDAMAGE value=4
D 11:25:28.2984341 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=PREDAMAGE value=0
D 11:25:28.2994341 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=4 Info=1
D 11:25:28.3004342 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=LAST_AFFECTED_BY value=104
D 11:25:28.3014342 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=DAMAGE value=6
D 11:25:28.3024343 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=PREDAMAGE value=4
D 11:25:28.3034343 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=PREDAMAGE value=0
D 11:25:28.3054345 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=4 Info=1
D 11:25:28.3074346 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=LAST_AFFECTED_BY value=104
D 11:25:28.3084346 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=DAMAGE value=6
D 11:25:28.3094347 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=PREDAMAGE value=4
D 11:25:28.3104347 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=PREDAMAGE value=0
D 11:25:28.3114348 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=4 Info=1
D 11:25:28.3124349 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=LAST_AFFECTED_BY value=104
D 11:25:28.3134349 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=DAMAGE value=4
D 11:25:28.3144350 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=PREDAMAGE value=4
D 11:25:28.3154350 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=PREDAMAGE value=0
D 11:25:28.3164351 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=4 Info=1
D 11:25:28.3174351 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=LAST_AFFECTED_BY value=104
D 11:25:28.3184352 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=DAMAGE value=4
D 11:25:28.3194353 GameState.DebugPrintPower() -         ACTION_START Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] SubType=TRIGGER Index=0 Target=0
D 11:25:28.3204353 GameState.DebugPrintPower() -             SHOW_ENTITY - Updating Entity=[id=48 cardId= type=INVALID zone=DECK zonePos=0 player=2] CardID=CS2_173
D 11:25:28.3384363 GameState.DebugPrintPower() -                 tag=HEALTH value=1
D 11:25:28.3394364 GameState.DebugPrintPower() -                 tag=ATK value=2
D 11:25:28.3404365 GameState.DebugPrintPower() -                 tag=COST value=2
D 11:25:28.3414365 GameState.DebugPrintPower() -                 tag=ZONE value=HAND
D 11:25:28.3424366 GameState.DebugPrintPower() -                 tag=CHARGE value=1
D 11:25:28.3434366 GameState.DebugPrintPower() -                 tag=FACTION value=NEUTRAL
D 11:25:28.3444367 GameState.DebugPrintPower() -                 tag=CARDTYPE value=MINION
D 11:25:28.3454367 GameState.DebugPrintPower() -                 tag=RARITY value=COMMON
D 11:25:28.3454367 GameState.DebugPrintPower() -             TAG_CHANGE Entity=[id=48 cardId= type=INVALID zone=DECK zonePos=0 player=2] tag=ZONE_POSITION value=8
D 11:25:28.3464368 GameState.DebugPrintPower() -             TAG_CHANGE Entity=culinko tag=NUM_CARDS_DRAWN_THIS_TURN value=2
D 11:25:28.3474369 GameState.DebugPrintPower() -         ACTION_END
D 11:25:28.3484369 GameState.DebugPrintPower() -         ACTION_START Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] SubType=TRIGGER Index=0 Target=0
D 11:25:28.3494370 GameState.DebugPrintPower() -             SHOW_ENTITY - Updating Entity=[id=39 cardId= type=INVALID zone=DECK zonePos=0 player=2] CardID=EX1_015
D 11:25:28.3504370 GameState.DebugPrintPower() -                 tag=PREMIUM value=1
D 11:25:28.3514371 GameState.DebugPrintPower() -                 tag=HEALTH value=1
D 11:25:28.3524371 GameState.DebugPrintPower() -                 tag=ATK value=1
D 11:25:28.3524371 GameState.DebugPrintPower() -                 tag=COST value=2
D 11:25:28.3534372 GameState.DebugPrintPower() -                 tag=ZONE value=HAND
D 11:25:28.3544373 GameState.DebugPrintPower() -                 tag=FACTION value=ALLIANCE
D 11:25:28.3554373 GameState.DebugPrintPower() -                 tag=CARDTYPE value=MINION
D 11:25:28.3564374 GameState.DebugPrintPower() -                 tag=RARITY value=FREE
D 11:25:28.3564374 GameState.DebugPrintPower() -                 tag=BATTLECRY value=1
D 11:25:28.3574374 GameState.DebugPrintPower() -             TAG_CHANGE Entity=[id=39 cardId= type=INVALID zone=DECK zonePos=0 player=2] tag=ZONE_POSITION value=9
D 11:25:28.3584375 GameState.DebugPrintPower() -             TAG_CHANGE Entity=culinko tag=NUM_CARDS_DRAWN_THIS_TURN value=3
D 11:25:28.3594375 GameState.DebugPrintPower() -         ACTION_END
D 11:25:28.3604376 GameState.DebugPrintPower() -     ACTION_END
D 11:25:28.3614377 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Blade Flurry id=104 zone=HAND zonePos=7 cardId=CS2_233 player=1] tag=ZONE value=GRAVEYARD
D 11:25:28.3624377 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Death's Bite id=33 zone=PLAY zonePos=0 cardId=FP1_021 player=1] SubType=TRIGGER Index=0 Target=0
D 11:25:28.3634378 GameState.DebugPrintPower() -         META_DATA - Meta=META_TARGET Data=0 Info=5
D 11:25:28.3634378 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=PREDAMAGE value=1
D 11:25:28.3644378 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=PREDAMAGE value=0
D 11:25:28.3664379 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 11:25:28.3664379 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=LAST_AFFECTED_BY value=33
D 11:25:28.3674380 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=DAMAGE value=7
D 11:25:28.3684381 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=PREDAMAGE value=1
D 11:25:28.3694381 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=PREDAMAGE value=0
D 11:25:28.3714382 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 11:25:28.3724383 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=LAST_AFFECTED_BY value=33
D 11:25:28.3734383 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=DAMAGE value=7
D 11:25:28.3744384 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Lorewalker Cho id=31 zone=PLAY zonePos=1 cardId=EX1_100 player=1] tag=PREDAMAGE value=1
D 11:25:28.3754385 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Lorewalker Cho id=31 zone=PLAY zonePos=1 cardId=EX1_100 player=1] tag=PREDAMAGE value=0
D 11:25:28.3764385 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 11:25:28.3774386 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Lorewalker Cho id=31 zone=PLAY zonePos=1 cardId=EX1_100 player=1] tag=LAST_AFFECTED_BY value=33
D 11:25:28.3784386 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Lorewalker Cho id=31 zone=PLAY zonePos=1 cardId=EX1_100 player=1] tag=DAMAGE value=2
D 11:25:28.3794387 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=PREDAMAGE value=1
D 11:25:28.3804387 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=PREDAMAGE value=0
D 11:25:28.3814388 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 11:25:28.3824389 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=LAST_AFFECTED_BY value=33
D 11:25:28.3834389 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=DAMAGE value=5
D 11:25:28.3844390 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=PREDAMAGE value=1
D 11:25:28.3854390 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=PREDAMAGE value=0
D 11:25:28.3864391 GameState.DebugPrintPower() -         META_DATA - Meta=META_DAMAGE Data=1 Info=1
D 11:25:28.3874391 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=LAST_AFFECTED_BY value=33
D 11:25:28.3894393 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=DAMAGE value=5
D 11:25:28.3904393 GameState.DebugPrintPower() -         ACTION_START Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] SubType=TRIGGER Index=0 Target=0
D 11:25:28.3914394 GameState.DebugPrintPower() -             SHOW_ENTITY - Updating Entity=[id=65 cardId= type=INVALID zone=DECK zonePos=0 player=2] CardID=CS2_233
D 11:25:28.3924394 GameState.DebugPrintPower() -                 tag=COST value=2
D 11:25:28.3934395 GameState.DebugPrintPower() -                 tag=ZONE value=HAND
D 11:25:28.3944395 GameState.DebugPrintPower() -                 tag=FACTION value=NEUTRAL
D 11:25:28.3944395 GameState.DebugPrintPower() -                 tag=CARDTYPE value=ABILITY
D 11:25:28.3954396 GameState.DebugPrintPower() -                 tag=RARITY value=RARE
D 11:25:28.3964397 GameState.DebugPrintPower() -                 tag=AFFECTED_BY_SPELL_POWER value=1
D 11:25:28.3974397 GameState.DebugPrintPower() -             TAG_CHANGE Entity=[id=65 cardId= type=INVALID zone=DECK zonePos=0 player=2] tag=ZONE_POSITION value=10
D 11:25:28.3984398 GameState.DebugPrintPower() -             TAG_CHANGE Entity=culinko tag=NUM_CARDS_DRAWN_THIS_TURN value=4
D 11:25:28.3984398 GameState.DebugPrintPower() -         ACTION_END
D 11:25:28.3994398 GameState.DebugPrintPower() -         ACTION_START Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] SubType=TRIGGER Index=0 Target=0
D 11:25:28.4004399 GameState.DebugPrintPower() -             SHOW_ENTITY - Updating Entity=[id=52 cardId= type=INVALID zone=DECK zonePos=0 player=2] CardID=EX1_015
D 11:25:28.4014399 GameState.DebugPrintPower() -                 tag=PREMIUM value=1
D 11:25:28.4024400 GameState.DebugPrintPower() -                 tag=HEALTH value=1
D 11:25:28.4034401 GameState.DebugPrintPower() -                 tag=ATK value=1
D 11:25:28.4044401 GameState.DebugPrintPower() -                 tag=COST value=2
D 11:25:28.4054402 GameState.DebugPrintPower() -                 tag=ZONE value=GRAVEYARD
D 11:25:28.4064402 GameState.DebugPrintPower() -                 tag=FACTION value=ALLIANCE
D 11:25:28.4064402 GameState.DebugPrintPower() -                 tag=CARDTYPE value=MINION
D 11:25:28.4074403 GameState.DebugPrintPower() -                 tag=RARITY value=FREE
D 11:25:28.4084403 GameState.DebugPrintPower() -                 tag=BATTLECRY value=1
D 11:25:28.4094404 GameState.DebugPrintPower() -         ACTION_END
D 11:25:28.4094404 GameState.DebugPrintPower() -     ACTION_END
D 11:25:28.4104405 GameState.DebugPrintPower() -     ACTION_START Entity=GameEntity SubType=DEATHS Index=0 Target=0
D 11:25:28.4114405 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_MINIONS_PLAYER_KILLED_THIS_TURN value=1
D 11:25:28.4124406 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=NUM_MINIONS_KILLED_THIS_TURN value=1
D 11:25:28.4134406 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=ZONE_POSITION value=3
D 11:25:28.4144407 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=ZONE_POSITION value=2
D 11:25:28.4154407 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=ZONE_POSITION value=1
D 11:25:28.4164408 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_FRIENDLY_MINIONS_THAT_DIED_THIS_TURN value=1
D 11:25:28.4174409 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=ZONE value=GRAVEYARD
D 11:25:28.4184409 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Mrghlglhal id=96 zone=PLAY zonePos=0 cardId=EX1_103e player=2] tag=ATTACHED value=0
D 11:25:28.4194410 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Mrghlglhal id=96 zone=PLAY zonePos=0 cardId=EX1_103e player=2] tag=ZONE value=REMOVEDFROMGAME
D 11:25:28.4204410 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=IGNORE_DAMAGE value=1
D 11:25:28.4214411 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=DAMAGE value=0
D 11:25:28.4224411 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=IGNORE_DAMAGE_OFF value=1
D 11:25:28.4234412 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=HEALTH value=1
D 11:25:28.4244413 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=ZONE_POSITION value=0
D 11:25:28.4254413 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_MINIONS_PLAYER_KILLED_THIS_TURN value=2
D 11:25:28.4264414 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=NUM_MINIONS_KILLED_THIS_TURN value=2
D 11:25:28.4274414 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=ZONE_POSITION value=2
D 11:25:28.4284415 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=ZONE_POSITION value=1
D 11:25:28.4294415 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_FRIENDLY_MINIONS_THAT_DIED_THIS_TURN value=2
D 11:25:28.4304416 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=ZONE value=GRAVEYARD
D 11:25:28.4314417 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Mlarggragllabl! id=82 zone=PLAY zonePos=0 cardId=EX1_508o player=2] tag=ATTACHED value=0
D 11:25:28.4324417 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Mlarggragllabl! id=82 zone=PLAY zonePos=0 cardId=EX1_508o player=2] tag=ZONE value=REMOVEDFROMGAME
D 11:25:28.4334418 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Mrghlglhal id=97 zone=PLAY zonePos=0 cardId=EX1_103e player=2] tag=ATTACHED value=0
D 11:25:28.4344418 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Mrghlglhal id=97 zone=PLAY zonePos=0 cardId=EX1_103e player=2] tag=ZONE value=REMOVEDFROMGAME
D 11:25:28.4354419 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=IGNORE_DAMAGE value=1
D 11:25:28.4374420 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=DAMAGE value=0
D 11:25:28.4384421 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=IGNORE_DAMAGE_OFF value=1
D 11:25:28.4404422 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=ATK value=1
D 11:25:28.4414422 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=HEALTH value=1
D 11:25:28.4424423 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=ZONE_POSITION value=0
D 11:25:28.4434423 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_MINIONS_PLAYER_KILLED_THIS_TURN value=3
D 11:25:28.4434423 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=NUM_MINIONS_KILLED_THIS_TURN value=3
D 11:25:28.4444424 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=EXHAUSTED value=0
D 11:25:28.4454425 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=ZONE_POSITION value=1
D 11:25:28.4464425 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_FRIENDLY_MINIONS_THAT_DIED_THIS_TURN value=3
D 11:25:28.4474426 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=ZONE value=GRAVEYARD
D 11:25:28.4484426 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=IGNORE_DAMAGE value=1
D 11:25:28.4494427 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=DAMAGE value=0
D 11:25:28.4504427 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=IGNORE_DAMAGE_OFF value=1
D 11:25:28.4514428 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=ZONE_POSITION value=0
D 11:25:28.4524429 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_MINIONS_PLAYER_KILLED_THIS_TURN value=4
D 11:25:28.4534429 GameState.DebugPrintPower() -         TAG_CHANGE Entity=GameEntity tag=NUM_MINIONS_KILLED_THIS_TURN value=4
D 11:25:28.4544430 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=EXHAUSTED value=0
D 11:25:28.4554430 GameState.DebugPrintPower() -         TAG_CHANGE Entity=culinko tag=NUM_FRIENDLY_MINIONS_THAT_DIED_THIS_TURN value=4
D 11:25:28.4564431 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=ZONE value=GRAVEYARD
D 11:25:28.4574431 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=IGNORE_DAMAGE value=1
D 11:25:28.4584432 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=DAMAGE value=0
D 11:25:28.4594433 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=IGNORE_DAMAGE_OFF value=1
D 11:25:28.4614434 GameState.DebugPrintPower() -         TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=ZONE_POSITION value=0
D 11:25:28.4614434 GameState.DebugPrintPower() -     ACTION_END
D 11:25:28.4624434 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Mlarggragllabl! id=82 zone=PLAY zonePos=0 cardId=EX1_508o player=2] tag=ZONE value=GRAVEYARD
D 11:25:28.4634435 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Mlarggragllabl! id=82 zone=PLAY zonePos=0 cardId=EX1_508o player=2] tag=323 value=0
D 11:25:28.4644435 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Mlarggragllabl! id=82 zone=PLAY zonePos=0 cardId=EX1_508o player=2] tag=324 value=0
D 11:25:28.4654436 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=IGNORE_DAMAGE value=0
D 11:25:28.4664437 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Grimscale Oracle id=53 zone=PLAY zonePos=1 cardId=EX1_508 player=2] tag=IGNORE_DAMAGE_OFF value=0
D 11:25:28.4674437 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=IGNORE_DAMAGE value=0
D 11:25:28.4684438 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Murloc Scout id=80 zone=PLAY zonePos=2 cardId=EX1_506a player=2] tag=IGNORE_DAMAGE_OFF value=0
D 11:25:28.4694438 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=IGNORE_DAMAGE value=0
D 11:25:28.4704439 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=64 zone=PLAY zonePos=3 cardId=EX1_007 player=2] tag=IGNORE_DAMAGE_OFF value=0
D 11:25:28.4724440 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=IGNORE_DAMAGE value=0
D 11:25:28.4734441 GameState.DebugPrintPower() -     TAG_CHANGE Entity=[name=Acolyte of Pain id=40 zone=PLAY zonePos=4 cardId=EX1_007 player=2] tag=IGNORE_DAMAGE_OFF value=0
D 11:25:28.4744441 GameState.DebugPrintPower() -     TAG_CHANGE Entity=Adys tag=NUM_OPTIONS_PLAYED_THIS_TURN value=2
D 11:25:28.4754442 GameState.DebugPrintPower() - ACTION_END
```