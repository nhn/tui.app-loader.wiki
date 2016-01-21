  3. intentURI의 스펙은 공식적으로 iframe을 지원하지 않는다고 명시되어있습니다.
3-1. 언제 iframe을 사용하는 방식이 막힐지는 알 수 없습니다. (컴포넌트가 지원하는 iframe방식은 비공식적인 방식입니다.)
3-2. iframe이 document에 추가된 이후 src속성을 변경하는 경우에는 app 수행이 차단되는 이슈가 있었습니다. 
따라서 기존의 크롬25버전 이하에서 사용하는 iframe방식에서 src를 먼저 지정하도록 변경하였으며, useIframe옵션 적용시 크롬의 상위버전(25~)에서도 이 방식을 사용하도록 하였습니다.
![iframe](https://cloud.githubusercontent.com/assets/12269563/12475773/7866eb2a-c068-11e5-945f-4c079be67817.jpeg)