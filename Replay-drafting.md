WIP

## XML replays

```
<Game>
...
</Game>
```

```xml
<Action entity="75" subType="PLAY" index="0" target="0">
  <TagChange Entity="2" tag="123" value="2"/>
  <TagChange Entity="2" tag="12" value="3"/>
  <Action entity="75" subType="POWER">
    <ShowEntity id="11" cardID="CS2_233">
      <Tag tag="53" value="1"/>
      <Tag tag="23" value="2"/>
      <Tag tag="33" value="3"/>
    </ShowEntity>
  </Action>
</Action>
```


### Text-based replays?

* Needs to be human-writable
* Needs to easily convert to the XML replays
* yaml-based?

```yaml
player1:
  first: true
  deck:
    - "Wisp" = 1
    - "Flame Leviathan" = 2
  field:
    - "Wisp" = 3
    - "Stranglethorn Tiger" = 4
begin:
  check_tags:
    1: ZONE == HAND
  play: 1
  end_turn:
  end_turn:
  check_tags:
    2: ZONE == HAND
    3: ZONE == GRAVEYARD
    4: HEALTH == 3
```