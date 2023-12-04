Less game logic and more utility, I've implemented an `inspect` mode. 

In any phase, whenever you have an option to select a hex, you'll see a little link to the battlefield inspector (bottom left)

<img src="https://drive.google.com/u/0/uc?id=1CoguGBhAEt98bjblt2VX5vZhNCrTPLnx&export=download" width=500, alt="001"/>

Warhammer requires a lot of state for the player to keep track off.
Additionally, _different_ parts of this state update at _different_ times during the game.

In general you'll see,
* Game - for state that is only modified by actions and events (fleeing).
* Round - for state that lasts till the active player's next turn (magic)
* Turn - for state that lasts till the end of the active player's turn (march).
* Phase - for state that updates at the end of every phase (Movement -> Combat).

This list ignores state that matters during a specific phase, like testing leadership when attempting to march.

<img src="https://drive.google.com/u/0/uc?id=16UNgPjkCVl4YK8D-MnG0FEr4HBXVPjT9&export=download" width=500, alt="002"/>

Now you can always see the current state for any unit on the board which will hopefully help you be a better general 😉

[Charge - V](https://github.com/grinnbearit/hexenhammer/wiki/Dev-Diary-%E2%80%90-Charge-%E2%80%90-V)