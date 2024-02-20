### How to open Settings when icon is hidden?
To open Settings window simply launch app again or quickly press `⌃`(control) key 3 times.

### KeyClu stop responding when using in browser
Probably you have huge amount of bookmarks in browser. To fix this you may try to enable "Limit amount of menu items for browsers" option in "Advanced Presets". There is also a chance that you using new browser, which might be not recognized by KeyClu. It is possible to include browser to the list by editing `/Applications/KeyClu.app/Contents/Resources/Additional.plist` file and include your browser (app) identifier.

### KeyClu just crashed
To help solve issue, please perform next actions:
- write details that may help to investigate issue, like:
  - what app was active
  - what keyboard layout was active
  - what macOS version
  - what you were doing that might have caused the crash
- run the `defaults read com.0804team.KeyClu` command in terminal and save output to the file
- check directories for files (would be enough 1 file from each dir if there are any):
  - `~/Library/Application\ Support/CrashReporter` for file looking like `KeyClu_A271FA3D-EF62-5FD9-92B1-01C9993C3552.plist`
  - `~/Library/Logs/DiagnosticReports` for file looking like `KeyClu-2024-02-20-213349.ips` with latest time

Please try to pick latest file and attach them to the issue or send those files with issue description to sms[@]tatarenkov.name.

Your cooperation will help to resolve issue more effectively.