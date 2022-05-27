# 공통 제공 사항
## 1. 커밋 메시지 규칙
<ul style="box-sizing: border-box; padding-left: 2em; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li style="box-sizing: border-box;">오전 Stand-Up 미팅에 작성한 Branch를 반드시 사용합니다.</li><li style="box-sizing: border-box; margin-top: 0.25em;">전면 수정, 버전 변경, 폴더 이동, 파일 이름 변경은 반드시 팀원과 협의합니다.</li><li style="box-sizing: border-box; margin-top: 0.25em;">Commit 메시지는 아래 규칙을 따르며, 별로의 내용은 점심 시간, 저녁 시간 이후 팀원과 공유합니다.</li></ul>

Type | Description | Alert
-- | -- | --
수정 | [Client/Server] 수정: 설명 | -----
추가 | [Client/Server] 추가: 설명 | -----
삭제 | [Client/Server] 삭제: 설명 | -----
단순화 | [Client/Server] 단순화: 설명 | -----
전면 수정 | [Client/Server] 전면 수정: 설명 | 반드시 팀원과 상의
버전 변경 | [Client/Server] 버전 변경: 설명 | 반드시 팀원과 상의
이동 | [Client/Server] 이동: 설명 | 반드시 팀원과 상의
이름 변경 | [Client/Server] 이름 변경: 설명 | 반드시 팀원과 상의

## 2. Lint 규칙
semistandard 를 따릅니다.

주요 규칙
1) space는 두 칸, 탭 사용 x
2) 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할때만 사용하세요.
3) var 는 사용하지 않습니다.
4) 키워드 다음엔 스페이스 하나를 띄워주세요.
5) 변수이름 - Camel-case
   ex) clientLogin
6) 파일 & 생성자 이름 - Pascal-case
   ex) ClientSide
7) 더 많은 정보는 https://standardjs.com/rules.html 를 참고하세요.
(위 링크의 룰에서 오직 한 가지만 예외입니다. 세미 콜론 사용을 허용합니다)

## 3. 브랜치 이름 형식
|종류|사용패턴|특징|
|---|---|---|
|main|main|프로덕션 스냅샷, 가장 최신의 배포된 버전|
|dev|dev|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정|
|feature|feature/이슈번호-이름 (feature/1-branch-name) |dev에 병합|
|hotfix|hotfix/이슈번호 (hotfix/#911) |메인에 병합|

## 4. PR 형식
- 불필요한 PR 금지합니다. 5시 회의 종료 시 PR 함께 진행

- 줄 바꿈과 같은 사소한 변경 사항도 반드시 리뷰를 체크하고, comment를 작성합니다.

- 작업 중, PR 필요한 경우 팀원에게 리뷰 요청을 부탁합니다.

- PR 작성 예시

`[Client] / dev / 수정: 55번 줄 부터 57번 줄`
`[Server] / dev / 수정: 로그인 함수 수정`

## 5. 버전 통일

## 6. 팀원들 간 협의를 통해 추가할 사항
### 의사소통 규칙
1) 기본 회의는 Google Meet를 통해서 이루어집니다.
2) 각자 코딩 중 궁금한 점이 생기면 자유롭게 디스코드 방에 문의합니다.
3) 의견이 다를 경우 다수결로 결정
4) 피드백 과정에서 이해가 안 된 부분 그냥 넘어가지 않기.
