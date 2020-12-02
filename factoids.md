# Factoids

Definitely the most complex, inter-related feature this bot has to offer. 

## Basics

At its most basic, a factoid is any sentence containing the words "is" or "are", such as "Dogs are good." If a user says "Dogs are good", KevBot records this as a factoid with the prompt "Dogs". Whenever a user says "Dogs" in the future, KevBot will say "Dogs are good."

If you don't want the prompt to be printed, you can tell KevBot to just reply with a specific phrase, using this syntax: `Dogs are <say> Woof woof!`. Now, when a user says "Dogs", KevBot will say "Woof woof!".

You can tell KevBot to forget a factoid by saying "forget dogs". This will soft-delete the factoid. You can bring the factoid by saying "unforget dogs". Forgetting and unforgetting are to facilitate factoid wars between users, deleting each others' factoids. It's great fun. Always seed disorder in your community.

Note that a factoid cannot be re-defined using a new sentence. If "Dogs are good." is already a factoid, saying "Dogs are great." does nothing. The prompt "Dogs" has to be forgotten first.

A prompt can have more than one reply, and there are a few ways to specify this in syntax:
* A brand new factoid can be created with multiple replies: `Dogs are good. | are great.`. Now KevBot has a 50% chance to say "Dogs are good." and a 50% chance to say "Dogs are great."
* An existing factoid can be appended to with a new reply: `Dogs are good.` followed by `Dogs are also great.`. This has the same effect as before.
* `|` and `also` are used interchangeably in these contexts.

Specific replies for multi-reply prompts can be forgotten as well using `forget-specific`, such as `forget-specific dogs are good.` will set the "Dogs" factoid to just "Dogs are great" in the above examples.

The command `factoid` has two modes: with and without a prompt. Without a prompt, KevBot fetches a random factoid from its database. With a prompt, it returns whatever it knows about that prompt. KevBot can fetch forgotten factoids this way. It also tells you who created the factoid and when.

## Quirks

`$me` and `$who` have specific meanings in factoids. Ordinarily, the word "me" is replaced with the user who sent the message - `$me` escapes this behaviour and will print as just "me". Some factoids want to call out the user who prompted it - `$who` is replaced with the user who prompted a message. Examples:
* "I think is <say> I think that looks good to me." is stored in the database as "I think that looks good to Welbog."
* "I think is <say> I think that looks good to $me." is stored in the database as "I think that looks good to me."
* "I think is <say> I think that looks good to $who." is stored in the database as "I think that looks good to $who." and prints as "I think that looks good to [USER]", where [USER] is whoever said "I think".

Some prompts are very common and get annoying, such as "this" and "that". Since forgetting a prompt lets it be redefined later, that isn't a good solution. Instead, use this handy ~~bug~~feature: `this is <say>`. This is a way to tell KevBot to hold onto the prompt "this", so it can't be redefined, but also not to reply to it.

## Advanced techniques

TODO: recursion, parameterization, mixing math into factoids, mixing markov into factoids