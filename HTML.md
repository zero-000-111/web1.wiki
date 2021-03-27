# 1. HTML 이해하기

HTML(Hyper Text - 링크 Markup Language - 정보를 구조적으로 표현 가능한 언어)

### (1) 태그 
-요소(element) => 여는 태그, 내용, 종료/닫는 태그
- `<h1>hello, HTML</h1>`
### (2) 속성
- 이름="값" 또는 '값'으로 구성
- 여러개의 속성 추가 가능 (속성의 선언 순서는 중요하지 않음)   `<h1 id="title" class="test">Hello, HTML</h1>`

### (3) 태그 중첩
- 올바른 예: `<h1> Hello, <i>HTML</i></h1>`
- 잘못된 예: `<h1> Hello, <i>HTML</h1></i>`
- 태그를 중첩할 때는 부모 태그 안에서만 한다

### (4) 빈 태그
- 시작 태그만 존재하여 내용이 들어갈 수 없음
- 대표적으로 브라우저가 직접 화면에 내용을 그려줘야 하는 경우가 있어 replacement 태그라고도 불림 (전부는 아님)

### (5) 공백
- 기본적으로 한칸 이상의 공백 무시 (아래 세 코드 결과는 동일)
```
<h1>Hello, HTML</h1>
<h1>Hello,       HTML</h1>
<h1>Hello, 
     HTML
</h1>
```
### (6) 기본 구조
```
<!DOCTYPE html> 바라우저에 문서가 어느 버전으로 작성되었는지 브라우저에 알려주는 역할
                웹표준과 관련
<html lang="ko"> 
  <head>        문서의 기본 설정을 선언하는 태그나 외부 파일을 연결하는 역할을 하는 태그
    <meta charset="UTF-8">
    <title>HTML</title> 
  </head>
  <body>
    <h1>Hello, HTML</h1>
  </body>
</html>
```
# 2. HTML 태그
