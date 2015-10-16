### Load required files
```html
...
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="app-loader.js"></script>
...
```

### Create app loader component

You can create app loader component with next options.

| Name  | Feature   |
|-------|-----------|
| name | Application name |
| ios.scheme | ios app scheme |
| ios.url | If app is installed, app store url |
| ios.useIOS9 | Whether IOS9 use to call app but with the alert if the app is not installed. |
| ios.syncToIOS9 | Whether IOS low version sync to IOS9 option |
| android.scheme | android app scheme |
| android.version | support android os version |
| etcCallback | callback etc environment |


```javascript
loader.exec({
  name: 'app', // application Name (ex. facebook, twitter, daum)
  ios: {
      scheme: 'fecheck://', // iphone app scheme
      url: 'itms-apps://itunes.apple.com/app/.....' // app store url
      useIOS9: false,
      syncToIOS9: false
  },
  android: {
      scheme: 'intent://home#Intent;scheme=fecheck;package=com.fecheck;end' // android intent uri,
      version: 4.0 // android 지원 브라우저
  },
  etcCallback: function() {
      alert('미지원 브라우저입니다.');
  }
});
```

Fill each field for each environment.
