#### Tutorial
* [AppLoader Tutorial](https://github.com/nhnent/tui.component.m-app-loader/wiki/AppLoader-Tutorial)
* [앱로더 컴포넌트 적용 방법](https://github.com/nhnent/tui.component.m-app-loader/wiki/%EC%95%B1%EB%A1%9C%EB%8D%94-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%EC%A0%81%EC%9A%A9%EB%B0%A9%EB%B2%95)

#### Issues
* Firefox for android: Intent URI지원 - 41버전 (2015, 9) <br> https://www.mozilla.org/en-US/firefox/android/41.0/releasenotes/

* [Chromium의 intentURI와 iframe](https://github.com/nhnent/tui.component.m-app-loader/wiki/Chromium%EC%9D%98-intentURI%EC%99%80-iframe)

* [iOS9 앱 로드시 얼럿, 스토어이동 관련 이슈](https://github.com/nhnent/tui.component.m-app-loader/wiki/iOS9-%EC%8A%A4%ED%86%A0%EC%96%B4-%EC%9D%B4%EB%8F%99-%EB%B0%8F-%EC%96%BC%EB%9F%BF%EC%B0%BD-%EA%B4%80%EB%A0%A8-%EC%9D%B4%EC%8A%88)

* 안드로이드 Chrome에서 페이지 로드 후 바로 앱 로드하는 경우 이슈
  * 삼성브라우저 Chromium(34)
    * 페이지 로드에서 바로 앱을 로드 -> 기존 페이지는 사라지거나 뒤로 돌아가지 않음
  * 최신 크롬
    * 페이지 로드에서 바로 앱을 로드 -> 기존 페이지가 사라지거나 뒤로 돌아감
  * 결론
    * `버튼 클릭 -> 앱 로드` 순서로 가면 둘다 기존 페이지 유지됨.
  * 참고
    * iOS는 기존 페이지가 그대로 남아있음.