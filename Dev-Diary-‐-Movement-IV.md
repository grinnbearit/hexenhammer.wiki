Time for another Hexenhammer update. This time I've fully implemented 'March'.

Now when adding a unit, we get to set an additional stat, Leadership (Ld), a measure of how brave the unit feels.

![001](https://drive.google.com/u/0/uc?id=1nmld8ZSfpCPv0BypUJzMchfl5B3QW6TX&export=download)

Nothing really changes when asking the unit to march, although a nice UI addition is that selected units now display their unit profile. 

This happens in all screens.

![002](https://drive.google.com/u/0/uc?id=1DRBtr7fL5Sc-T6d2tzawhvu4uzyb9ZE0&export=download)

Having an enemy unit in close proximity changes things. If an enemy is within 3 hexes (highlighted in white), a unit considers it quite risky to stow weapons and march at double time.

In order to see if the unit has the courage to make the manoeuver, a Leadership Test is required. Roll 2D6 and see if the number is less than or equal to the unit's leadership.

A new `Test Leadership` button appears with the probability of succeeding shown in brackets.

![003](https://drive.google.com/u/0/uc?id=12ATkPOO7WJz_QdvFSrDNhP8_zVv4n1Ap&export=download)

Trying to make the march without doing the test doesn't work While the UI will show you where you could move, the `Finish Movement` option is disabled.

![004](https://drive.google.com/u/0/uc?id=1WCCRhonZFEUF_gRtFaGvjKL1YP9qyy7s&export=download)

Lets see what happens with a particularly cowardly unit with Ld 2, this unit only has a 3% chance of passing the test.

![005](https://drive.google.com/u/0/uc?id=129dQICFLTq6g7SkcfY_b-ykqofM0JqnP&export=download)

And unfortunately (and expectedly) it fails, rolling an 8 (5, 3) which is much higher than it's Ld of 2.

This unit can no longer march but importantly will be considered as having _marched_ for all future decisions this round. For example, a unit that marches can no longer shoot in the shooting phase.

![006](https://drive.google.com/u/0/uc?id=1kb5qw8jKt5oDPI2RDM7s3AhLZVODcAea&export=download)

A unit with Ld 10 has a much better chance of succeeding, 92%.

![007](https://drive.google.com/u/0/uc?id=1Y0diYz5Y9tMV-4f74n1ohCw57ihYNGFa&export=download)

And success! It rolls a 5!

Just like in the failure case, even if the unit now chooses to do something else, even skip movement entirely, it'll be considered as having marched for all decisions this round.

![008](https://drive.google.com/u/0/uc?id=1jj6fyTsmSYHCC3g5dCdnc6QJIazyvlQT&export=download)

With movement implemented, it's time to do something a bit more exciting, Charge! 😁

Interestingly, charging happens before the movement step. Moving in your turn sets up charges in your next, and your opponent gets to respond by trying to move out of potential charges in their turn.

[Charge - I](https://github.com/grinnbearit/hexenhammer/wiki/Dev-Diary-%E2%80%90-Charge-%E2%80%90-I)