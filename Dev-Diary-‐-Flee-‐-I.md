**Update**: My original interpretation of `dangerous terrain`, that it triggers every time a model moves, was incorrect. In actuality it triggers only when a model marches, charges, flees, overruns or pursues into or through an area of dangerous terrain. 

I've now changed the logic to take this into account with the additional relaxation of it not triggering when wheeling in place.

However, I'm keeping this post since it more or less works the same way.

**[/Update]**

Here's the setup, a unit standing on dangerous terrain wants to move.

<img src="https://drive.google.com/u/0/uc?id=1L_jVfTqfUqtuXL32MWqBuxDdFJGqRtDa&export=download" alt="001" width="500">

Walking straight out of dangerous terrain isn't a problem, you already triggered the test when you entered the square.

<img src="https://drive.google.com/u/0/uc?id=1IzHApfpKDk4hKte2cWLLMC2RvOcmKyQ6&export=download" alt="002" width="500">

On the other hand pivoting, or otherwise repositioning on the terrain will trigger the test again, as you can see in the events list.

Nothing's happened as yet, Hexenhammer conveniently tells you what will happen if you finish this particular movement.

<img src="https://drive.google.com/u/0/uc?id=1liuBy23TVLFeV09oqBxksZc9_OaScbhj&export=download" alt="003" width="500">

The unit gambles and unfortunately takes enough damage to trigger a `Heavy Casualties` event, also conveniently listed though there's not much the unit can do.

If a unit takes 25% or more wounds than the amount it started the phase with it must take a `Panic!` test.

<img src="https://drive.google.com/u/0/uc?id=1-f-AaaFfkVEf7_MJmoAAPqL2uyPJyQOd&export=download" alt="004" width="500">

To pass a Panic! test, a unit rolls 2D6 and needs the sum to be less than or equal than its leadership, here 7.

It rolls a 2, 3 and so passes! 

Even better, a unit only needs to take a single panic test every phase, so any other sources of panic will no longer have any effect. The unit has already proven that its nerves are up to the task, for this phase at least...

<img src="https://drive.google.com/u/0/uc?id=1euKl4JynPjLTcMKnf83Vhlscf49i-qlS&export=download" alt="005" width="500">

What if the unit failed its leadership test instead? Well now the unit panics!

The only option is to `Flee`

<img src="https://drive.google.com/u/0/uc?id=1Z61VPJF_P80g39cyIc3hGNOeJfOjxn4R&export=download" alt="006" width="500">

When taking a heavy casualties test, the unit flees hex(2D6) spaces directly away from the source of damage. 

In this case the source was directly under the unit so it moves straight ahead, `hex(3+5)` => 3 hexes.

The unit is now fleeing and will keep fleeing every turn until it passes a `rally` test (taken at the start of every movement phase) or leaves the battlefield.

<img src="https://drive.google.com/u/0/uc?id=1LtFsQsperBqgb7f4g8iVKNwETofbsi4U&export=download" alt="007" width="500">

That's all for now, next time I'll cover interesting flee situations, fleeing into an enemy? your allies? impassable terrain? off the board?

Lots to do 😄

[Flee - II](https://github.com/grinnbearit/hexenhammer/wiki/Dev-Diary-%E2%80%90-Flee-%E2%80%90-II)