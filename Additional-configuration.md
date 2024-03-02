KeyClu support additional values to support flexible configuration.

Configuration supported via `Additional.plist` file, that is read upon application start. This file is a plain `xml` dictionary file.

Usual file location: `/Applications/KeyClu.app/Contents/Resources/Additional.plist`.


## Adjustable
* [Browsers](#browsers)

## Browsers

Browsers list helps KeyClu to identify if the app is browser, and if so than apply menu items scanning limitation if `Limit amount of menu items for browsers` is enabled.

It is possible to include other app identifiers in this list. The downside is that in case limit is applied, some menu items might not be listed for that App.

`Browsers` list is an array of browsers identifiers:
```
<key>Browsers</key>
<array>
    <string>com.apple.Safari</string>
</array>
```
