# 

# **Commit Rule**

**Commit Type**

- build : 시스템 또는 외부 dependency 에 영향을 미치는 변경 사항이 있을 경우 사용합니다. (npm, yarn 레벨)
- chore : 기타 작업을 할 경우 사용합니다. ( 설정 변경 )
- docs : 문서 (주석) 관련 작업을 할 때 사용합니다. ( [README.md](http://readme.md/), .github, … )
- feat : 새로운 기능을 추가할 때 사용합니다.
- fix : 버그 수정 및 성능 개선 시 사용합니다.
- merge : master / develop branch에 merge 해야 할 경우에 사용합니다.
- refactor : 버그 수정 및 기능을 추가하지 않는 코드를 변경할 때 사용합니다.
- setup : 폴더나 전체적인 구조 설정을 할 경우 사용합니다.- setup : 폴더나 전체적인 구조 설정을 할 경우 사용합니다.
- style : 코드 의미에 영향을 주지 않는 변경 사항을 추가할 때 사용합니다. (eslint 포매팅 수정, white space, formatting, colons)
- wip(Work in process) : develop branch 가 자신보다 앞서 있을 경우, 현 작업 브랜치에 merge 할 때 사용합니다.

**How to Commit**

- '[#issue_number]{type}: {commit 내용}'의 형태로 라인을 작성합니다.
- commit 내용은 한글, 영어의 제한 없이 자유롭게 작성할 수 있습니다.

# **Naming Convention**

> 아래의 규칙을 준수합니다.
> 

**변수, 함수 : camelCase**

**컴포넌트 : PascalCase**

**상수 : UPPERCASE_SNAKE_CASE**

**폴더 : kebab-case**