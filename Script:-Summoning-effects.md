intro clip: probably hearthstone science - stolen same phase vs starving buzzard.mp4

Hello everyone. Today we'll take a look at cards that trigger when minions are summoned or played. Knife Juggler. Starving Buzzard. When do they trigger? [Show gfx list of cards used in the video, like with toast's videos: Buzzard, Juggler, Undertaker]

[Clip]

In this clip, we can see that if you play Knife Jugglers, Starving Buzzards and cast Unleash the Hounds, the Knife Jugglers trigger instantly when each Hound is summoned, then the Starving Buzzards trigger after the Spell has completed. Interesting.

[Clip]

Let's try a different setup - we'll play Dr. Boom with Knife Jugglers and Undertakers out. And again - the Knife Jugglers trigger instantly for each Boom Bot, but the Undertakers only trigger after the Battlecry is complete.

[Clip]

And playing Savannah Highmane on this board, we see the Starving Buzzards and Undertakers trigger together in order of play, then finally Knife Juggler triggers. Clearly Undertaker and Starving Buzzard are the same kind of trigger, and Knife Juggler is something entirely different. So, what exactly is going on here?

(Later, we can use Faceless Manipulator on Savannah Highmane clip, but not yet)

Let's review the entire Sequence that occurs when you play a minion. Each of these Phases must be resolved before we move to the next, including the creation and resolution of Deaths after each outermost Phase. In full, the Sequence is the On Play Phase, the Battlecry Phase, the After Play Phase and the After Summon Phase.

In particular, notice at the very top - 'The minion enters play and its Summon Event is created'.

But what about when you just summon, not play, a minion? Then the Sequence is much simpler - The minion enters play and its Summon Event is created, then we resolve the After Summon Phase. The other Phases don't exist because, of course, a summoned minion has no battlecry and is not 'played'. And when a minion is summoned inside of a Phase, we must resolve this Sequence before we can continue.

Simple enough so far - but this doesn't explain why when a Beast is summoned, Knife Juggler triggers before Starving Buzzard. After all, we just said that the Summon Event is made first of all. So, now we need to introduce the concept of Instant and Delayed Events.

Four kinds of Events in Hearthstone are Delayed Events - Damage, Heal, Summon, Death. Delayed means that rather than being resolved as soon as they are created, they are placed in an 'Event Queue'. Later, the 'Event Queue' is emptied, and we resolve each Event one by one, in order of play.

When we do an Area of Effect Damage or Heal, we created many Events, and once every target is effected, we empty the respective Event Queue resolve each Event one by one. An easy way to see this is with Holy Nova - all of the Damage Events are created, then are resolved one by one, THEN all of the Heal Events are created, then are resolved one by one.

An easy way to see how this could happen differently is by looking at Lightbomb. Lightbomb is currently bugged to resolve each Damage Event as soon as it is created. Therefore a Frothing Berserker might trigger on earlier Damage Events, give itself more Attack, and therefore take more damage than it should.

Next, Death Events. In previous videos we have proven that after each outermost Phase, a number of Steps run - Aura Update (Health/Attack) Step, Death Processing Step, Aura Update (Other) Step. In this video, we are renaming the Death Processing Step, the Death Creation Step, to make things more clear. If multiple minions are at 0 Health after an outermost Phase, they don't die and have their Death Events resolved one by one - we create all the Death Events simultaneously in this Step, then the next Phase will be a Death Resolution Phase that empties the Death Event Queue.

That leaves Summon Events. We haven't specified the timing of when Summon Events are resolved until now. There is another Step after each outermost Phase that we did not talk about before - the Summon Resolution Step, which is surrounded on either side by Aura Update (Health/Attack) Steps.

(then show our starving buzzard/knife juggler tests from before, and talk about how they fit our new model (and diagram), then show the Starving Buzzard Bomb video (and diagram), the clip that proves Garrison Commander and Coldarra Drake are Summon Resolution Step triggers (and diagram), talk briefly about how that fits into our observations from that video, then show the clip of summoned and stolen same-Phase and talk about what that means)

(then list all the Summon Event triggers, all the 'After Summon Phase' triggers and all the 'Presummon Event' triggers. We'll talk about Presummon Event triggers in more detail in a later video.)

(then talk about how transformation fits into the model - talk about the 'Special Summon Resolution Step', which replaces the Summon Resolution Step after the After Summon Phase, and empties the Transformation Event Queue as well as the Summon Event Queue. Show proof and talk about consequences.)

(then show clips of Commanding Shout and Knight of the Wild, demonstrating how their quirks and oddities are because they are a Summoning Catchup Step trigger)

(show clips of Maloriak)

(Finally, discuss what should be done - IMO, Garrison Commander/Coldarra Drake/Commanding Shout should be changed into Auras, and the other 5 should be fixed to not work with non-self-Transformers)

(outro)