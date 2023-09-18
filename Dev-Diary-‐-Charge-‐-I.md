What do you do on a Saturday morning, code more Hexenhammer! 😁

Here's a small new feature, terrain types, now you can change the hex to "impassable" or "dangerous".

Dangerous hasn't been implemented yet, it's simply a colour change but it was put in to test the new movement system. (Units need to keep track of what terrain is under them).

![001](https://drive.google.com/u/0/uc?id=19u4sVJhZGYBmbJyFe2vYIZdh8pEy8Pks&export=download)

Impassable terrain does what you'd expect, block movement. 

But more importantly for the upcoming charge implementation, it blocks line of sight as well.

![002](https://drive.google.com/u/0/uc?id=1d9m6QHjCr9JibhLy9virnmsMjQxQgtCu&export=download)

Field of View, a step in the charge implementation is now done 😊

The marked hexes (white borders) are visible to the unit.

![003](https://drive.google.com/u/0/uc?id=1Wlrwjldhxu86NEFzQ3Aip7hZDSZcklfo&export=download)

I have gone for efficient algorithms in almost all cases, the [cubic coordinate system](https://www.redblobgames.com/grids/hexagons/#coordinates) makes things quite a bit simpler.

However I couldn't find an efficient algorithm for line of sight. The best I could get (from the same blog linked above) was to interpolate geometrically between the start and end and test visibility for each intervening hex.

While I did implement an efficient algorithm for the "potential" field of view (all hexes in the forward face of the unit) I've had to use this interpolation technique for every hex in that cone. There isn't a simple "flood" algorithm like the one I used for movement.

[Charge - II](https://github.com/grinnbearit/hexenhammer/wiki/Dev-Diary-%E2%80%90-Charge-%E2%80%90-II)