## 외부 디펜던시 모듈 추가: tui.code-snippet@^v1.2.5, ua-parser-js@^v0.7.1, 

AppLoader는 tui.code-snippet, ua-parser-js에 대한 외부 디펜던시가 있습니다.  
`dist/` 폴더 내에는 두 패키지의 소스코드를 포함하고 있지 않기 때문에, `tui-app-loader.js`를 사용하기 위해서는 두 파일을 먼저 로드해야 합니다.

```html
<!-- html -->
<script src="//cdn.rawgit.com/nhnent/tui.code-snippet/v1.2.5/dist/tui-code-snippet.min.js"></script>
<script src="//cdn.rawgit.com/faisalman/ua-parser-js/v0.7.1/src/ua-parser.min.js"></script>
<script src="../dist/tui-app-loader.min.js"></script>
```

## Deprecate Parser APIs:

AppLoader는 외부 Parser를 모듈 내부에서 코드 형태로 갖고 있었습니다.  
그래서 해당 파서를 통해 User Agent 정보(OS, browser 이름 등)를 알고 싶은 사용자들을 위해 Parser API를 제공했습니다.  
  
v2.0.0부터는 파서에 대한 디펜던시를 추가했습니다. 
만약 User Agent 정보를 알고 싶다면, 기존 API를 사용할 필요없이, `ua-parser-js`가 제공하는 API를 사용하면 됩니다.
따라서 아래 API들을 deprecate했습니다.  
  
Deprecated APIs and Replacement Hint
- AppLoader.getOS(): {string}
- AppLoader.getUserAgent(): {string}
- AppLoader.getUserAgents(): {Array}
- AppLoader.getVersion(): {number|string}
- new AppLoader().getOS(): {string}
- new AppLoader().IsIntentLess(): {boolean} *
  
\* - Browser가 IntentURL을 사용할 수 없는 환경인 Firefox나 Opera인 지 확인합니다. ua-parser-js의 `new UAParser().getResult().os.name`를 통해 구현할 수 있습니다.

## Changed naming policies

|  | v2.0.0 | <v2.0.0 |
| -- | -- | -- | 
| namespace | tui.AppLoader | tui.component.m.AppLoader |
| repository | tui.app-loader | tui.component.m-app-loader | 
| package name | tui-app-loader | tui-component-m-app-loader |

## Deprecate landing options

### Android: `android.useIframe`
Chromium25+, iframe을 사용하여 앱을 실행시키는 것을 지원하지 않고 있습니다.  
사용자의 인터랙션없이 앱이 실행되는 것은 사용자 경험이나 보안 상의 이슈가 있기 때문입니다.
따라서 AppLoader에서 iframe 사용을 위해 제공하던 `android.useiframe` 옵션을 디프리케이트하기로 결정하였습니다.
  
또한 `urlScheme`보다는 `intentURI` 값을 사용하는 것이 권장되어 랜딩 시의 우선순위를 변경하였습니다.
UA가 Firefox, Opera가 아니라면 intentURI값이 urlScheme보다 우선순위를 갖습니다.


### iOS: `ios.useIOS9`, `ios.syncToIOS9`
iOS의 경우, 버전에 따라서만 랜딩이 달라지도록 변경하였습니다. 
해당 옵션을 사용해도 적용되지 않습니다.  