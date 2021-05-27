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
## 실습
```
<!DOCTYPE html>
<html lang="ko'>
<head>
  <meta charset="utf-8">
  <title>Media Queries </title>
  <style>
    @Media screen and (max-width:767px){
        body{background-color:gold;}
    }
    @Media screen and (min-width:768px) and (max-width:1024px){
        body {background-color:lightblue;}
    }
    @media screen and (min-width:1025px){
        body{background-color:lightpink;}    ----> 크게에 따라 배경색상 바꾸기
    @media print {
        a {text-decoration:none;}
        a:after{
            display: inline;
            content: "("attr(href)")"
        }

    }        ---> 웹 페이지를 인쇄하는 경우의 스타일 추가
  </style>
</head>
<body>
  <p>
  W3C는 <a href="https://www.wr...">CSS3 미디어쿼리 문서</a>를 2012년 6월에 표준 권고안으로 제정하였습니다
  </p>
  <p>
  또한, 기존의 미디어쿼리 개선 작업을 진행 중이며, 2017년 9월에 <a href="https:...">미디어쿼리 레벨4</a>를 발표했습니다.
  이 문서는 현재 유력 표준 권고안입니다
  </p>
</body>
</html>
```
- [참고 예시 사이트](https://mediaqueri.es/)
- 뷰포트 이해하기