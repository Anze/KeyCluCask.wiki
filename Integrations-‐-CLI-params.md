It is possible to manipulate KeyClu running instance via passing CLI params with apps like [skhd](https://github.com/koekeishiya/skhd) or [BetterTouchTool](https://folivora.ai/).

Pass params to: `/Applications/KeyClu.app/Contents/MacOS/KeyClu`

Supported params for panels: 
* `--show-shortcuts` - trigger to show(hide) shortcuts panel
* `--toggle-persistent` - trigger to show(hide) persistent panel
* `--toggle-panel` - trigger to show(hide) panel 
  * `--columns 5` - optional, to present list with *suggested* number of columns
  * `--sheet keyclu` - pass `keyclu` to display My Shortcuts (global)
  * `--sheet macos` - pass `macos` or `macosShortcuts` to display macOS Keyboard Shortcuts
  * `--sheet macosGestures` - pass `macosGestures` to display macOS Trackpad Gestures
  * `--sheet jitouch` - pass `jitouch` to display Jitouch2 Trackpad Gestures (if enabled)
  * `--sheet skhd` - pass `skhd` to display skhd hotkeys (if enabled)
    * `--mode skhdmode` - pass `skhdmode` to display skhd hotkeys only for `skhdmode` mode

KeyClu can exclude specific apps from processing if needed. Use the following commands to manage ignored apps list:
* `--list-ignored-apps` - display a list of bundle IDs for all currently ignored apps
* `--add-ignored-app com.bundle.id` - add app with the bundle ID `com.bundle.id` to the ignored apps list
* `--remove-ignored-app com.bundle.id` - remove app with the bundle ID `com.bundle.id` from the ignored apps list
  
