# Factoids

Definitely the most complex, inter-related feature this bot has to offer. 

* [Basics](#basics)
* [Quirks](#quirks)
* [Recursion](#recursion)
* [Recursion post-processing flags](#recursion-post-processing-flags)
* [Parameterization](#parameterization)
* [Examples](#examples)
  - [Hogwarts points (recursive factoids + persistent variables)](#hogwarts-points-recursive-factoids--persistent-variables)
  - [CFGs (Darmok)](#cfgs-darmok)
  - [Unexpected replies](#unexpected-replies)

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
* `I think is <say> I think that looks good to me.` is stored in the database as "I think that looks good to Welbog."
* `I think is <say> I think that looks good to $me.` is stored in the database as "I think that looks good to me."
* `I think is <say> I think that looks good to $who.` is stored in the database as "I think that looks good to $who." and prints as "I think that looks good to [USER]", where [USER] is whoever said "I think".

Some prompts are very common and get annoying, such as "this" and "that". Since forgetting a prompt lets it be redefined later, that isn't a good solution. Instead, use this handy ~~bug~~feature: `this is <say>`. This is a way to tell KevBot to hold onto the prompt "this", so it can't be redefined, but also not to reply to it.

## Recursion

Recursion is and advanced technique. Factoids have the ability to invoke other commands, including factoids, at reply-time. Let's start with a simple example:

```
Welbog: Dogs are <say> Woof woof!
KevBot: Okay.
Welbog: Cats are <say> Cats hate it when dogs say `dogs`
KevBot: Okay.
Welbog: Dogs?
KevBot: Woof woof!
Welbog: Cats?
KevBot: Cats hate it when dogs say Woof woof!
```

When KevBot prints the reply to "Cats", it encounters the recursive call to "Dogs" between the backticks and invokes it. Other kinds of commands work as well:

```
Welbog: quickdice is <say> `d20`
KevBot: Okay.
Welbog: quickdice
KevBot: Welbog rolled 5 Total: 5
Welbog: quickdice
KevBot: Welbog rolled 4 Total: 4
```

Note the results are different in both invocations, because the recursive command is run each time it's prompted.

This can get deep. This feature is a context-free grammar, and can therefore be used to, for example, return valid parentheses:

```
Welbog: parentheses is <say> ( `parentheses` ) `parentheses` | <say>
KevBot: Okay.
Welbog: parentheses
KevBot: ( (  )  ) ( (  )  ) (  ) ( (  ) ( ( (  ) (  ) ( (  )  ) (  )  )  )  )
```

If you're a formal languages nerd like me (hint: http://welbog.ca/dfa/), you will like this a lot.

## Recursion post-processing flags

Recursive expressions can include an optional set of flags, telling KevBot to do post-processing of the result. The syntax is 

```
`SUBEXPRESSION_(flags)_`
```

The supported flags are:

* u, l, f - uppercase, lowercase, first capital letter
* p - remove end punctuation
* s - remove spaces

A real example of this is called `blabrecs`. The MarkovByUser database contains a user called "englishwords", which is every word in the English language, one letter at a time, separated by spaces. When you call `m2by englishwords` it returns strings like `e x A M P l e .`

We define factoid blabrecs:

```
blabrecs is <say> `m2by englishwords_(lfsp)_`
```

This tell KevBot to force the string to lowercase, capitalize the first letter, remove the spaces and end punctuation. The result converts `e x A M P l e .` to `Example`.

## Parameterization

Some factoids want to match a whole category of prompts, not just specific prompts. You can think of these as user-defined functions of factoids. Let's start with a simple example:

```
Welbog: triple $thing is <say> $thing $thing $thing.
KevBot: Okay.
Welbog: triple dog
KevBot: dog dog dog.
Welbog: triple cat
KevBot: cat cat cat.
Welbog: factoid triple bear
KevBot: Factoid 1234567 (Created by Welbog): Triple $thing is <say> $thing $thing $thing.
```

Parameters are parsed up front, so can be passed into recursive calls like this:

```
Welbog: aliasdice $number is <say> `d$number`
KevBot: Okay.
Welbog: aliasdice 4
KevBot: Welbog rolled 3 Total: 3
Welbog: aliasdice 20
KevBot: Welbog rolled 11 Total: 11
```

If a specific factoid exists and matches the prompt, that factoid will be chosen over any parameterized factoid. If multiple parameterized factoids match, one will be chosen arbitrarily.

With recursion and parameterized factoids, we can get weird.

## Examples

### Hogwarts points (recursive factoids + persistent variables)

```
points is <say> `increment_Slytherin` | is <say> `decrement_Slytherin` | is <say> `increment_Hufflepuff` | is <say> `decrement_Hufflepuff` | is <say> `increment_Ravenclaw` | is <say> `decrement_Ravenclaw` |
is <say> `increment_Gryffindor` | is <say> `decrement_Gryffindor`
decrement_Slytherin is <say> `$Slytherin-=d20` `$lastSlytherin-$Slytherin` points from Slytherin! Slytherin has `$Slytherin+0` points. `$lastSlytherin=$Slytherin`
(etc for the other definitions)
house points is <say> Gryffindor: `$gryffindor`, Ravenclaw: `$ravenclaw`, Hufflepuff: `$hufflepuff`, Slytherin: `$slytherin`
```

This uses multiple calls to the math system to store, retrieve and update persistent variables, which are then updated randomly whenever someone says "points":

```
Welbog: points
KevBot: 2.0 points from Slytherin! Slytherin has 51.0 points.
Welbog: house points
KevBot: Gryffindor: 138.0, Ravenclaw: 77.0, Hufflepuff: 163.0, Slytherin: 51.0
Welbog: points
KevBot: 48.0 points to Slytherin! Slytherin has 99.0 points.
Welbog: house points
KevBot: Gryffindor: 138.0, Ravenclaw: 77.0, Hufflepuff: 163.0, Slytherin: 99.0
```

Ravenclaw FTW, BTW.

### CFGs (Darmok)

KevBot can have deep hierarchies of recursive replies meant to interact with each other. A pop-culture hip cool example:

```
darmok is <say> `darmok_np_plural` `darmok_follow_plural` | is <say> `darmok_np_plural` `darmok_follow_plural` | is <say> `darmok_np_plural` `darmok_follow_plural` | is <say> `darmok_np_singular` `darmok_follow_singular` |
is <say> `darmok_np_singular` `darmok_follow_singular` | is <say> `darmok_np_singular` `darmok_follow_singular`
darmok_np_plural is <say> `darmok_singular_noun` and `darmok_singular_noun` | is <say> `darmok_plural_noun`
darmok_singular_noun is <say> Darmok | is <say> Jilad | is <say> Shaka | is <say> `darmok_location`
etc
```

Which creates sentences like

```
Welbog: darmok
KevBot: Shaka and the ocean at the river Temarc
Welbog: darmok
KevBot: Darmok and Jilad with fists open on Tanagra
Welbog: darmok
KevBot: Jilad their arms wide
```

### Unexpected replies

Using parameterized common phrases, such as "I think" or "I like", and the quirk of `is <say>`, you can make KevBot reply only occasionally to some prompts.

```
Welbog: I like $a is <say> | is <say> | is <say> | is <say> You like $a? Well, Welbog likes $a `seedlessmarkov2by Welbog I like $a`
KevBot: Okay.
Welbog: I like this
KevBot: You like this? Well, Welbog likes this plan. You forgot your passcode.
```


<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>