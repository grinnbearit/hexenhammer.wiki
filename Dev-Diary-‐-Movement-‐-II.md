Brand new functionality needs a brand new stat, in this case M(ove). `M` or `Move` is, as it says, a measure of how far a unit can move.

In Warhammer, it's the number of inches a unit can move on the table.

In Hexenhammer, you transform it into a number of Hexes a unit can move by dividing by 3 and rounding. 
* Move 4 => 4/3 => 1 hex 
* Move 5 => 5/3 => 2 hexes.

The standard Move for most infantry units is 4, an un-armoured horse usually goes up to 8.

![001](https://drive.google.com/u/0/uc?id=1tyr5V5kmIauo2eIleSckOks6905K6lok&export=download)

After adding a unit with M4 and proceeding `To Movement` I get a brand new option, `Forward`.

* A unit with M4 can move up to 1 hex, straight ahead. (4/3 => 1)
* A unit can also choose to spend 1 hex of movement in order to pivot left or right by a step.
* If moving straight ahead, a unit can also _wheel_ getting a free pivot as it moves.

![002](https://drive.google.com/u/0/uc?id=1omtmWkSGtqfM22EivAzpDLGbWqSwUmH6&export=download)

Selecting one of the new arrows shows the path taken to get there.

Any of the arrows shown are still selectable so it's simple to change your mind. Unless you click `Finish Movement` the decision isn't final.

![003](https://drive.google.com/u/0/uc?id=1tsdK9q_vsrZat4Uu8_d8V_xilz6xMjoK&export=download)

The contrast between where you came from, where you are and where you can go is easier to see when M is larger, this is a cavalry unit with M8 moving up to 3 hexes.

![004](https://drive.google.com/u/0/uc?id=1ulKmpJL4BI3Wwq-6mnf16asIYsJVs9sV&export=download)

With an enemy in the way, some of our final steps are no longer an option.

![005](https://drive.google.com/u/0/uc?id=1JBC0ZBbEUA5UGSUEhXKESMtcBeLsTpq7&export=download)

But the rule is more subtle, you can move through an invalid state, which is what is shown here, as long as you end in a valid one.

Unlike the other breadcrumb hexes, the one right before the final step does not have any selectable options since none of the facings are valid.

![006](https://drive.google.com/u/0/uc?id=1MaoK5CmGJMY2ngaCr590w4r4VlI8Wnuz&export=download)

And that's forward movement 😊

Next I'm going to implement 'Reposition' where a unit shuffles at half speed sideways or backwards without changing its facing.

[Movement - III](https://github.com/grinnbearit/hexenhammer/wiki/Dev-Diary-%E2%80%90-Movement-III)