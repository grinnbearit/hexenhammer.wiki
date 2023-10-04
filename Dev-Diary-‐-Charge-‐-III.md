Another episode of dev diary, this time I have the events framework implemented.

You might notice that a few more stats appear in the profile, the only relevant one here is `Models`, the number of models in this unit, since that's the one that's used for a `Dangerous Terrain` Test

![001](https://drive.google.com/u/0/uc?id=1uHba2MQAsZ4feJ1JEta4hxolJJRs1C9H&export=download)

When stepping on or through Dangerous Terrain, shown in orange, Hexenhammer will helpfully let you know.

![002](https://drive.google.com/u/0/uc?id=1vTVd6xI6AS2fhXBM_CBR4aQM4dWb2_v5&export=download)

Every instance of Dangerous Terrain counts, the events triggering after a unit finishes movement.

![003](https://drive.google.com/u/0/uc?id=1rkAhScwtzyb0qHMWtH9hTwhcIpIRD9re&export=download)

And once again Hexenhammer lists them out for you.

![004](https://drive.google.com/u/0/uc?id=1qdPf9gDTdwTDKXK__LDTuLUTzYUCI71E&export=download)

On finishing movement, all the events are pushed into a queue and triggered one at a time.

There's no need to roll, since there's no real choice here the roll is made for you, a die per model. Any 1s result in that model being destroyed.

![005](https://drive.google.com/u/0/uc?id=1-qX46AJzijJAOIETz4GO0J5TkJeFmWGB&export=download)

Clicking next will pop the next event from the queue, here unfortunately another dangerous terrain test destroying 4 more models.

Notice that the unit counter is being updated, it now shows only 2 ranks of models remaining.

![006](https://drive.google.com/u/0/uc?id=1ihKOVW4p5O6NnKpvvwsO9NXgaLTANZuE&export=download)

With only 7 models remaining the unit got lucky and only lost a single model in the test.

![007](https://drive.google.com/u/0/uc?id=1Q1uVVoCU3k75ax2DJ6AFx90drMripfJ5&export=download)

With no more events to trigger, the phase goes back to where it was and control goes back to the player. 

If any other units were present on the battlefield, they can be moved now.

![008](https://drive.google.com/u/0/uc?id=18lLdpTN_Out5K1kQrsIXvDNYR5UlatRp&export=download)

What about if the unit gets destroyed halfway through the events?

![009](https://drive.google.com/u/0/uc?id=1IGlQlO9cVa09jB0Mj7ku2366BdGSlPZm&export=download)

Here I tweaked the rolls to be particularly unlucky, rolling a 1 for every model, destroying the unit on the first event!

![010](https://drive.google.com/u/0/uc?id=1iJgfnLiKxNTQD4wV7bnSBWYGeZ6kVBmN&export=download)

With no unit to take the test, the remaining events are popped with no effect and control goes back to the player.

![011](https://drive.google.com/u/0/uc?id=1dNQrM_0xDgtaOX_pCWwMvgYx4PtMsNF6&export=download)

This specific event path is not complete, the current batch of units is incredibly brave with no amount of damage causing any issues.

What actually happens is that a unit that takes more than a certain amount of damage in a phase needs to pass a panic test, if it fails the unit begins to flee.

Even worse, if a unit of sufficient size is destroyed, it causes all nearby allied units to take panic tests as well.

This is what I'll be working on next 😁

[Flee - I](https://github.com/grinnbearit/hexenhammer/wiki/Dev-Diary-%E2%80%90-Flee!-%E2%80%90-I)