Finally, some in game logic 😉

Look at this setup, I have 3 sets of units on the battlefield, see what happens when I move to `Movement`

Since it's the Player 1's turn (Red) there are 3 possible units that can activate.

![001](https://drive.google.com/u/0/uc?id=1imWTdbCuN2HdNWyrX1brdE2tQ9TXuNrd&export=download)

However, only units that are not engaged to any enemies are _movable_, these are highlighted. 

In this situation, only R2 and R3 are _movable_ and so are highlighted.

1. B1 is engaged on R1's flank
2. R2 and B2 are too far away, not adjacent to each other 
3. R3 and B3 are adjacent but neither has their front arc facing the other.

![002](https://drive.google.com/u/0/uc?id=1dFX3v7_2scalfwwUmIT-O5auMJ_vhMpR&export=download)

The default state for movement is `Reform`, this is when a unit can choose to change it's facing giving up all other movement.

Selecting R2, we get all the possible new facings.

![003](https://drive.google.com/u/0/uc?id=1dji1-PTayKL9KODNdex2CxkVYbHRKesN&export=download)

Any direction that does not leave it engaged to an enemy of course, which is why for R3 we see only 3 options.

![004](https://drive.google.com/u/0/uc?id=1klC0s4FU9E95hgUaBM-AcEWAKsdLsMD0&export=download)

R3 is now facing a new direction and is no longer highlighted, reform complete!

You can now select R2 and choose to either skip movement or reform.

![005](https://drive.google.com/u/0/uc?id=1l3TduzdyKGJoX1CvJxPJa3ARkztfD2Hs&export=download)

Next step, implement actual movement 😄

[Movement - II](https://github.com/grinnbearit/hexenhammer/wiki/Dev-Diary-%E2%80%90-Movement-%E2%80%90-II)