The first thing implemented is a little setup tool to add units to a battlefield. I didn't write this to be part of the game but more as a tool to help me quickly create layouts to test different rules without having to code everything up by hand. 

With the benefit of hindsight, turns out it was a very good decision.

---

One of the advantages of a pure HTML server based engine for hexenhammer is that it's quite easy to generate screenshots, simply print the webpage.

This is what Setup looks like currently, the `to movement` button at the bottom moves to the next phase.

![001](https://drive.google.com/u/0/uc?id=1HvFbLbf9sOVpZWpIbCToWLSDt4GyJYj8&export=download)

Selecting a hex gives you the option to add a unit, currently the only important features are which player controls the unit and which direction does it face.

![002](https://drive.google.com/u/0/uc?id=1dEIGB1n45BW4CEPyAcIziZR-VKtY_bJn&export=download)

Units have the colour of their primary player and a little chevron marking which way they face.

![003](https://drive.google.com/u/0/uc?id=1fi8Lj8t8VVwgrhxw50TN4s6s7toUgAMe&export=download)

To add a unit from another player, just toggle the option

![004](https://drive.google.com/u/0/uc?id=1OhqfYjAe4ioqPiatPHwoOJ6S53Qisj19&export=download)

Player 2's units are Blue and can be placed anywhere with an empty hex

![005](https://drive.google.com/u/0/uc?id=1FUnJaaln_Tsf2PLj3Gwam6taT9DENx_z&export=download)

Selecting a hex with a unit gives you the option to remove it

![006](https://drive.google.com/u/0/uc?id=1n9DpU5o1vKJK98gUM7dFxjQ854ZKbSdM&export=download)

Removing a unit brings you back to the `select hex` screen

![007](https://drive.google.com/u/0/uc?id=1tWGwiFzL774WfaUvkcQLAjwBSMO-ON4Q&export=download)

And that's the Setup Dev Diary, next I click that `To Movement` button.

[Movement - I](https://github.com/grinnbearit/hexenhammer/wiki/Dev-Diary-%E2%80%90-Movement-I)
