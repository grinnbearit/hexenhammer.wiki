Charges have been declared, reactions have been made, it is finally time to _Move Chargers_.

Unfortunately, just like with everything else in Hexenhammer, this is complicated.

<img src="https://drive.google.com/u/0/uc?id=1tIWAcHMj7NpHkl2klGUFmPrVw3mXclUV&export=download" alt="001" width="500"/>

There are two immutable rules for moving chargers,
1. __Every__ unit that declared a charge __must__ attempt to charge
2. A unit __cannot__ engage an enemy it hasn't declared a charge against.

In the situation earlier, with the enemy unit electing to hold, this is relatively straightforward. 

In fact it looks just like the charge declaration step I've shown you before.

<img src="https://drive.google.com/u/0/uc?id=1ddXThmPyL8BJLKB5YQUGO5NPboB6Fhs-&export=download" alt="002" width="500"/>

One difference is that an enemy unit, within charge range, that wasn't declared against can't be moved against.

Here BU1, declared against, is marked while BU2, within charge range but not declared against, isn't.

<img src="https://drive.google.com/u/0/uc?id=1yAiFMvmWwBQH-e7UCX3fOupuNMX8AZGO&export=download" alt="003" width="500"/>

Movement isn't without choices though, here BU1 and BU2 both elected to flee when charged but unfortunately didn't get very far.

RU1, having declared against both, can now potentially move against either.

<img src="https://drive.google.com/u/0/uc?id=16LiZ3vKxKx-_BBq8OQw6aQIZInCsI_n6&export=download" alt="004" width="500"/>

If BU2 had managed to flee out of charge range, it would no longer be a valid target to move against.

Here BU2 is marked since it had a charge declared, but with no valid charge shown since it's out of range.

<img src="https://drive.google.com/u/0/uc?id=16q4zC8wcWCy-PBabD3qxQ6GKdUlcsC_b&export=download" alt="005" width="500"/>

A quick refresher on _charge rolls_. 

When it's finally time to move chargers, each charger, in any order, rolls 2 D6 and keeps the higher value rolled. This can be considered the _impetus_ for the charge.

This _impetus_ + the unit's own movement value is the charge range and all [accessible] declared targets within charge range can be moved against.

Once a unit makes a charge roll it __must__ complete its successful or failed charge before another unit can be selected to roll.

If there are no targets within range, the unit must move the impetus rolled, along the path it _would_ have taken if the charge had succeeded.

If there are multiple options, it can choose which path to take.

<img src="https://drive.google.com/u/0/uc?id=1olXWJCim-FiG3NPHUmcrFNADF8tvVIKT&export=download" alt="006" width="500"/>

Unlike a fleeing unit, a unit that fails its charge roll is not out of complete control. 

It would not run off the battlefield, through impassable terrain or, in this case, into contact with an enemy it didn't declare a charge against, whatever the _impetus_ rolled.

<img src="https://drive.google.com/u/0/uc?id=1fUYIiE-hj9eYbCAl2kQNwB6-PJaTTxw1&export=download" alt="007" width="500"/>

You can see the specific, now truncated, roll probability by selecting the end state, instead of the basic failed charge table.

<img src="https://drive.google.com/u/0/uc?id=1z60HIHXxNVide7QMNj8M-4W2g593xwfP&export=download" alt="008" width="500"/>

In the situation where all declared targets end up destroyed or unreachable by any valid charge path, the charging unit performs a failed charge by moving straight ahead. This failed charge has all the same restrictions as a failed charge with a target (impassable terrain, engaged enemies etc).

<img src="https://drive.google.com/u/0/uc?id=1yPCFi1b0D57mH6vF8CmtsXd7G1ytEf0N&export=download" alt="009" width="500"/>

And with that, part 1 of Moving Chargers is finished 😊

Next I'll implement the actual rolls and moves.

The reason I split these up is not only because of the various situations that can arise here but moving into contact with a fleeing enemy has it's own complicated resolution 😉