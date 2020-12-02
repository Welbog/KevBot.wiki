# Markov chaining

A Markov process is one where the next state only depends on the current state. For KevBot, this is in the form of word associations. Take the sentence "I like eating bread." KevBot will remember the associations "I like", "like eating" and "eating bread." These associations are completely out of context. When prompted, KevBot will start a new chain, and follow the associations it knows about until either it hits a full stop (`.!?`) or the chain gets too long, whichever comes first:

* `markov` yields "The profile pictures of her show where are great."
* `markov Hello,` yields "Hello, hello everyone thought they do in here during black Friday night but underleveled solo."

Note the "Hello," is acting as a seed, prompting KevBot to start its chain with that word or phrase.

It's actually a bit more complicated than what's described above, because KevBot uses both first- and second-order Markov chaining. What's described above is a first-order chain, where only two-word associations are formed. KevBot also has three-word associations, which result in much better sentence generation:

* `markov2` yields "I should probably sleep soon I will fix it but i picked up a lot."

There's also an alias for `markov2`: `m2`, since it's used the most often. It can take a seed just like the `markov` command.

KevBot tracks word associations not just globally, but also by user, so it's possible to generate a sentence that statistically resembles that person's writing. For example:

* `m2by Welbog Hello,` yields "Hello, burritos from yesterday."
* `markovby` works similarly.

Because KevBot tracks associations by user, it can guess who said a specific thing, by looking at its associations and seeing who is more likely to have made those associations compared to the global population. It can also assign a "score" to a given sentence for a given user:

* `guess Hello, burritos from yesterday.` yields "I am 77.38% confident that Welbog said, "Hello, burritos from yesterday.""
* `guessby Welbog Hello, burritos from the future.` yields "I am 41.9% confident that Inferno said, "Hello, burritos from the future.""

`guess` has performance issues, and so only works on the top-25 users (those who have contributed the most word associations). These users can be seen with the command `shownotableusers`.

Since `guess` reverse-engineers the Markov word associations, there is a command to get the highest `guess` score for a given user:

* `s2by Welbog` yields "Backticks are used for recursion, to allow the results in prod." which has a guess score of 84.63%.

`s2by` is almost the same as the other Markov-based sentence generation, but it assigns weights to associations very differently (based on uniqueness instead of based on frequency).

Finally, there are "seedless" versions of the Markov commands, to facilitate recursive [[factoids]]. They work like their counterparts, but do not print the seed passed to them:

* `seedlessmarkov2by Welbog Hello,` yields "burritos from yesterday."

This is helpful when the seed might not make grammatical sense in the context of a factoid.
seedless