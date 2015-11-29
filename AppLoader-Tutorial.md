> ### version >= 1.0.1a

### Load required files
```html
...
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="app-loader.js"></script>
...
```

### Create app loader component

You can create app loader component with next options.

| Name  | Description |
|-------|-----------|
| ios.scheme | IOS app scheme. |
| ios.url | Fallback url when the app is not installed. |
| ios.useIOS9 | In IOS9, change location, not iframe. Expose alert if the app is not installed. |
| ios.syncToIOS9 | In IOS lower version, change location, not iframe. Expose alert if the app is not installed. |
| ios.universalLink | Universal links for IOS9. |
| android.scheme | Android app scheme. |
| android.version | Minimum supporting version for aos. |
| notFoundCallback | Fallback when the app is not installed. (Will not call if the browser use IntentURI) |
| etcCallback | Callback for not supporting environment. |
| timerSet | Times for app loading. |

Default options

| Name | Default value |
|------|-------|
| name | `''` |
| ios.scheme | `''` |
| ios.url | `''` |
| ios.useIOS9 | `false` |
| ios.syncToIOS9 | `false` |
| android.scheme | `''` |
| notFoundCallback | Move to store |
| timerSet | ios.short = 1000 <br> ios.long = 2000 <br> android = 300 |

### Example code

```javascript
var loader = new tui.component.m.AppLoader();
loader.exec({
     ios: {
         scheme: 'fecheck://', // iphone app scheme
         url: 'itms-apps://itunes.apple.com/app/.....', // app store url,
         useIOS9: true,
         universalLink: 'app:///links/'
     },
     android: {
         scheme: 'intent://home#Intent;scheme=fecheck;package=com.fecheck;end' // android intent uri
     },
     timerSet: {
         ios: {
             short: 2000,
             long: 3000
         },
         and: 500
     },
     notFoundCallback: function(storeUrl) { // Not found in IOS
         //storeUrl: 'itms-apps://itunes.apple.com/app/.....'
         alert('application - not found');
     },
     etcCallback: function() {
         alert('etc environment - not supported');
     }
});
```

Fill each field for each environment.