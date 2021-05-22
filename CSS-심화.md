## CSS 심화
### CSS 길이 단위
- 절대 길이
1) px : pixels (1px = 1/96th of 1 in)
2) pt - points (1pt = 1/72 of 1 in / 인쇄 단위)
- 상대 길이
1) %: Percentage (상위 요소에 대한 상대적 크기)
2) em: font size of the element (상위 요소에 대한 상대적 크기: 1em = 16px)
3) rem: font size of the root element
4) vw: 1% of viewport's width
### CSS 속성 - 색상
- Color
```
body{color:black}         색상명으로 선언
body{color:#000000}       16진수로 선언 (0~9,a~f) 검정색 #00|00|00
                                                 하얀색 #ff|ff|ff
                                                         R  G  B
body{color:#000}          같은 수가 두자리 수라면 축약해서 표현
body{color:rgb(0,0,0)}    (각 자리마다 0~255 적용, 0에 가까울수록 검정, 255 가까울수록 하얀색)
body{color:rgba(0,0,0,1)} (red, green, blue, alpha, alpha는 투명도를 나타냄 - 0~1로 표현)
=> 모두 검정색
```
### CSS 속성 - 배경
- background
```
background-color:green;
background-image: url("img_tree.gif");
background-repeat: no-repeat;  (repeat-x: x축으로만 repeat , repeat-y: y 축으로만 repeat)
background-position: top center; (x축, y축)
background-attachment:scroll; (fixed:scroll 해도 그대로 표시, scroll:페이지랑 같이 딸려 scroll 됨)
축약형
background:[color][image][repeat][attachment][position]
background: green url("img_tree.gif") no-repeat fixed center;
```
### CSS 속성 - Box Model
Margin - Border - Padding - Content
- width: content 요소의 가로값을 결정 (padding, border 값 포함 안됨)
`width: auto|value|initial|inherit`
```
width: auto;
width: 100px;
width: 100%; (이때, 부모 요소의 content width값에 영향을 받음)
```
### Border
`border: border-width border-style border-color|initial|inherit;`
```
border-width:1px; (두께) |thin|medium|thick
border-style:solid; (종류) |none|hidden|dotted|dashed|solid|double|groove
border-color: #000;
```
### Padding
`padding:j length|initial|inherit;`
```
padding-top: 0;
padding-right:10px;
padding-bottom:20px;
padding-left:30px;
축약형
padding: 0 10px 20px 30px (시계방향으로 선언)
왼쪽 오른쪽이 동일: padding: 0 30px 20px
위 아래 동일: padding: 0 30px
```
### Margin
`margin: length|auto|initial|initial;`
- auto: 가로측을 수평선을 기준으로 정렬할 때 사용 (요소에 width값 필요)
- margin collapse: 탑 값과 바텀 값의 마진이 겹치게 되면 큰 값의 마진으로 통일됨
```
margin-left: auto; (contents를 오른쪽 끝으로)
margin-right: auto; (contents를 왼쪽 끝으로)
margin: 0 auto (상하에 0, 좌우에 auto) 
```
### Margin 과 Padding의 특징
```
               + (양수)         - (음수)           auto             단위
margin         O                   O                O               px, %    (% 적용시 top, bottom 의 경우에도
padding        O                   X                X               px, %     가로축을 기준으로 적용됨)
```
### Height
`height: auto|length|initial|inherit;`
```
height: auto; (기본값)
height: 100px; (길이)
height: 50%; (퍼센트, Containing Block-부모 영역의 높이에 대한 백분율)
```
### CSS 폰트
[타이포그래피 구조](https://blog.kakaocdn.net/dn/HUS2A/btqLvFYsMJ8/qrrpQAsMFm1Q80SE3lRjKK/img.png)


