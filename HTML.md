# 1. HTML 이해하기

HTML(Hyper Text - 링크 Markup Language - 정보를 구조적으로 표현 가능한 언어)

### (1) 태그 
-요소(element) => 여는 태그, 내용, 종료/닫는 태그
- `<h1>hello, HTML</h1>`
### (2) 속성
- 이름="값" 또는 '값'으로 구성
- 여러개의 속성 추가 가능 (속성의 선언 순서는 중요하지 않음)  
`<h1 id="title" class="test">Hello, HTML</h1>`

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
<!DOCTYPE html> 
<html lang="ko"> 
  <head>       
    <meta charset="UTF-8">
    <title>HTML</title> 
  </head>
  <body>
  </body>
</html>
```
# 2. HTML 태그

### 제목(Heading)
- 문서 내에 제목을 표현할 때 사용한다   
`<h1></h1>`
### 단락과 개행(Paragraph, Linebreak)   
```
<p> This is first paragraph </p>
<p>
This is second paragraph. <br>
This is second paragraph.
</p>
```
### 택스트 관련 태그들(B, I, U, S)   
-`<b></b>`<b>: 글자를 굴게 표현한다   
-`<i></<i>>`<i>: 글자를 이탤릭체로 표현한다   
-`<u></u>`<u>: 글자에 밑줄을 표현한다   
-`<s></s>`<s>: 글자에 중간선을 표현한다   
### 앵커(Anchor)
- 다른 문서로 이동할 수 있는 링크를 생성한다
- href(hyper reference): 링크의 목적지가 되는  URL을 지정한다 / 꼭 링크가 아니어도 #id(내부링크)와 같이 특정 엘레멘트로 이동 가능
- target: 링크된 리소를 어디에 표시할지를 나타냅니다 (속성값: _self(기본값), _blank(새로운 탭/창으로 이동), _parent, _top)
- 참고 사이트: developer.mozilla / MDN web docs
```
<a href="http://www.naver.com/" target="_blank">네이버</a>
```
### 의미없이 요소를 묶기 위한 태그(Container)
- 별다른 의미없이 다른 목적으로 필요할 때 사용한다
- `<div>`: block-level / 한줄을 다 채워서 표현됨
- `<span>`:inline-level / 라인위에 표현됨 
```
<div>
    <span> Lorem </span> ipsum dolor sit.
</div>
```
### 리스트(ul, ol, dl)
- 중첩 가능 / 이때 ul or ol 태그의 자식으로는 li만 올 수 있다(div, span 안됨)
- `<ul>`(unordered list): 순서가 없는 리스트
- `<ol>`(ordered list): 순서가 있는 리스트
```
<ul or ol>
   <li>내용a</li>
   <li>내용b<li>
   <li>내용c</li>
</ul or ol>
```
-`<dl>`: description list로 용어를 설명하는 리스트
-`<dt>`: definition term로 용어를 구분한다
- `<dd>`: defitnition description로 용어의 정의를 나타낸다
```
<dl>
    <dt>리플리 증후군</dt>
    <dd> 증후군 설명</dd>
    <dt>언더독 효과</dt>
    <dd> 언더독 효과 설명</dd>
</dl>
```
### 이미지(Image)
- 문서에 이미지를 삽입한다
- src: 이미지 경로를 지정한다 / 상대경로 = ./(현재폴더) , ../(상위폴더), folder/(하위폴더) <-> 절대경로 = 전체 경로 기입(파일/웹페이지)
- alt: 이미지의 대체 텍스트를 입력한다
- width/height: 이미지의 크기를 지정한다 / 보통 css 사용하지만 크기를 고정시켜야 한다면 기능적 측면에서 속성 사용이 유용할 수 있음   
<h3>img 종류</h3>
 <ol>
    <li> gif: 색상 제한적이지만 욕량 작고, 애니메이션과 투명 이미지 가능</li>
    <li> jpg: 높은 압축률과 자연스러운 색상표현 가능, 사진이나 일반적인 그림에 사용</li>
    <li> png: jpg와 비교했을 때, 이미지 손실이 없고 투명과 반투명 모두 지원</li>
 </ol>

```
<img src="./pizza.jpg" alt="피자" witdth="400">
```
### 표(Table)
- `<td>, <th>`: 데이터 셀
- `<tr>`: 행
- `<table>`: 표
```
3행 4열 테이블
<table>
  <tr>
    <td></td><td></td><td></td><td></td>
  </tr>
  <tr>
    <td></td><td></td><td></td><td></td>
  </tr>
  <tr>
    <td></td><td></td><td></td><td></td>
  </tr>
</table>  => css로 추가적인 표현을 해야 함
```
#### 관련 태그
- `<caption>`:표의 제목, table태그의 자식으로 가장 위에 선언
- `<thead>`: 제목행을 그룹 , 자식으로 `<th>`를 사용하여 굵게 나타남
- `<tfoot>`: 바닥행을 그룹 , 보통 내용의 합계를 나타날 때 사용 , table 태그 안에 tbody 태그 보다 먼저 선언되어도 표 마지막 줄에 표시
- `<tbody>`: 본문행을 그룹
```
<table>
    <caption>Monthly Savings</caption>
    <thead>
       <tr>
          <th>Month</th>
          <th>Savings</th>
       </tr>
    <tfoot>
       <tr>
          <td>Sum</td>
          <td>$180</td>
       </tr>
    </tfoot>
    <tbody>
       <tr>
         <td>January</td>
         <td>$100</td>
       </tr>
       <tr>
         <td>Febuary</td>
         <td>$80</td>
       </tr>
    </tbody>
</table>
```
#### 관련 속성
- colspan: 셀을 가로방향으로 병합 `<td colspan="2"></td>`: 셀 2개를 합쳐서 1개 인것 처럼 사용
- rowspan: 셀을 세로방향으로 병합
### 폼 관련 요소(Form)
- 서버에 데이터를 전달하기 위한 요소
- `<Input type="" placeholder=""(값을 입력하기 전에 노출되는 값)>`:   
 type 속성값 -> text, password, radio, checkbox, file, image, submit, reset, button   
radio/checkbox   
- radio와 checkbox 에 경우 name 속성을 통해 같은 속성의 버튼임을 표현
```
남자 <input type="radio" name="gender"> 여자 <input type="radio" name="gender">  => 하나 누르면 다른쪽 취소됨
```
- checkbox는 중복 체크 가능
- radio 나 checkbox에 checked 속성 부여하면 체크된 상태로 표시됨   
`<input type="checkbox" checked>`   
file   
- 컴퓨터에 있는 파일 첨부에서 서버에 올릴 때 사용   
reset
- 값을 초기 상태로 변경   
button   
- 개발자가 커스텀해서 사용해야 하는 기본 버튼 생성
- image도 동작이 동일하나 src 속성을 통해 이미지 삽입 가능
### Select 요소
- 몇개의 선택지를 노출시키고 그중 하나를 고르도록 함
- selected 속성을 통해 초기 선택 지정 가능
```
<select>
    <option>서울</option>
    <option>경기</option>
    <option>강원</option>
</select>  => 필터 펼치듯이 리스트 노출되면서 하나 선택 가능
```
### Textarea 요소
- 여러 줄 텍스트 입력자
```
<textarea col="30" rows="5" placeholder="여기에 적어주세요">   => col/row 속성으로 영문 기준 줄 당 30글자 5줄 적을 수 있게 설정됨
</textarea>                                                   => 아무것도 적지 않으면 "여기에 적어주세요"가 표시됨 
```
### Button 요소
- submit, reset, button
- Vs. `<input type="submit|reset|button>`: 안에 빈태그
```
<button type="submit">전송</button>
<button type="reset">취소</button>   => 안에 내용을 채울 수 있기 때문에 스타일 측면에서 더 유용 / 위의 input 태그와 동일하게 생성 가능 but image는 안됨
```
### Label 요소
- 폼 컨트롤과 연결 시켜주기 위함으로 웹 접근성 향상에 도움이 된다.(필수적)
```
<label for="username">이름</label>
<input type="text" id="username">     => id와 for 속성값을 동일하게 가져가는 것이 중요
                                      => 이름과 텍스트가 연결됨(위의 두 코드) - 이름을 누르면 텍스트가 선택됨
<label for="userlocation">사는 곳</label>
<select id="userlocation">
    <option>서울</option>
    ....
</select>
```
### Fieldset, Legend 요소
- `<fieldset>`: 여러개의 폼을 그룹화하여 구조적으로 만들기 위해 사용
- `<legend>`: 폼 요소 제목으로 fieldset 요소 내부에 작성
```
<fieldset>
    <legend>필수로 입력해야 하는 정보</legend>
    ....
</fieldset>
<fieldset>
    <legend>부가적인 정보</legend>
</fieldset>                         => 폼을 원하는 영역으로 그룹화하여 관리할 수 있음
```
### Form 요소
- 폼 데이터를 그룹화하여 서버에 전송한다 // 묶인 폼 요소는 각 그룹마다의 적절한 전송방식 및 주소로 전송될 수 있게 한다
- action: 폼 데이터를 처리하기 위한 서버의 주소
- method: 데이터를 전송하는 방식을 지정(get, post)
```
<form action="..." method="   ">
...
</form>
```
method   
- get 방식:url에 붙어서 정보 전송 (민감한 정보x)
- post 방식: 감춰서 정보
### 콘텐츠 모델
1) Metadata   
  : 콘텐츠의 style(표현), script(동작)을 설정하거나 다른 문서와의 관계 등의 정보를 포함하는 요소   
예) base, link, meta, noscript,sytle, title
- head 태그 내에 들어가는 태그들
2) Flow
  : 문서에 사용되는 대부분의 요소 (일부 metadata태그들은 제외)
3) Sectioning
  : 해당 푸터의 범위를 결정하는 요소, 아웃라인이 있음
예) article, aside, nav, section
4) Heading
  : 섹션에 헤더를 정의하는 요소
예) h1, h2, h3...
5) Phrasing
  : 문서의 텍스트이며 문단 내부 레벨로 마크업 하는 요소
예) a, abbr, audio, b ...
6) Embedded
  : 이미지, 비디오, 플래시 등 외부 컨텐츠를 표현하는 요소 (모두 Phrasing model)
예) audio, canvas, embed , iframe, img...
7) Interactive
  : 사용자와 상호작용 하는 요소
예) a, button, input, select...
### 시멘틱(의미론적인) 마크업
  : 컴퓨터(브라우저)가 잘 이해할 수 있는 코드
- 의미에 맞는 요소를 사용
- 문서의 구조화
- 인간과 기계가 모두 이해할 수 있는 것이 목표
아래의 코드는 같은 모습을 보이지만 의미가 다르다
```
<b>굵은</b> vs <strong>중요한</strong> - strong 태그는 브라우저가 중요한 태그를 굴게 표현해 준 것 뿐
<i>기울어진</i> vs <em>강조하는</em>
<u>밑줄친</u> vs <ins>새롭게 추가된</ins>
<s>중간선이 있는</s> vs <del>삭제된 </del>
```
### Block & Inline level
- block level 요소: 한줄의 하나의 요소를 표시   
일반적인 모든 요소를 포함하며, div, h1, p, ul, table 등
- inline level 요소: 한줄의 여러 요소를 표시   
block level의 자식 요소이며, span, i, img, em, strong 등   
+ block level을 자식으로 가질 수 없으나 a 태그는 예외(html5)



