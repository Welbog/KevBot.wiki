# Miscellaneous features

KevBot has a bunch of little things that it can do:

* **help** - When asked in a private message, gives a list of commands, which are admin-only, and allows you to ask for more details on those commands with the syntax `help [COMMAND]`.
* **admin/unadmin** - Promote/demote a user to/from an admin (admin-only by default).
* **ignoreuser/unignoreuser** - Blacklist a user (admin-only by default). Nothing originating from this user will be interpreted by KevBot, not even by passive listeners such as Markov or Factoids.
* **ignoreword/unignoreword** - Blacklist a word (admin-only by default). No message containing this word will be interpreted by KevBot, not even by passive listeners such as Markov or Factoids.
* **join/leave** - Join or leave a channel (admin-only by default). Not implemented in Discord.
* **changenick** - Change nickname (admin-only by default). Not implemented in Discord.
* **addressing** - KevBot has two addressing modes: required and optional. In optional mode, KevBot will respond to requests. In required mode, KevBot will only respond to messages that start with `KevBot,` or `KevBot:`.
* **quiet** - Switch addressing modes.
* **status** - See which addressing mode KevBot is in, how many Factoids it has, how many Markov word associations it as, and uptime.
* **date** - The current date and time.
* **karma** - Different words can be "incremented" or "decremented" using the syntax `word++` and `word--`. These values are recorded and can be retrieved with the syntax `karma word`.
* **seen** - Get the last time a specific user was seen by KevBot by asking `seen [USER]`. Helpful for determining whether someone is actively chatting.
* **messaging** - KevBot's original feature, now not very useful in a post-IRC world.