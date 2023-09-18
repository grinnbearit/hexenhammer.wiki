The next step in the Hexenhammer dev diary, charges! However, I haven't implemented the entire system yet.

**Charging** in Warhammer Fantasy Battles, and as a consequence, charging in Hexenhammer, is a multistage affair where each charge _declaration_ is followed by one or more charge _reactions_ (decided by the charged opponent) and only after that is charge _completion_ which may or may not succeed.

There are two standard charge reactions, `hold`, which doesn't change the board state, and `flee`, which does and unfortunately can kick off a whole set of trigger based events, summarised as `Panic!`.

Here's just one possible sequence of events... 

A unit decides to flee as a charge reaction and moves a random number of hexes backwards... into dangerous terrain. The whole unit ends up destroyed triggering a panic check for all friendly units within 2 hexes.

These units then proceed to make their own flee moves, some of them running through their own side's units, triggering panic tests for them... or running through enemy units, getting destroyed and triggering panic tests for nearby units.... 

... you can see how this can quickly lead to chaos.

So while I've implemented some of the charge system, I've decided to spend some time on Panic!, a more general mechanism triggerable in any phase, before coming back to it.

So, onto charge! 😉
---
To be able to declare a charge on a target
1. You must be able to see it
2. It must be within your maximum charge range
3. It must be reachable along a charge path

### Line of Sight

Here, R1 can declare a charge and is highlighted, R2 can't see any targets so can't declare a charge.

![001](https://drive.google.com/u/0/uc?id=1mNgZCuSO0agFrUdIQiqQf2L0vRLOnU1K&export=download)

### Charge Range

Charge Range is the distance in hexes from the charging unit to the target. You don't worry about movement and pivots, you simply count the hexes along the shortest path, from the charger to the target, including the target's hex but not the charger's. 

In this image, B1 is 2 hexes away, B2 is 3 hexes and B3 is 4 hexes

![002](https://drive.google.com/u/0/uc?id=1xp71PvgPalP38q0LK5fTKz6SlzcYRaW7&export=download)

### Charge Roll

When charging, a unit rolls 2D6 and chooses the highest, this is a measure of how fired up the unit is to charge. 

A 1 indicates a unit not too keen on charging, maybe their captain gave a rather uninspired speech and the soldiers nervously look at each other.

On the other hand a 6 could mean a unit baying for blood, the captain barely containing them.

This _charge value_ is added to the unit's movement and compared to the _charge range_ to see if the charge succeeds or fails, in this case R1 with an M of 4 has a max charge range of 3 hexes (4 + 6 -> 10 -> 3 hexes).

You're not allowed to make charges against units outside this max charge range, which is why B1 and B2 above have charges shown but B3 doesn't.

Conveniently, you have a table showing the possible charge ranges and success chances.

You're also not allowed to charge a unit that you can't declare a charge against. 

Here B2 is not visible to R1 so the shortest charge path is the one that doesn't engage both units.

![003](https://drive.google.com/u/0/uc?id=1SKe5tXF1ytEep3DABQABQ5S86PdPJ06q&export=download)

### Charge Path

The final particularity of charging is the charge path. 

A charging unit that succeeds its charge roll has _infinite movement_ to reach it's target as long as
1. It follows the shortest path 
2. It doesn't pivot more than 1 turn away from its starting facing (no backtracking)

i.e. R1 faces `north` so it can, during it's charge, only face `north-west`, `north` or `north-east`

B2 is only 2 hexes away from R1 and is visible, it would be a valid charge target but there's no way to complete the charge without backtracking.

![004](https://drive.google.com/u/0/uc?id=1tZwTO3pAKWkFqxogTd2lsg-2WGyTb4tU&export=download)

### Multiple Targets

As long as all units at the end of the charge are valid targets, you are allowed to charge multiple units in a single charge.

Each target unit then takes its own charge reaction.

Since this is not implemented, the `Charge!` option is disabled but it does show you the chance of success.

![005](https://drive.google.com/u/0/uc?id=1GDalZN0ntOGlQHnzmRfol5RN5gZMAIzC&export=download)

And that brings me to the end of another interesting (I hope) hexenhammer dev diary 😊

Next time I'll probably showcase Panic! and the different ways it comes about

[Charge - III](https://github.com/grinnbearit/hexenhammer/wiki/Dev-Diary-%E2%80%90-Charge-%E2%80%90-III)