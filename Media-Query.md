## Media Query
- 각 미디어 매체(screen, print)에 따라 다른 스타일 시트를 적용할 수 있게 만드는 것
`@media media queries{...}`  
- media queries가 참이라면 {...}에 해당되는 스타일 규칙 적용
**Media types** (미디어 타입):  
실무 사용- all, print, screen
**Media Features** (미디어 특성):  
실무 사용- width(뷰포트의 가로), orientation(가로모드,세로모드 구분)

```
media_query_list
  : S*[media_query[','S*media_query]*]?
;
media_query
  : [ONLY|NOT]? S*media_type S* [AND S*expression]*   (1)
 | expression[AND S* expression]*                     (2) -> 둘 중 한가지 방식으로 작성
;
expression
  : '(' S* media_feature S* [':' S* expr]? ')' S*
;
```
* S* - 공백 관련 문자, [] - 생략가능, a|b - a or b, []? - 한번이나 없거나, []* - 0 or 1 or 그이상, '(' / ':' - 실제로 문자가 그대로 들어가야 함

1) 여러 개의 미디어 쿼리로 이루어진 리스트로 작성할 수 있다
2) 미디어 타입 또는 표현식 단독으로도 작성할 수 있다
3) 표현식은 값이 없어 특성 이름만으로 작성할 수 있다

