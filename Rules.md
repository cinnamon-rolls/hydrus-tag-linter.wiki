# Rules

`Rule`s are defined inside of `JSON` documents, and many of these documents can
be stored in a rules folder. The program will load rules from one or more of
these folders at startup. The rules folder(s) can be set with the `--rules`
argument. Some starter rules are defined in the `default-rules` directory, which
contains rules that almost everyone could use.

I recommend that you create a folder named `my-rules` and put any rules you make
for yourself there.

If you don't like some of the default rules, copy them over to your `my-rules`
folder and make your own personalizations to them, and remove the `default-rule`
folder from your list of rules folders

I think it would be cool in the future to have a community-run repository where
people publish and share their own rule definitions. If anyone makes such a
thing, let me know and I'll put a link to it here.

## Defining Your Own

I recommend you take a rule that already exists and modify it to fit your needs.
The `default-rule` directory contains rules that you can copy and adapt.

To create one from scratch, you should read about Rule Templates

## Disabled Rules

Rules that are disabled are still present in the program, but they will not be
used for anything until they are re-enabled.

The logic behind enabled and disabled rules is still WIP
