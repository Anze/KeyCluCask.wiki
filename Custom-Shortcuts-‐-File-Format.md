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
        ],
        "Reddit": [
            ["New post", "", 8],
            ["Open navigation", "", 12],
            ["Vote Down", "", 6],
            ["Vote Up", "", 0]
        ]
    }
}
```

**Modifiers**: `shift`, `control`, `option`, `command`, `fn`.

**Key Code**: is represents the virtual key codes used in keyboard events (CGKeyCode).

Easiest way to identify key code is to use [Key Codes.app](https://manytricks.com/keycodes/)





