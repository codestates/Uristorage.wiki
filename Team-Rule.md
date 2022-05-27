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
5) 더 많은 정보는 https://standardjs.com/rules.html 를 참고하세요.
(위 링크의 룰에서 오직 한 가지만 예외입니다. 세미 콜론 사용을 허용합니다)

## 3. 브랜치 이름 형식
|종류|사용패턴|특징|
|---|---|---|
|main|main|프로덕션 스냅샷, 가장 최신의 배포된 버전|
|dev|dev|릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정|
|feature|feature/이슈번호-이름 (feature/1-branch-name) |dev에 병합|
|hotfix|hotfix/이슈번호 (hotfix/#911) |메인에 병합|

## 4. PR 형식
1) 코드 컨벤션을 잘 지켜주세요. 컨벤션 오류로 인한 불필요한 코멘트는 시간 낭비이기 때문에 지양하는 것이 좋습니다.

2) 리뷰 가이드라인을 잘 작성해 주세요. 모든 코드 변경사항에는 의도가 필요합니다. 의도치 않게 변경된 부분이 있다면 되돌려 놓아야 하고, 줄바꿈과 같이 아주 단순한 변경사항이라도 그 부분을 리뷰어가 볼 필요가 없다면 “Just line change” 와 같은 코멘트를 달아 명시하여 리뷰 시간을 줄여줄 수 있을 것입니다. 또는 사용된 라이브러리 업데이트가 포함되었다면 해당 라이브러리의 릴리즈 노트 링크나 스크린샷을 첨부하는 것도 좋은 방법입니다.

3) 작업중, 리뷰 가능 여부를 잘 명시해 주세요. 아직 코드를 작성 중일 때에는 [WiP] (Work in Progress) 를 타이틀 앞에 추가하고, 만약 작업이 끝났으면 이를 제거하고 review-needed 태그를 설정할 수 있습니다. 한 번 작업을 마쳤다고 끝난 것이 아니기 때문에 리뷰를 반영하는 중에도 이 과정을 반복하여 명시해 주세요.

4) PR 제목
`[Client] / #88 / edit: readme`

5) 아래 형식을 복사해 Github Pull Request 의 템플릿으로 지정 후 해당 본문은 삭제하시면 됩니다.
### PR 타입(하나 이상의 PR 타입을 선택해주세요)
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
ex) feat/login -> dev

### 변경 사항
ex) 로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과
ex) 베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.`

## 5. Issue 형식
1) Issue 제목
`[title] / body`

2) 아래 형식을 복사해 Github Issue 의 템플릿으로 지정 후 해당 본문은 삭제하시면 됩니다.
`### Issue 타입(하나 이상의 Issue 타입을 선택해주세요)
- [ ] 기능 추가
- [ ] 기능 삭제
- [ ] 버그 수정
- [ ] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 상세 내용
ex) Github 소셜 로그인 기능이 필요합니다.

### 예상 소요 시간
- [ ] `0.5h`
- [ ] `1h`
- [ ] `1.5h`
- [ ] `2h`
- [ ] `2.5h`
- [ ] `3h`

### 라벨
- 예상 소요 시간: `E: 1h`
- 그룹: `client`, `server`
- 긴급도: `High`, `Middle`, `Low`

## 6. 변수이름 - Camel-case
ex) clientLogin

## 7. 파일 & 생성자 이름 - Pascal-case
ex) ClientSide

## 8. 버전 통일

# 팀원들 간 협의를 통해 추가할 사항
##  1. 의사소통 규칙
1) 기본 회의는 Google Meet를 통해서 이루어집니다.
2) 각자 코딩 중 궁금한 점이 생기면 자유롭게 디스코드 방에 문의합니다.

##  2. 휴식 규칙
1) 1시간 회의 후 10분 휴식을 기본으로 하되 상황에 따라 유동적으로 일합니다.
2) 휴식이 끝나고 늦게 돌아오는 것을 지양합니다.