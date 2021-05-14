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