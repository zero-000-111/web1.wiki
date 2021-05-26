## Media Query
- 각 미디어 매체(screen, print)에 따라 다른 스타일 시트를 적용할 수 있게 만드는 것
`@media media queries{...}`  
- media queries가 참이라면 {...}에 해당되는 스타일 규칙 적용
**Media types** (미디어 타입):  
실무 사용- all, print, screen
**Media Features** (미디어 특성):  
실무 사용- width(뷰포트의 가로), orientation(가로모드,세로모드 구분)
### 문법
```
media_query_list
  : S*[media_query[','S*media_query]*]?
;
media_query
  : [ONLY|NOT]? S*media_type S* [AND S*expression]*   (1)
 | expression[AND S* expression]*                     (2) -> 둘 중 한가지 방식으로 작성
;
expression
  : '(' S* media_feature S* [':' S* expression]? ')' S*
;
```
* S* - 공백 관련 문자, [] - 생략가능, a|b - a or b, []? - 한번이나 없거나, []* - 0 or 1 or 그이상, '(' / ':' - 실제로 문자가 그대로 들어가야 함

1) 여러 개의 미디어 쿼리로 이루어진 리스트로 작성할 수 있다
2) 미디어 타입 또는 표현식 단독으로도 작성할 수 있다
3) 표현식은 값이 없어 특성 이름만으로 작성할 수 있다

```
@media screen {...} : 미디어 타입이 screen이면 적용  
@media screen and (min-width: 768px) {...} : 미디어 타입이 screen이고 width가 768px 이상이면 적용
- prefix-min 활용을 통해 보다 대응적으로 적용 but, orientation, grid, scan에는 prefix 적용 불가
* width:길이 px
  orientation: portrait(세로가 긴) landscape (가로가 긴)
@media (min-width: 768px) and (max-width:1024px) {...} : and는 연결된 모든 표현식이 참이여야 적용 
- media type 명시안하면 all로 판단
@media (color-index) : 미디어 장치가 color-index를 지원하면 적용
- color-index 값 생략해서 적용시
@media screen and (min-width:768px), screen and (orientation:portrait),...
- ,(쉼표)의 경우 둘 중 하나라도 참이되면 적용
@media not screen and (min-width:768px) : not(screen and (min-width:768px))
- not 키워드는 하나의 media_query 전체를 부정
```
### 적용방법
1. @media - @media screen and (color)
- css 파일이나 html의 style 태그내에 선언 가능
- 가장 많이 사용하는 방법
2. <link media=""> - <link rel="stylesheet" media="screen and(color)" href="example.css">
3. @import - @import url(example.css) screen and (color)
