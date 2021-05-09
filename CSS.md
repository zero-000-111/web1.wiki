# CSS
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
2) Class 선택자
```
<head>
.foo{font-size:}
.bar{color:blue;}
</head>
<dt class="foo">HTML</dt>
<p class="foo bar"></p> => 다중 클라스
```
3) ID 선택자
```
#bar{background-color:yellow;}

<p id="bar">id 선택자는 해쉬 기호를 사용합니다</p>
```
- Class 선택자와의 차이점: ID는 문서내에 유일한 요소에 사용
### 선택자의 조합
- 요소와 클래스의 조합   
`p.bar{...}`  
- 다중 클래스  
`.foo.bar{...}`  
- 아이디와 클래스의 조합  
`#foo.bar{...}`  
### 속성 선택자
- 단순 속성으로 선택  
`p[class]{color:silver;}  => class를 속성으로 갖는 요소에 적용`  
`p[class][id]{text-decoration:underline;}`  
- 정확한 속성값으로 선택  
```
p[class="foo"]{color:silver;}
p[id="title"]{text-decortation:underline;}
```
- 부분 속성값으로 선택  
1) [class~="bar"]: class 속성의 값이 공백으로 구분한 "bar" 단어가 포함되는 요소 선택  
2) [class^="bar"]: class 속성의 값이 "bar"로 시작하는 요소 선택  
3) [class$="bar"]: class 속성의 값이 "bar"로 끝나는 요소 선택  
4) [class*="bar"]: class 속성의 값이 "bar" 문자가 포함되는 요소 선택
### 문서 구조 관련 선택자
1) 자손 선택자  
`div span{color:red;} => div 요소의 자손 span 요소를 선택`
2) 자식 선택자
`div > span{color:red;} => div 요소의 자식인 span 요소 선택`
3) 인접 형제 선택자
`div + span{color:red;} => 형제 중에서도 인접한 요소 span 선택`
4) 조합해서 사용 가능  
`body > div table +ul{...}`
### 가상 선택자
1) 가상 클래스(pseudo class): 미리 정의해놓은 상황에 적용이 되도록 약속되어있는 보이지 않는 클래스
```
:pseudo-class{
   property:value;
}   => 이미 존재 // 어떤 가상 클래스가 있는지 찾아보고 적용
```
- 문서 구조와 관련된 가상 클래스
```
li:first-child{color:red;}   => 첫번째 자식 요소 선택
li:last-child{color:blue;}   => 마지막 자식 요소 선택
```
- 링크 관련된 가상 클래스
```
a.link{color:blue;} => 하이퍼링크이면서 아직 방문하지 않은 앵커 (href 속성이 존재하는 요소)
a.visited{color:gray;} => 이미 방문한 하이퍼링크를 의미 (방문하면 visited class 적용됨)
```
- 사용자 동작 관련 가상 클래스
```
a:focus{background-color:yellow;}  => 현재 입력 포커스를 갖고 있는 요소에 적용
a.hover{font-weight:bold;}         => 마우스 포인터가 위치해 있는 요소에 적용
a.active{color:red;}               => 사용자 입력에 의해 활성화된 요소에 적용
```
### 가상 요소
: 미리 정의해놓은 위치에 삽입이 되도록 약속되어 있는 보이지 않는 요소
- :before: 가장 앞에 요소를 삽입
- :after: 가장 뒤에 요소를 삽입
- :first-line: 요소의 첫 번째 줄에 있는 텍스트
- :first-letter: 블록 레벨 요소의 첫 번째 문자
```
p:before{color:red; content:"before 가상 요소를 활용한 내용"} => p 요소 맨 앞에 추가
p:after{color:red; content:"after 가상 요소를 활용한 내용"}
p:first-line{color:yellow;}...
```
### 구체성(명시도)
- 구체성은 선택자를 얼마나 명시적으로 선언했느냐를 수치화 한 것
- 0,0,0,0   => 좌측에 있는 값이 클수록 구체성이 큼
```
0,1,0,0,: 선택자에 있는 모든 id 속성값
0,0,1,0 : 선택자에 있는 모든 class 속성값. 기타속성, 가상 클래스
0,0,0,1 : 선택자에 있는 모든 요소, 가상 요소
0,0,0,0 : 전체 선택자/ 조합자(> +)는 0,0,0,0 을 갖는다
1,0,0,0 : Inline style로 선언된 규칙
!important : 구체성을 모두 무시하고 우선권을 갖는다
 ```
### 상속
- 자식 요소는 부모의 속성을 상속받는다
- 하지만, box model 속성들은(margin, padding, backgroud,border...) 상속되지 않는다
- 상속된 선언의 구체성은 아무런 구체성을 가지지 않으며 따라서 0,0,0,0 즉 전체 선택자에도 순서가 밀릴 수 있다
### 캐스케이딩  
구체성이 같은 두 규칙이 동일한 요소에 적용된다면  
- 중요도 & 출처:  
기본적으로 !important로 선언된 모든 규칙은 그렇지 않은 규칙보다 우선한다  
(CSS의)출처는 제작자, 사용자, 사용자 에이전트(User Agent)로 구분한다  
```
우선순위
1. 사용자 !important 스타일
2. 제작자 !important 스타일
3. 제작자 스타일
4. 사용자 스타일
5. 사용자 에이전트 스타일
```
- 구체성
- 선언 순서 : 나중에 선언된 선언이 우선됨
