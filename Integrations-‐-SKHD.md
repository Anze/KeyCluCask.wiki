At the moment KeyClu support reading .skhdrc file for hotkeys with limitation.
 
Supported:
* keys as literals, e.g. `a` or `1`
* keys as kVK_ANSI_A
* keys as hex, e.g. 0x2b

Not Supported:
* application specific bindings format
* mode switching format
* special keys e.g. `sound_up` etc

Reference for the [keywords (modifiers and literals)](https://github.com/koekeishiya/skhd/issues/1).