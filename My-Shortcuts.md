## KeyClu Extensions collection

KeyClu have a [collection](https://github.com/Anze/KeyCluExtensions) of hotkeys for apps that aren't reflected in the menu as shortcuts.

## Export File Format

KeyClu exporting and importing Custom Shortcuts `.keyclu` files. The file is essentially a plain text file, it contains data structured in JSON format.

Each block begins with the App Bundle ID (e.g., `com.googlecode.iterm2`). A "Group Title" must be included, which can have any string value, is it used to categorize menu items. Within each group, you'll find definitions for Shortcuts.

Each Shortcut is represented by an array containing a title, modifiers (if any), and a key code. If a Shortcut does not have registered keys, the key code is set to -1, and the modifiers field is left empty.

Sample:
```
{
    "com.googlecode.iterm2": {
        "Group Title":[
            ["Copy string", "command+control", 8],
            ["Paste string", "command+option", 35],
            ["Show/hide window", "option+shift", 13],
            ["Undecided", "", -1]
        ]
    },
    "com.apple.TextEdit":{
        "Group Title":[
            ["Do the thing with text", "fn", 33]
        ]
    },
    "com.google.Chrome": {
        "Tab": [
            ["Duplicate current tab", "shift+command", 2]
        ],
        "Confluence": [
            ["Edit page", "", 14],
            ["Leave comment", "", 46],
            ["Link to page", "", 40],
            ["Watch", "", 13]
        ]
    }
}
```

**Modifiers**: `shift`, `control`, `option`, `command`, `fn`.

**Key Code**: is represents the virtual key codes used in keyboard events (CGKeyCode).

Easiest way to identify key code is to use [Key Codes.app](https://manytricks.com/keycodes/)

## Registering

KeyClu support displaying manually registered Custom Shortcuts, globally and per application.

Shortcuts can be registered in two ways:
* the usual method (press the shortcut, such as `⌘`+`⌃`+`C` simultaneously)
* or separately (press `⌘` and release, then `⌃`, then `C`, with the non-modifier key being the last to press)

Custom shortcut keys are displayed according to the current keyboard layout, but can also be adjusted to show them in the default English keyboard layout.

__NOTE 1__: registering workflows migh be not flawless.

__NOTE 2__: be aware that `fn` unlike other modifiers might affect key code value.

_Example 1_

Registering `fn <left arrow>` in three ways:

1. `fn <left arrow>` &rarr; shows `fn` `↖`
2. `fn`, `<left arrow>` &rarr; shows `fn` `←`
3. `fn`, `fn <left arrow>` &rarr; shows `↖`

All cases are valid shortcuts, while only 1 and 3 is correct and would work as expected.

_Example 2_

Registering `fn F` in three ways:

1. `fn F` &rarr; shows `fn` `F`
2. `fn`, `F` &rarr; shows `fn` `F`
3. `fn`, `fn F` &rarr; shows `F`

All cases are valid shortcuts, while only 1 and 2 is correct and would work as expected.






