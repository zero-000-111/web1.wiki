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
## CSS 폰트
### 타이포그래피 구조
[타이포그래피 구조](https://blog.kakaocdn.net/dn/HUS2A/btqLvFYsMJ8/qrrpQAsMFm1Q80SE3lRjKK/img.png)
### Font-Family (글꼴)
`font-family: family-name|generic-family|initial|inherit;`
```
맨 마지막 선언은 generic-family
font-family: Helvetica, Dotum, '돋움' (한글의 경우 인식 못할 수 도 있기 때문에 영문자 병기), Apple SD Gothic Neo, sans-serif;
```
- family-name과 generic-family로 구성
- family-name은 지정순서로 폰트의 우선순위 결정 (한글 지원 여부)
- generic-family는 family-name으로 지정한 폰트가 사용자의 컴퓨터에 없을 시 적절한 폰트를 선택할 수 있도록 함
- body 태그에 선언하면 상속되어 문서 전체에 적용 가능
- 자식 요소에서 font-family를 재선언하면 부모에 generic family가 선언되어있어도 다시 선언해주어야 한다
### Line-Height (줄간격)
`line-height: normal|number|length|initial|inherit;`
```
line-height: normal;
line-height: 2; (숫자만 입력 가능, 폰트사이즈에 대한 상대적 크기-%와 다르게 비율로 상속할 수 있어 유용)
line-height: 20px;
line-height: 200%; (%가 상속되는 것이 아닌 %로 계산한 px이 상속됨)
```
[Line-height](https://cphinf.pstatic.net/mooc/20180925_292/1537812871995OXjoa_PNG/1234.png)
### Font-Size
`font-size: medium|xx-small|x-small|small|large|x-large|xx-large|smaller|larger|length|initial|inherit`
```
font-size: xx-large; (절대적 사이즈 - 브라우저마다 다르게 정의되어 있어 활용 잘 안함)
font-size: smaller;
font-size: 12px;
font-size: 0.8em; (상위 요소의 0.8배)
...
```
- 기본값 미지정 시 글꼴의 기본크기는 16px (1em)
### Font-Weight (글꼴 크기)
`font-weight: normal|bold|bolder|lighter|number|initial|inherit;`
```
font-weight: normal; (400과 같음)
font-weight: bold; (700과 같음)
```
- normal (100-500), bold (600-900)
### Font-Style (글꼴 스타일)
`font-style: normal|italic|oblique|initial|inherit`
### Font-Variant (글꼴 변환-소문자를 작은 대문자 형태로 표현)
`font-variant: normal|small-caps|initial|inherit`
- Font-Variant: Small-Caps
### Font (글꼴 속성의 축약형)
`font: font-style font-variant font-weight font-size/line-height font-family|caption|icon|menu|message-box|small-caption|status-bar|initial|inherit;`
- font-size와 font-family는 반드시 선언해야하는 필수 속성
- 각 속성마다 선언 순서를 지켜야 함 => 실무에서 선호 X
### 웹 폰트 (@Font-Face)
- 시스템 폰트: font-family로 선언된 글꼴이 선택되는 경우 (시스템 상에서 제공되는 폰트)
- 이미지 폰트: 이미지를 잘라서 제공하는 폰트
- 웹 폰트: 다른 글꼴을 서버에 저장해서 제공하거나 웹 경로를 가져와 import해서 제공함 / 사용자의 로컬환경에 글꼴을 다운받아 적용
`@font-face {font-properties}`
```
@font-face{
  font-family: webNanumGothic; (사용자 지정 웹 폰트명)
  src: url(NanumGothic.eot); (적용 될 웹 폰트 경로)
  font-weight: bold;
  font-style: italic;
}
body{
  font-family: webNanumGothic;
}
- generic-family의 경우, src에서 제공되기 때문에 따로 기재 필요 없음
[웹 폰트 사용하기](https://wit.nts-corp.com/2017/02/13/4258)
[웹 글꼴 최적화](https://web.dev/fast/#optimize-webfonts)
```
### Vertical-Align (수직 정렬)
`vertical-align: baseline|length|sub|super|top|text-top|middle|bottom|text-bottom|initial|inherit;`
```
vertical-align: baseline; (부모 기본 값)
vertical-align: sub; (부모 아래 첨자 기준선)
vertical-align: super; (부모 위첨자 기준선)
...
```
- 인라인 요소 또는 테이블 셀 상자의 수직정렬을 지정함 (적용 가능)
- 대부분의 부모요소에 상대적으로 정렬됨
### Text-align (텍스트 정렬)
```
text-align:left;
text-align:right;
text-align:center;
text-align:justify; (양끝 정렬)
```
- text-align은 inline-level에 적용됨
- block-level을 text-align으로 정렬할 수 없음 (block-level은 margin: 0 auto로 설정)
### Text-Indent (텍스트 들여쓰기)
`text-indent: length|initial|inherit;`
```
text-indent: 1em; (문단의 첫줄 들여쓰기, 음수 사용가능)
text-indent: 40px;
text-indent: 15% (value는 텍스트를 포함하는 컨테이너 블록의 폭 기준)
```
### Text-Decoration (텍스트 장식)
`text-decoration: text-decoration-line text-decoration-color text-decoration-style|initial|inherit;`
```
text-decoration: none;
text-decoration: overline; (위에 줄)
text-decoration: underline; (밑줄)
text-decoration: line-through; (취소선)
```
### 단어 관련 속성
1) white-space:  
- normal: 자동으로 줄바꿈
- nowrap:공백이 무시되고 한줄로 쭉 적힘 (말줄임 표현할 때 사용)
- pre: 코드에 사용한 그대로 화면에 표시할 때 사용
- pre-line, pre-wrap...
2) letter-spacing: (자간)  
- normal: 기본 (0px과 흡사)
- px (음수값도 사용 가능)
3) word-spacing: 단어간 간격
4) word-break: 문자열을 어떻게 자를 것인지에 대한 것
5) word-wrap: 영역바깥으로 넘어가는 텍스트를 어디서 자를지에 대한 것
### display (요소의 rendering box 유형을 결정)
```
display: none; (화면에 보이지 않음)
display: inline; (컨텐츠 만큼만 차지)
display: block; (행을 다 차지)
display: inline-block; (인라인 요소처럼 (랜더링)배치되지만 block level의 성질을 가짐-같은 행에 여러개 배치 가능 + block 속성 유지)
display: flex;
display: inline-flex;
display: table;
display: table-cell;
...
```
- Display와 Box model의 관계
```
display   width   height   margin   padding   border
block       O       O        O         O        O
inline      X       X       좌/우     좌우     좌/우
inline-     O       O        O         O        O
block 
```
### Visibility (요소를 어떻게 숨길 것이지 결정)
`visibility: visible|hidden|collapse|initial|inherit`
```
visibility: visible; (보임 기본값)
visibility: hidden; (솜김, 자신의 바스 영역은 유지-margin까지 모두 포함)
visibility: collapse; (셀간의 경계를 무시하고 숨김-박스영역 없음, 테이블의 행과 열 요소에 적용됨//IE나 Firefox/, 잘 사용 X)
```
- display: none; -> 아예 화면에 랜더링 되지 않음, 화면에 보이지 않지만 제공해야 된다면 hidden 사용
### Float
`float: none|left|right|initial|inherit;`
- 요소를 보통의 흐름에서 벗어나 띄워지게 함
- 주변 텍스트나 인라인요소가 주위를 감싸는 특징이 있음
- 대부분 요소의 display 값을 block으로 변경함 (예외-inline-table,flex 등)
### Clear (floating 된 요소의 영향에서 벗어나 다음 행으로 이동)
`clear: none|left|right|both|initial|inherit;`
```
clear: none; (기본값)
clear: left; (왼쪽 요소 float의 영향에서 벗어남)
clear: right; (오른쪽 요소 float의 영향에서 벗어남)
clear: both; (양쪽에 있는 float의 영향에서 모두 벗어남)
```
- block-level 요소만 적용 가능 / inline-block은 inline요소기 때문에 적용 X
```
자기 집안의 일은 자신이 처리하기 위에 새로운 태그를 마지막에 생성하기도 함
<span class="" style="display: block; clear:both">
</span>
```
### Posiition & Offset (요소의 위치를 원하는 곳으로 이동 시킬 때 사용)
```
position: static; (기본값, 정상흐름 대로 배열, 좌표설정 안됨, offset에 변화가 일어나지 않음)
position: relative; (상대위치, 정상흐름 대로 배열/ top + -> 아래로, left + -> 오른쪽으로)
position: absolute; 절대위치, 정상흐름에서 벗어나 offset 이동 display 값을 block으로 가짐
, 부모가 상대/절대위치의 기준점이 됨-부모의 position 값이 static인 경우 조상의 position 값이 static이 아닐 때까지 거슬러 올라가 기준으로 삼는다)
position: fixed; (고정위치, 뷰포트-[화면에 보여지는 영역] 상에서 offset 이동, 부모위치에 영향 안받음)
```
 - 좌표값 지정
```
top: 50%;
left: 10px;
bottom: -10px;
right: auto;
```
### z-index (박스가 겹치는 순서를 지정)
`z-index: auto|number|initial|inherit`
- position 값이 static이 아닌 경우 지정가능
- 순서 값이 없을 경우 생성순서에 따라 쌓임
- 부모가 z-index 값이 있을 경우 부모 안에서만 의미 있음
- 큰 값이 가장 위쪽. 음수 사용 가능