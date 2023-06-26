# Conventions
## Issue Convention
대괄호[] 안에 FE, BE, COMMON 중 해당하는 키워드 선택

***Example***

- [FE] 메인 페이지 관련 로직 수정
- [COMMON] 토큰 관련 로직 수정

## Commit Convention (wip)
<p>앞에 대괄호 안에 [FE, BE, COMMON] 작성후 keyword 작성
해당 커밋과 관련된 이슈가 있는 경우 뒤에 <strong>#이슈번호</strong>  작성하도록합니다</p>
<p><em><strong>Example</strong></em></p>
<ul>
<li>[COMMON] BUG: 로그인 시 쿠키 누락 버그 수정 #138</li>
<li>[FE] FEAT: 회원가입 폼 추가 #42</li>
<li>[COMMON] DOCS: readme에 AWS 관련 내용 추가 #4242</li>
</ul>


format | 설명 | emoji code
-- | -- | --
📦 ADD: MSG | Create a capability e.g. feature, test, dependency. | :package:
🐛 FIX: MSG | 버그 고침 | :bug:
✨ FEAT: MSG | 새 버전의 추가 기능 소개 | :sparkles:
⚡️ IMPROVE: MSG | 성능 개성 - 기존 기능 수정 (주로 안 좋았던 것에서 좋은 것으로) | :zap:
♻️REFACTOR: MSG | 리팩토링(문법 수정, 가독성 개선) | :recycle:
📝 DOC: MSG | 문서 추가/수정 | :memo:
🚀 RELEASE: Version 0.0.0 | 새 버전 릴리즈, 배포 | :rocket:
✅ TEST: MSG | 테스트 | :white_check_mark:
🚚 RENAME: MSG | 파일 또는 폴더명을 수정하거나 위치(경로)를 변경 | :truck:
🗑 REMOVE: MSG | 파일을 삭제하는 작업만 수행 | :wastebasket:
💚 CHORE: MSG | 그 외 기타 수정 |  
(Continuous Integration) | :green_heart: |  
🎉 | Initial commit | :tada:


<ul>
<li>
<p>참고</p>
<p>이모지</p>
<p><a href="https://gist.github.com/parmentf/035de27d6ed1dce0b36a">https://gist.github.com/parmentf/035de27d6ed1dce0b36a</a></p>
<p>hejang 님 기본 컨벤션</p>
<ul>
<li><code>FEAT</code>: 새로운 기능 추가 및 개선</li>
<li><code>FIX</code>: 기존 기능 수정 (주로 안 좋았던 것에서 좋은 것으로)</li>
<li><code>BUG</code>: 버그 수정</li>
<li><code>REFACTOR</code>: 결과의 변경 없이 코드의 구조를 재조정한 경우</li>
<li><code>TEST</code>: 테스트 코드 추가</li>
<li><code>DOCS</code>: 코드가 아닌 문서를 수정한 경우</li>
<li><code>REMOVE</code>: 파일을 삭제하는 작업만 수행</li>
<li><code>RENAME</code>: 파일 또는 폴더명을 수정하거나 위치(경로)를 변경</li>
<li><code>ETC</code>: 그 외 기타 수정</li>
</ul>
</li>
</ul>

## Branch Convention
***Example***

- `fe/dev/feat_api/#138`

브랜치 명 작성 기준

`**구분/작업_키워드/#이슈번호**`

- 구분
    - fe: 프론트 관련
    - be: 백엔드 관련
- 작업 키워드
    - 작업 관련 간단한 키워드
- 이슈번호
    - 해당 작업과 관련된 이슈 번호를 #뒤에 작성

### Branch protection rule
- main 브랜치 push 제한
  - Require a pull request before merging, Require approvals

### [미확정] Branch merge convention
- main 브랜치에 반영시 (develop 혹은 hotfix 브랜치 → main 브랜치로 반영시)
    - ****Create a merge commit****
- develop 브랜치에 반영시 (feat 혹은 fix 브랜치 → develop)
    - **Squash and merge**
- feat fix 등 **개인 브랜치로 반영시 (**develop → feat 혹은 fix 브랜치)
    - ****Rebase and merge****

## Code Convention
Google TypeScript Style Guide

https://google.github.io/styleguide/tsguide.html

- 방법
    - VSCode 익스텐션 사용
    - fomat 파일 사용