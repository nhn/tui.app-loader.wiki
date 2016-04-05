> ### version >= 1.0.2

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
| ios.useIOS9 | In IOS9, change location, not iframe. Expose alert. |
| ios.syncToIOS9 | In IOS lower version, change location, not iframe. Expose alert if the app is not installed. |
| ios.universalLink | Universal links for IOS9. |
| android.intentURI | Android app scheme. |
| android.useIframe | Force deep linking via iframe. It is not standard. |
| notFoundCallback | Fallback when the app is not installed. (Will not call if the browser use IntentURI) |
| etcCallback | Callback for not supporting environment. |
| timerSet | Times for app loading. |

Default options

| Name | Default value |
|------|---------------|
| notFoundCallback | Move to ios store |
| timerSet | ios = 2000 <br> android = 800 |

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
         intentURI: 'intent://home#Intent;scheme=fecheck;package=com.fecheck;end' // android intent uri
     },
     timerSet: {
         ios: 2000,
         and: 800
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