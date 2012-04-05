## Q: I don't want a slave window, what to do?
A: Do not provide the `-l` option, all lines will be displayed in the title window, this is the default behaviour.

## Q: I used the `-l` option but no slave window appears.
A: With the default event/action handling the slave window will only be displayed if you hoover with the mouse over the title window. See _(2) Events and actions_ if you'd like to change this.

## Q: If I echo some text or cat a file dzen closes itself imediatelly.
A: There are 2 different approaches dzen uses to terminate itself, see next section _Termination_.

## Q: Ok, the title and slave thing works, can I update the contents of both windows at the same time?

A: Sure, see _(4) Simultaneous updates_ or use the in-text command `^tw()` to explicitly draw to the title windwow (see section (5) for further details).

## Q: Can i chnage color of my input at runtime?
A: Yes, you can change both background and foreground colors and much more (see _(5) In-Text formating language_).

## Q: Can I use dzen as a menu?
A: Yes, both vertical and horizontal menus are supported (see _(3) Menu_ for further details).