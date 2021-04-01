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
- radio와 checkbox 에 경우 name 속성을 통해 같은 속성의 버튼임을 표현
```
남자 <input type="radio" name="gender"> 여자 <input type="radio" name="gender">  => 하나 누르면 다른쪽 취소됨
```
- checkbox는 중복 체크 가능
- radio 나 checkbox에 checked 속성 부여하면 체크된 상태로 표시됨   
`<input type="checkbox" checked>`



