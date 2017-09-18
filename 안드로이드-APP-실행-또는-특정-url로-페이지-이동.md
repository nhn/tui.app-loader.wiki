(2016. 01. 21 업데이트) - 이민규
(2017. 09. 18 업데이트: 마크다운 깨지는 이슈 수정) - 홍유정

*intentURI에서 `S.browser_fallback_url`옵션 파라메타를 지원하고 있으며, 옵션 파라메타를 지원하지 않는 Chrome 저버전에 대한 우회방안을 설명한다.*

<br><br>
# APP 실행 또는 특정 url로 페이지 이동

#### 기본 아이디어
모바일 웹에서 어플리케이션이 실행되면 그 이후 브라우저의 실행컨텍스트는 프리징된다.<br>
따라서 어플리케이션 실행 이후 다시 웹으로 돌아왔을때는<br>
실행 전과 실행 이후의 스크립트 수행 시간차이가 적어도 2초이상 발생할 수 밖에 없다.
* app 실행 후 종료 -> 모바일 브라우저로 돌아옴 -> 시간차 2초이상 -> fallback url 이동 X
* app 미설치 -> 앱 실행하지 않으므로 시간차 2초 미만 -> fallback url 이동 

<br>

#### 구현 이슈
모바일 크롬 및 기타 브라우저의 각 종류 및 버전별로 구현 방식에 약간의 차이가 있다.<br>
특히 크롬에서 버전별 구현 방식에 차이가 있는데,<br>
보통 안드로이드 크롬은 사용자들이 대부분 최신 버전을 사용해서 문제가 없다.<br>
그러나 `제조사 브라우저`는 특정 크롬 버전을 커스터마이징하여 구현하고 업데이트가 거의 없어서 문제가 된다.

<br>

## Chromium ~25, Firefox ~40.

Iframe의 src속성을 이용<br>
```js
var scheme = 'androidScheme://host?parameter=10',
    fallbackURL = 'http://naver.com';

//...
var iframe = document.createElement('IFRAME'),
    start;

iframe.style.display = 'none';
iframe.src = scheme;
document.body.appendChild(iframe);

start = +new Date();
setTimeout(function() {
    var now = +new Date();
    if (now - start < 2000) {
        location.href = fallbackURL;
    }
}, 500);
```

<br><br>

## Chromium 25~42(?)<br>(제조사(삼성, LG, ...)브라우저 포함)
> https://developer.chrome.com/multidevice/android/intents <br>
> Intent URI 스펙을 통한 지원 시작.<br>
> ***Intent URI가 잘못되었을 때 페이지가 깨지는 에러 발생 <br>
> `ERR_UNKNOWN_URL_SCHEME`<br>
> `S.browser_fallback_url` 옵션파라메타 지원 X***<br>

fallback url 지원을 위해서는 별도 우회방법이 필요하게 됨.

1. iframe.src에 scheme 값이 없는 intent uri를 대입. (`intent://open#Intent;scheme=;end`)
2. fallback url 스펙을 지원하지 않으면 iframe 페이지가 에러발생으로 깨지게됨.
3. iframe에서 `load`이벤트가 발생하므로 에러페이지 redirect를 감지할 수 있음.
  1. 또는 다음 프레임에서 iframe.contentDocument에 접근하면 CORS exception이 발생함으로 감지 가능
4. fallback url 스펙을 지원하지 않는다는것을 확인하면, 실제 intentURI로 popup을 열도록 함.
  1. ***package 파라메타를 제외시켜야함.*** (`intentURI.replace(/package=.*?;/, '')`);
  2. ***사용자 팝업 수락 필요***
5. 앱이 설치된경우 popup이 close된다.<br>설치되지 않은경우 popup이 에러페이지로 이동한다.
6. 앱이 설치되지 않은 경우에는 `unload`이벤트에서 popup.opener가 살아있으므로,<br> opener의 location을 fallback url로 바꿔준다.
7. 앱이 설치된 경우에는 popup이 닫히고 popup.opener가 null이 된다.

> *iframe을 먼저 body에 append하고 그 이후 src를 수정하면 크롬브라우저 자체적으로 앱 수행을 차단하므로, 반드시  body에 append하기 전 src를 수정해야 한다.*

<br>

#### Check (`S.browser_fallback_url` 지원여부를 먼저 확인)
```js
var SCHEME_FOR_TEST = 'intent://open#Intent;scheme=;end';

//.... "S.browser_fallback_url"이 지원되는지 확인한다.
var iframe = document.createElement('IFRAME'),
    self = this;

iframe.style.display = 'none';
iframe.addEventListener('load', function onload() {
    if (iframe.src === SCHEME_FOR_TEST) {
        self.isNotSupportedFallbackURL = true;
    } else {
        self.isPrepared = true;
        iframe.removeEventListener('load', onload);
        document.body.removeChild(iframe);
    }
});
iframe.src = SCHEME_FOR_TEST;

document.body.appendChild(iframe);
setTimeout(function() {
    iframe.src = '';
}, 100);
```

#### Load (`S.browser_fallback_url` 지원되지 않은 경우 우회 방식)
```js
var popup,
    self = this;

if (!this.isPrepared) { // check가 다 끝나지 않았으므로 load를 연기시킴
    setTimeout(this.load.bind(this), 10);
    return;
}

// fallback url을 지원하지 않는경우 팝업을 통한 우회 처리
if (this.isNotSupportedFallbackURL) {
    popup = window.open('');
    if (popup) {
        popup.addEventListener('unload', function onUnload() {
            setTimeout(function () {
                if (popup.opener) {
                    popup.opener.location.href = self.fallbackURL;
                }
            }, 10);
            popup.close();
            popup.removeEventListener('unload', onUnload);
        });
        popup.location.href = this.intentURI.replace(/package=.*?;/, '');
    } else {
        alert('팝업 허용해주세요');
    }
}
```

<br><br>
## Chromium 42(?)~ 버전
> https://developer.chrome.com/multidevice/android/intents <br>
> `S.browser_fallback_url` 지원 O

<br>

별다른 구현 없이 현제 페이지의 주소를 Intent URI로 변경하면 된다.<br>
> 주의: `S.browser_fallback_url`은 절대경로로 작성해주어야 한다.

테스트에서 유니코드 인코딩 여부는 문제 없었지만, Intent URI 소개 페이지에서는 fallback_url을 인코딩하여 적용하였음.

```js
var intentURI = [
    'intent://open#Intent',
    'scheme=payco',
    'package=com.nhnent.payapp',
    'S.browser_fallback_url=http%3A%2F%2Fwww.payco.com',
    'end'
].join(';');

window.location.href = intentURI;
```

<br><br>
# 안드로이드 지원 프로토타이핑 전체 코드

dependency: code-snippet
```js
var SCHEME_FOR_TEST = 'intent://open#Intent;scheme=;end';
var ua = navigator.userAgent,
    isAndroid = /android/i.test(ua),
    isIOS = /iphone|ipad|ipod/i.test(ua),
    isSupportingIntent = (
        tui.util.browser.chrome &&
        +(tui.util.browser.version) > 24 &&
        !(/firefox|opr|fb_iab/i.test(ua))
    );

var loader = tui.util.defineModule('appLoader', {
    isPrepared: false,

    isNotSupportedFallbackURL: false,

    initialize: function() {
        if (isAndroid) {
            if (isSupportingIntent) {
                this._checkSupportingFallbackURL();
                this.load = this._launchAppViaIntent;
            } else {
                this.load = this._launchAppViaIframe;
            }
        } else if (isIOS) {
            //...
        } else {
            alert('run in mobile');
        }
    },

    setParams: function(params) {
        this.appURI = params.appURI;
        this.fallbackURL = params.fallbackURL;
    },

    _createHiddenIframe: function() {
        var iframe = document.createElement('IFRAME');

        iframe.style.display = 'none';
        return iframe;
    },

    _launchAppViaIframe: function() {
        var iframe = this._createHiddenIframe(),
            start = +new Date(),
            self = this;

        iframe.src = self.appURI;
        iframe.addEventListener('load', function onload() {
            iframe.removeEventListener('load', onload);
            document.body.removeChild(iframe);
        });
        document.body.appendChild(iframe);

        setTimeout(function() {
            var now = +new Date();
            if (now - start < 2000) {
                top.location.href = self.fallbackURL;
            }
        }, 500);
    },

    _checkSupportingFallbackURL: function() {
        var iframe = this._createHiddenIframe(),
            self = this;

        iframe.addEventListener('load', function onload() {
            if (iframe.src === SCHEME_FOR_TEST) {
                self.isNotSupportedFallbackURL = true;
            } else {
                iframe.removeEventListener('load', onload);
                document.body.removeChild(iframe);
                self.isPrepared = true;
            }
        });
        iframe.src = SCHEME_FOR_TEST;

        document.body.appendChild(iframe);
        setTimeout(function() {
            iframe.src = '';
        }, 100);
    },

    _launchAppViaIntent: function() {
        var popup,
            self = this;

        if (!this.isPrepared) {
            setTimeout(this.load.bind(this), 100);
            return;
        }

        if (!this.isNotSupportedFallbackURL) {
            window.location.href = self.appURI;
            return;
        }

        popup = window.open('');
        if (popup) {
            popup.addEventListener('unload', function onUnload() {
                setTimeout(function () {
                    if (popup.opener) {
                        popup.opener.location.href = self.fallbackURL;
                    }
                }, 10);
                popup.close();
                popup.removeEventListener('unload', onUnload);
            });
            popup.location.href = this.appURI.replace(/package=.*?;/, '');
        } else {
            alert('팝업 허용해주세요');
        }
    },

    load: function() {
        alert('load() is not implemented!');
    }
});
```

#### 서비스코드
```js
        loader.setParams({
            appURI: [
                'intent://open#Intent',
                'scheme=xxpayco',
                'package=com.nhnent.payapp',
                'S.browser_fallback_url=http%3A%2F%2Fwww.payco.com',
                'end'
            ].join(';'),

            fallbackURL: 'http://www.payco.com'
        });
        loader.load();
```