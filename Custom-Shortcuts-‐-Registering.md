KeyClu support displaying manually registered Custom Shortcuts, globally and per application.

Shortcuts can be registered in two ways:
* the usual method (press the shortcut, such as `⌘ ⌃ C`)
* or separately (press `⌘`, then `⌃`, then `C`, with the non-modifier key being the last to press)

Custom shortcut keys are displayed according to the current keyboard layout, but can also be adjusted to show them in the default English keyboard layout.


***


_NOTE_: registering workflows may not be flawless.

Be aware that `fn` unlike other modifiers might affect key code value.

Example 1: registering `fn <left arrow>` in three ways:
1. `fn <left arrow>` -> shows `fn` `↖`
2. `fn`, `<left arrow>` -> shows `fn` `←`
3. `fn`, `fn <left arrow>` -> shows `↖`

All cases are valid shortcuts, while only 1 and 3 is correct and would work as expected.

Example 2: registering `fn F` in three ways:
1. `fn F` -> shows `fn` `F`
2. `fn`, `F` -> shows `fn` `F`
3. `fn`, `fn F` -> shows `F`

All cases are valid shortcuts, while only 1 and 2 is correct and would work as expected.

