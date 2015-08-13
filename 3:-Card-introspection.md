```python
>>> from fireplace.card import Card
>>> leper_gnome = Card("EX1_029")
>>> deathrattle = leper_gnome.data.scripts.deathrattle
>>> deathrattle
<TargetedAction: Hit(AMOUNT=2)>
>>> deathrattle._args[deathrattle.__class__.Args.TARGETS]
<Selector: PLAY HOSTILE and HERO and>
>>> deathrattle._args[deathrattle.__class__.Args.AMOUNT]
2
```