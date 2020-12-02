# Dice rolling

KevBot will respond to messages in the form `AdB`, `sr A` and `srx A`. This is saying, roll A dice, each with B sides. Some examples:

* `d20` - `[USER] rolled 17 Total: 17`
* `6d6` - `[USER] rolled 1 2 6 1 4 3 Total: 17`
* `sr 6` - `[USER]: 4 successes, rolls: 6 6 3 5 2 5`
* `srx 6` - `[USER]: 1 successes, rolls: 6 1 4 3 2 3 1 (1 explosions)`
* `sr 1` - `[USER]: CRITICAL GLITCH 0 successes, rolls: 1`

The `sr` and `srx` syntax are for Shadowrun. `sr A` is equivalent to `Ad6`, except that it tracks rolls of 5 and 6 as "successes", and if more than half of the rolls are 1, it counts it as a critical failure. `srx` works similarly, except that rolls of 6 count as both successes and "explode": each 6 adds another die, which is rolled, and may itself roll another 6, and so on.