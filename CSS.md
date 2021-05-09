#CSS
Cascading Style Sheets (스타일 규칙을 정하는 것)
- html 을 꾸며주는 언어
- html이 웹페이지의 정보를 표현한다면, CSS는 html을 보기 좋게 디자인하는 역할   
`http://www.csszengarden.com`

## CSS 문법
-선택자(selector); h1
-속성(property); color <-> HTML에서는 attribute (서로 다르기 때문에 구별)
-값(value) ; yellow
-선언(declaration) ; color:lyellow
-선언부(declaration block) ; {color:yellow'fontsize:2em}
-규칙(rule set) ; selector와 선언부 그리고 하나의 선언간의 개행 가능
```
h1{color:yellow;font-size:2em;}
```
### 주석
```
/*내용*/
```
### CSS 적용방식
1) Inline:    
```
<p style="color:gray;"></p>
```
2) Internal:   
```
<head>
   <style>
      p{color:gray;}
   </style>
</head>
```
3) External (외부 style sheet):   
`<link rel="stylesheet" href="css/style.css">`
4)@import (잘 쓰이진 않지만 이런 방법도 존재)  
### 선택자(SELECTOR)
1) 요소 선택자(태그):  
`h1{color:yellow;}`   
`h1,h2,h3{color:yellow;} => 그룹화`  
`*{color:yellow;} => 전체선택자(문서 내의 모든 요소 선택)`  
`h1{color:yellow;fondt-size:2em} => 선언 그룹화`