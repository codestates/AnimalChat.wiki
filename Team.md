# Worklog

<details>
<summary>박경훈</summary>
<div markdown="1">       

* position: Front-End
* github ID: kingshuny 
* stack: React
* Contributions

</div>
</details>


<details>
<summary>이상아</summary>
<div markdown="1">       

* position: Front-End
* github ID: oldiepuppie
* stack: React
* Contributions


</div>
</details>


<details>
<summary>홍현정</summary>
<div markdown="1">       

* position: Front-End
* github ID: emily-hong
* stack: React
* Contributions

</div>
</details>


<details>
<summary>오선화</summary>
<div markdown="1">       

* position: Back-End
* github ID: xuanhee16
* stack: mysql
* Contributions

</div>
</details>




# Team Rule
## 커밋 메시지 규칙
커밋 메시지는 제목과 본문으로 나누어 집니다. 한 줄만 작성해도 설명이 충분하다면 제목만으로도 괜찮습니다. 하지만 어떤 변경 사항이 있는지 맥락과 설명이 필요하다면 본문을 작성할 수 있습니다. 다음은 제목과 본문을 작성하는 규칙입니다.

제목과 본문을 한 줄 띄워 분리해 주세요.
제목은 영문 기준 50자 이내로 적어주세요.
제목 첫글자를 대문자로 적어주세요.
제목 끝에 . 는 금지합니다.
제목은 명령어로 작성합니다.
본문은 50자마다 줄을 바꿔주세요.
본문은 어떻게 변경했는지 보다 무엇을 변경했는지, 왜 변경했는지 에 맞추어 작성하세요.

- Feat 새로운 기능을 추가할 경우
- Fix 버그를 고친 경우 
- Design CSS 등 사용자 UI 디자인 변경
- !BREAKING CHANGE 커다란 API 변경의 경우 
- !HOTFIX 급하게 치명적인 버그를 고쳐야하는 경우 
- Style 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 
- Refactor 프로덕션 코드 리팩토링 
- Comment 필요한 주석 추가 및 변경 
- Docs 문서를 수정한 경우 
- Test 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X) 
- Chore 빌드 태스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X) 
- Rename 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우 
- Remove 파일을 삭제하는 작업만 수행한 경우

예시 
```jsx 
Feat: Add get data api function
!BREAKING CHANGE: change API arguments
```

## Lint 규칙
semistandard 를 따릅니다.

주요 규칙
- space는 두 칸, 탭 사용 x
- 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할때만 사용하세요.
- var 는 사용하지 않습니다.
- 키워드 다음엔 스페이스 하나를 띄워주세요.
- 더 많은 정보는 https://standardjs.com/rules.html 를 참고하세요.
- 위 링크의 룰에서 오직 한 가지만 예외입니다. 세미 콜론 사용을 허용합니다.


## 브랜치 이름 형식
|종류|사용패턴|특징|
|:---:|:---:|:---:|
|master|master|가장 최신의 배포된 버전|
|Dev|Dev|릴리즈 계획에 따라 github에서 기본 브랜치로 지정|
|feature|feature/이슈번호-이름|Dev에 병합|



