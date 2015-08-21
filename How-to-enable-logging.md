(From reddit, modified by Patashu)

EDIT: As of version 3.0, there are a lot of extra lines added to the log that are just bloat. Feel free to remove all lines containing PowerProcessor and PowerTaskList to shorten it without losing any important information.

### How to enable Logging in Hearthstone

Hi again everyone!

Yesterday, I submitted a post about [HSBuddy](http://www.reddit.com/r/hearthstone/comments/264x3b/hsbuddy_automatically_track_your_played_cards), a tool to automatically track your played cards using TCP capture. Some were worried this violated the Blizzard TOS.

Well, I've *finally* found a method that uses the **little-known, but ultra-useful built-in logging of Hearthstone**.

Here's how to enable it:

* Navigate to your Local Application Data directory:
    * **Windows**: 
`C:\Users\YOURUSER\AppData\Local\Blizzard\Hearthstone`
*or just*
`%LOCALAPPDATA%/Blizzard/Hearthstone`
    * **Mac** (I believe): `~/Library/Preferences/Blizzard/Hearthstone`

* Create a file called "log.config"
* Put the following text into it:

```
[Power]
LogLevel=1
FilePrinting=true
ConsolePrinting=true
ScreenPrinting=false
```

* You're DONE!

Now you're all set forever. Relaunch Hearthstone if you had it open. The log file, called `Power.log`, containing all your data will be found in the Hearthstone installation directory:

* **Windows**:
`C:\Program Files (x86)\Hearthstone\Logs\Power.log` (or just Program Files for 32 bit people)
* **Mac** (I *think*): `~/Library/Logs/Unity/Player.log`

Power.log is the most important file for Hearthstone scientists, because it contains almost everything that occurs in a game - every tag change, every Entity being created or changing zones, every trigger and more. For example, here's Lorewalker Cho triggering:

```
D 16:01:46.3267045 GameState.DebugPrintPower() -     ACTION_START Entity=[name=Lorewalker Cho id=38 zone=PLAY zonePos=2 cardId=EX1_100 player=2] SubType=TRIGGER Index=0 Target=0
D 16:01:46.3282047 GameState.DebugPrintPower() -         FULL_ENTITY - Creating ID=73 CardID=
D 16:01:46.3292048 GameState.DebugPrintPower() -             tag=ZONE value=HAND
D 16:01:46.3297049 GameState.DebugPrintPower() -             tag=CONTROLLER value=2
D 16:01:46.3307050 GameState.DebugPrintPower() -             tag=ENTITY_ID value=73
D 16:01:46.3317051 GameState.DebugPrintPower() -             tag=ZONE_POSITION value=8
D 16:01:46.3322052 GameState.DebugPrintPower() -             tag=CANT_PLAY value=0
D 16:01:46.3332053 GameState.DebugPrintPower() -     ACTION_END
```

This information is detailed enough to create a game replay (Hearthstone Deck Tracker does this, for example).

Every time you re-open Hearthstone, Power.log will be erased and started from scratch, so be careful to save what you need before doing that.