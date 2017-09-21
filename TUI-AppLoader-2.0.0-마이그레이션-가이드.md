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
  
Deprecated APIs
- AppLoader.getOS(): {string}
- AppLoader.getUserAgent(): {string}
- AppLoader.getUserAgents(): {Array}
- AppLoader.getVersion(): {number|string}
- new AppLoader().getOS(): {string}
- new AppLoader().IsIntentLess(): {boolean}
  
\* - Browser가 IntentURL을 사용할 수 없는 환경인 Firefox나 Opera인 지 확인합니다. ua-parser-js의 `new UAParser().getResult().os.name`를 통해 구현할 수 있습니다.

## Changed naming policies

|  | v2.0.0 | <v2.0.0 |
| -- | -- | -- | 
| namespace | tui.AppLoader | tui.component.m.AppLoader |
| repository | tui.app-loader | tui.component.m-app-loader | 
| package name | tui-app-loader | tui-component-m-app-loader |