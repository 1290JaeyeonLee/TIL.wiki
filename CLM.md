
# 	CLM 제작



## 0. 디자인 시안
- 먼저, xd파일에 서체가 있는지 확인하고 없으면 서체 요청하기
- xd -> Zeplin으로 옮기기
- 좌측상단, 좌측, 좌측하단은 veeva앱의 자체 버튼들이 있는 자리이므로 디자인상 요소가 있으면 겹쳐보임

## 1. 프로젝트 설치

- Projects 폴더 내부에 프로젝트 폴더 만들기

- create-veeva-project : https://www.npmjs.com/package/create-veeva-project

```bash
npx create-veeva-project Test_sc01-2020
```

```bash
? Name of Veeva root Presentation 
	Test_sc01-2020 // 폴더명
? Total number of Slide? 
	10 // 슬라이드 페이지 갯수
? Name of Veeva Product 
	Productname_2020_Tri // 프로덕트 이름 
? Do you want to seperate Main and Add? 
	No // 폴더 분리 (?)
? Initalize a git repository? 
	Yes
```

>[네이밍]
>
> - Name of Veeva root Presentation
>   - ex) Test_sc01-2020
> - Name of Veeva Prodcut
>   - `Product Name_년도_약이름`
>   - ex) CM934_2020_Prograf

- 이노부스트리아에서 캠페인 ID클릭해서 상단 제목 확인하기



## 2. 파일 변경
- .gitignore 파일 만들기
- dist 폴더,  screenshots 폴더 생성하기
- Share 폴더를 프로젝트 폴더 안으로 이동 : gulp
- mt.js 내용 변경하기
-  gen-zip.sh 파일 경로 변경하기 



- gen-scss.sh추가
- _unit.scss 추가



## 3. sh 파일 경로 확인하기


- 명령어 입력 전에 경로 확인
- 미리 폴더 백업, git저장소에 올리기


```
  # Directory to common shared
  SHARED_DIR=/Users/inno/Projects/Astellas/Betmiga_sc01-2020/Betmiga_sc01-2020/shared
```



### - sh 파일
- gen-zip.sh
	- zip 파일 생성
- gen-thumb.sh
   - screenshot 파일 생성

#### - 명령어 실행

```bash
bash gen-zip.sh

bash gen-thumb.sh
```





## 4. 폴더 구조


```
// NesinaAct-sc03-2020


- dist // zip파일목록
- screenshots // 캡쳐이미지 파일목록
- node_modules

- NesinaAct-sc03-2020 (현재 프로젝트)
	- NesinaAct-sc03-2020_000
		- css
			- style.css
		- images
			- background.jpg
			- m_img1.png
		- js
			- local.js
		- index.html
		- thumb.png
			
	...
	
	- shared // 공통
		- css
			- style.css
		- font
		- images
		- js
			- mt.js // veeva-library.js에서 필요한 기능 가져옴
ls			- presentation.js // 주로 사용
			- config.js // 주로 사용
		
    	- 기타 라이브러리
			- jquery.ui.touch-punch.js // 드래그?
			- ClickStream.js // 페이지 트랜지션?
			- fastclick.min.js // 모바일웹에서 터치딜레이를 없애주는 라이브러리
			- hammer.min.js // 모바일웹 터치 제스쳐. -> swipe기능으로 슬라이드 넘김
			...
			
- gen-thumb.sh
- gen-zip.sh
- gulpfile.js // gulp로 shared파일 자동 생성
- package.json
- package-lock.json
- vault.csv

```



## 5. 코드


### [HTML]
#### - 마크업할 영역 정하고 분리하기
- 고정영역
- 변경영역(애니메이션 영역) 
- 클릭영역 (팝업, 링크 등)
- 텍스트는 거의 이미지로 함

#### - container영역 ,  background영역 분리

-  container는 swipe event 받으려면 최상단에 위치
-  conatianer 영역에`.swipe-area`, `.swipe-right` 클래스 추가하기

#### - 네비게이션 영역 

- navi_wrap
- `.gotoSlide` 클래스 추가하기


#### - 링크 영역
- `data-slide`속성 추가하기

#### - PI 스크롤 영역
- scroll 클래스
- iscroll.js 제이쿼리 사용

#### - popup 영역
- reference 클릭했을 때 나오는 팝업영역


#### - range slider 영역
- jquery.ui.js의 slider기능 사용
https://jqueryui.com/slider/#range





### [CSS]
####  - 반응형 X, 아이패드, 아이패드 프로 대응
#### - vh, vw 단위 사용하기
  - vh : viewport 높이의 1%
    - 창 전체의 높이는 100vh
  - vw : viewport 너비의 1%
    - 창 전체의 너비는 100vw
- position사용하는 경우 right 대신 left값 쓰기

###  - 공통 스타일
- share 폴더에 폰트, 리셋 위치시키기
- body, container width. height 100%로 변경
- 자주쓰는 스타일 정리
	- 가운데 정렬
	- 애니메이션
		- 위치, 페이드인..  	

### - z-index 신경써서 코딩



### [JS]

#### config.js
- veeva swipe관련 페이지. 세션 스토리지에 저장여부

```js
// 스와이프로 PI페이지 보여주려면 아래에 추가
// << 세션 스토리지에 히스토리를 남기는 페이지들>>
pagesAll: [
   'Prograf_sc04-2020_000',
   'Prograf_sc04-2020_001',
   'Prograf_sc04-2020_PI'
],


// PI페이지 확인 후 이전페이지 확인시 코드 작성
// << 세션 스토리지에 히스토리를 남기지 않는 페이지들>>
  com.vclm.add = {
    presentation: "Betmiga_sc01-2020",
    veevaSwipe: "1",
    vclmAnimations: "1",
    vclmPortrait: "0",
    pagesAll: [
       "Betmiga_sc01-2020_010",
       "Betmiga_sc01-2020_PI",
       "Betmiga_sc01-2020_REFS"
    ],
    pagesTitles: []
 };
```

---

### 슬라이드 링크 추가하기

```html
 <div class="navi navi-pi gotoSlide" data-slide="Adcetris-sc03-2020_PI"></div>
```

```js
$(document).ready(function () {
	// 버튼 클릭시 슬라이드 넘어감
  $(".btn_next").on("click", function () {
    com.vclm.mt.gotoSlide("Xtandi_sc02-2020_001");
  });
  
  // 버튼 클릭시 종료
  $(".close").on('click',function(){
      com.vclm.mt.closeSlide();
    })
  
  
  // 특정 슬라이드로 이동	
   mc.on("swipeleft", function (ev) {
    if (!swipeLeftOn) return;
    com.vclm.mt.gotoSlide("Xtandi_sc02-2020_010");
  });
  
	// closeSlide : 히스토리백
  mc.on("swiperight", function (ev) {
    if (!swipeRightOn) return;
    com.vclm.mt.closeSlide();
  });

	// 전 페이지 설정?  
   mc.on("swiperight", function (ev) {
    if (!swipeRightOn) return;
    com.vclm.mt.gotoPreviousSlide();
	});
  
  // 다음페이지?
  mc.on("swipeleft", function (ev) {
    if (!swipeRightOn) return;
    com.vclm.mt.gotoNextSlide();

	});
});


```



#### - jQuery 플러그인

##### hammer.min.js

- 스와이프 영역

```html
// 순서대로 스와이프하는 것이 아니라 지정하는 경우 customswipe
   <div id="container" class="customSwipe swipe-area swipe-right">
```


```js
function hasClass(element, cls) {
    return (" " + element.className + " ").indexOf(" " + cls + " ") > -1;
}

var swipeArea = document.getElementsByClassName("swipe-area")[0];
var swipeRightOn = hasClass(swipeArea, "swipe-right");

var mc = new Hammer(swipeArea);
/* Go to next slide on swipe left */
mc.on("swiperight", function (ev) {
    if (!swipeRightOn) return;
    com.vclm.mt.closeSlide();
});
```





##### iscroll.js
- 특정 영역 스크롤 /  스크롤바 스타일링?
- 공식 사이트 : https://github.com/cubiq/iscroll

```js
const myScroll1 = new IScroll(".scroll1", {
    mouseWheel: true,
    scrollbars: true,
});
```



##### ClickStream.js

- survey 보내는 것 같음

```js
const makeClickStream = ()=>{
    const survey = new SurveyClickStream(
        "EGFRm 환자 치료 시, 타그리소 1차로 시작하시는 것을 선호하시나요? 2차로 치료하시는 것을 선호하시나요?",
        "EGFRm 환자 치료 시, 타그리소 1차로 시작하시는 것을 선호하시나요? 2차로 치료하시는 것을 선호하시나요?",
        getAnswer(),
        'create'
    );
    return survey;
}
const getAnswer = ()=>{
   let value = $('.btn_survey.active').data('answer');
   return value
}
```



##### fastclick.js
- 물리적 탭과 모바일 브라우저에서 클릭 이벤트 발생 사이의 300ms 지연을 제거하기 위한 간단하고 사용하기 쉬운 라이브러리이다.
- 목적은 현재의 논리에 대한 간섭을 피하면서 응용 프로그램이 덜 지연되고 더 응답성이 좋아지도록 하는 것이다.
- 지연이 생기는 이유 : 모바일 브라우저는 클릭이벤트를 실행하기 위해 버튼을 누를 때부터 약 300ms를 기다림. 브라우저가 실제로 더블탭을 수행하고 있는지 확인하기 위해 대기하고 있기 때문


##### 기타
- jquery.eraser.js : 스크래치확인



---

### Call clickstream 

#### 1.  ClickStream.js를 불러온다.

#### 참고할 CLM
- Adcetris04
- Ebixa02

#### 2. Account Id를 가져오기
- 1) veeva 환경인 경우
	- 1-1) account id 설정 전
		- "none" 
	- 1-2) account id 설정 후
		- "accountID" 
- 2) veeva 환경이 아닌 경우
	- dummyID 	


### 3. User Data 를 가져오기
- Answer
	- ex)  `{"c01":true,"c02":null}	` 
- Track_Element_Id
	- ex)  `Prograf_array`
- Usage_Start_Time
	- ex) `2020. 8. 10 AM 11:17`
- 1) Veeva환경인 경우
  - 1-1) 카운트 = 0 일때
    - 초기 데이터 저장
  - 1-2) 기록이 있을 때
    - answer 가져옴
- 2) Veeva 환경이 아닌 경우

### 4.  가져온 데이터 화면에 뿌리기

### 5. SurveyClickStream으로  clickstream 보내기

- ClickStream.js
  - 아래 설명을 보고 적절한 parameter 넣기

```js
class SurveyClickStream {
  /**
   * @param {String} qusetionTitle clicksteam에 들어갈 question
   * @param {String} description clicksteam에 들어갈 description
   * @param {String} answer answer
   * @param {String} id 고유값, update하기 위해 사용
   * @param {String} type 문제의 유형 text, picklist...
   * @param {String} action create or update
   */
 		...
 }
```

- 
- 


## 6. 이미지 압축

https://tinypng. com/



## 7. 산출물 패키징

### 1)  스크린샷 찍기
- 파일 첨부
  - Capture full size screenshots
  - 파일명
    - ex) Prograf_sc03-2020_000.png	


### 2) sh 파일 실행

```bash
  bash gen-thumb.sh

bash gen-zip.sh
```





## 8. csv 파일 수정

- refs파일 안쓰면 지우기
- Numbers 앱에서 행 삭제
- 저장할때  .csv로 저장 (다음으로 내보내기-> .csv)



## 9. github저장소에 업로드하기

https://github.com/INNOBOOST




## 10. 구글 드라이브에 디자인 파일 업로드
- 01 제약회사 관련 업무
	- 기획, 디자인 파일 업로드하기
	- 코딩 완료된 날짜

---

## 처음 생성할때 페이지 더 만들어서 슬라이드 삭제해야하는 경우
- 폴더 삭제
- shared - js - config.js 페이지 삭제
- csv 삭제



## CLM 에러시 해결방법

```js
// console에 다음 두 가지 입력하고 실행

com.vclm.mt

com.vclm.mtconfig

```



---

## CLM내부에 pdf 파일을 연결하기

- 1. pdf를 넣을 바인더를 만들기
  2. pdf 는 슬라이드처럼 그 안에 넣고 설정값은 HTML대신 pdf로 설정
  3. clm과 동일한 PRODUCT안에 넣기
  4. 생성된 번호, ID를 CLM내부 코드에 적음 (테스트계정, 제약사 계정 따로)
     - `data-slide` :  Global ID (만약 안보인다면 rendition에서 다운 받아서 번호 볼 수 있음) 
     - `data-presentation`  : Presentation Id


#### PDF파일 첨부


```html
<div class="ref_txt">
    <img class="ref1 gotoSlide" data-slide="4550_186749" data-presentation="Alunbrig-sc01-2020-					pdf" src="images/ref1.svg" alt="">
    <img class="ref2 gotoSlide" data-slide="4550_186757" data-presentation="Alunbrig-sc01-2020-					pdf" src="images/ref2.svg" alt="">
</div>
```



---

## Clickstream

### Veeva App 에서 account 설정하기
- select account 에서 설정하고 새로고침?
- account를 통해 들어감

### Clickstream report 확인하기
- test.Salesforce
- Report ->  Clickstream with CLM Example Report
- 날짜 오늘로 변경
- Run Report버튼 클릭
 - Auxillary Id = > Account ID

interact123@




## Simulator 에 veeva app 이 install 되지 않음
- ios 14에서  veeva app 설치가 되지 않는 오류가 있음
1. Xcode> 기본 설정. 
2. "구성 요소"탭을 선택합니다. 
3. 원하는 시뮬레이터를 선택하십시오.  ( ios 13.5 simulator 설치 )
4. "지금 확인 및 설치"를 누릅니다.


​     

---

### Survey 제작

- dummyObject는 가짜 object임