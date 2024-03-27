It is possible to manipulate KeyClu running instance via passing CLI params with apps like [skhd](https://github.com/koekeishiya/skhd) or [BetterTouchTool](https://folivora.ai/).

Pass params to: `/Applications/KeyClu.app/Contents/MacOS/KeyClu`

Supported params: 
* `--show-shortcuts` - trigger to show(hide) shortcuts panel
* `--toggle-persistent` - trigger to show(hide) persistent panel
* `--toggle-panel` - trigger to show(hide) panel 
  * `--columns 5` - optional, to present list with *suggested* number of columns
  * `--sheet skhd` - pass `skhd` to show skhd hotkeys (if enabled)
  * `--sheet keyclu` - pass `keyclu` to show KeyClu "Custom Global Shortcuts"
  * `--sheet macos` - pass `macos` to show macOS Keyboard Shortcuts

  
