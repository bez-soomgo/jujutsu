# Jujutsu 학습 플랜

이 문서는 ACM의 글 ["10 Things Software Developers Should Learn About Learning"](https://cacm.acm.org/research/10-things-software-developers-should-learn-about-learning/)의 학습 원칙을 바탕으로, `jujutsu` 공식 문서를 읽고 실습하는 방식으로 학습하기 위한 계획이다.

이 버전의 플랜은 2026-04-15 기준으로 공식 문서를 다시 검토해 보강했다. 기준 자료는 아래 두 축이다.

- ACM 학습 원칙 글
- `jujutsu` 공식 문서

## 참고 문서

- ACM 학습 원칙: <https://cacm.acm.org/research/10-things-software-developers-should-learn-about-learning/>
- Jujutsu 설치/초기 설정: <https://jj-vcs.github.io/jj/latest/install-and-setup/>
- Jujutsu 튜토리얼: <https://jj-vcs.github.io/jj/latest/tutorial/>
- Working copy 개념: <https://jj-vcs.github.io/jj/latest/working-copy/>
- Git와의 개념 차이: <https://jj-vcs.github.io/jj/v0.13.0/git-comparison/>
- GitHub 워크플로우: <https://jj-vcs.github.io/jj/latest/github/>
- Jujutsu 설정: <https://docs.jj-vcs.dev/latest/config/>
- Filesets: <https://docs.jj-vcs.dev/latest/filesets/>
- CLI revision 선택 가이드: <https://docs.jj-vcs.dev/latest/guides/cli-revision-options/>
- Multiple remotes 가이드: <https://docs.jj-vcs.dev/latest/guides/multiple-remotes/>

## 이 플랜의 학습 원칙

ACM 글의 핵심을 `jujutsu` 학습에 맞게 옮기면 다음과 같다.

### 1. Git 명령어 치환표로 외우지 않는다

`jj`는 Git의 별칭 모음이 아니라 작업 모델이 다른 버전 관리 도구다. 따라서 `git add -p`의 대응 명령, `git stash`의 대응 명령 같은 식으로만 접근하면 장기 기억에 구조가 쌓이지 않는다.

먼저 이해해야 할 개념은 아래와 같다.

- working copy도 commit으로 다뤄진다
- staging area가 없다
- current branch 개념이 없다
- conflict를 commit 상태로 보존할 수 있다
- operation log로 작업 이력을 복구할 수 있다
- revision 선택을 `revset`과 revision 옵션으로 표현한다

### 2. 추상 개념과 구체 예시를 왕복한다

ACM 글은 개념을 배울 때 추상 설명과 다양한 구체 예시를 오가는 것이 중요하다고 말한다. `jj` 학습도 동일하다.

예를 들면 다음 순서가 좋다.

1. "`jj`에서는 working copy도 commit이다"라는 설명을 읽는다.
2. `jj st`, `jj log`, `jj new`, `jj commit`을 직접 실행해 본다.
3. "왜 staging area 없이도 되지?"를 스스로 설명해 본다.
4. Git과 비교하면서 다시 개념을 정리한다.

### 3. 검색 전에 먼저 회상한다

ACM 글은 인터넷과 AI가 있어도 학습이 대체되지는 않는다고 설명한다. 문서를 보기 전에 먼저 지금 기억나는 명령과 개념을 써 보는 회상 연습이 필요하다.

예시:

- 오늘 사용할 명령 5개를 먼저 적는다
- 각 명령이 언제 필요한지 먼저 말로 설명한다
- 그다음 공식 문서를 보며 수정한다

### 4. 짧고 간격 있는 반복을 한다

몰아서 오래 하는 것보다, 짧게 여러 번 나누는 편이 낫다. 한 번에 60~90분 정도로 제한하고, 같은 개념을 날짜를 두고 다시 불러오는 방식이 좋다.

권장 복습 간격:

- 당일 저녁 5분
- 다음날 10분
- 3일 뒤 10분
- 1주 뒤 15분

### 5. 코드를 많이 읽듯, commit graph를 많이 읽는다

ACM 글은 코드 읽기가 전문가의 패턴 인식을 만든다고 말한다. `jj`에서는 commit graph를 읽는 연습이 그 역할을 한다. `jj log` 출력과 `revset` 결과를 자주 읽어야 한다.

## 추천 학습 방식

한 세션은 아래 템플릿으로 진행한다.

1. 회상 10분
2. 공식 문서 읽기 20분
3. 실습 25분
4. 정리 10분

회상 단계에서는 검색하지 않고 아래를 먼저 적는다.

- 오늘 배울 개념 1~2개
- 기억나는 명령 5개
- 각 명령의 목적

정리 단계에서는 아래 두 질문에 답한다.

- 오늘 배운 개념을 Git과 비교하면 무엇이 다른가?
- 오늘 실수했을 때 `jj`에서 복구하는 경로는 무엇인가?

추가로, 주 1회는 아래 형태의 "전이 연습"을 넣는 편이 좋다.

- 같은 상황을 Git과 `jj`로 각각 어떻게 처리할지 비교한다
- 공식 문서의 예시를 그대로 따라 한 뒤, 저장소 이름이나 대상 revision만 바꿔 다시 수행한다
- 검색 전에 `jj log -r`, `jj restore`, `jj squash`, `jj git push`의 인자를 먼저 입으로 설명한다

## 6주 학습 플랜

주 4회, 회당 60~90분 기준이다.

### 1주차: `jj`의 세계관 익히기

목표는 "`jj`는 Git을 더 예쁘게 감싼 CLI가 아니다"라는 점을 이해하는 것이다.

읽을 문서:

- `Installation and setup`
- `Tutorial and bird's eye view` 앞부분
- `Git comparison`
- `Working copy`
- `Config`의 기본 사용자 설정 부분

핵심 개념:

- working copy가 자동으로 commit처럼 관리된다
- index가 없다
- change ID를 중심으로 revision을 본다
- 설정은 user/repo/workspace 범위로 나뉠 수 있다

실습:

1. 연습용 저장소를 만든다
2. `jj git init` 또는 `jj git clone`을 실행한다
3. `jj st`, `jj log`, `jj new`, `jj commit -m`, `jj describe`를 반복한다
4. 새 파일 추가, 수정, 삭제가 어떻게 snapshot 되는지 관찰한다
5. `jj config edit --user` 또는 `jj config set`으로 사용자 정보만 먼저 설정한다

체크포인트:

- 왜 `jj`에는 staging area가 필요 없는지 설명할 수 있다
- `@`, `@-`, change ID, commit ID의 차이를 말할 수 있다
- 전역 설정과 저장소별 설정을 언제 나눠야 하는지 설명할 수 있다

### 2주차: 로그 읽기와 revset 감각 만들기

목표는 commit graph를 읽고 원하는 대상을 고르는 능력을 만드는 것이다.

읽을 문서:

- `Tutorial`의 `The log command and "revsets"`
- `Revset language`
- `CLI revision options` 가이드

핵심 개념:

- `jj log -r`로 범위를 선택한다
- `@`와 부모/조상/자손 관계를 그래프 기준으로 이해한다
- change ID는 rewrite 이후에도 유지되는 식별자다
- 명령마다 `-r`, `--from`, `--to`, `--into` 같은 revision 선택 옵션이 중요하다

실습:

1. `jj log`
2. `jj log -r @`
3. `jj log -r @-`
4. `jj log -r 'main::@'`
5. `jj diff --from @- --to @`
6. `jj restore --from @- --to @`
7. 다양한 revset과 revision 옵션 조합을 직접 예측하고 실행한다

권장 연습 방식:

- 실행 전에 결과를 종이에 먼저 그린다
- 실제 결과와 비교한다
- 왜 틀렸는지 설명한다

체크포인트:

- `revset`을 "필터 문법"이 아니라 "graph 질의 언어"로 이해한다
- change ID를 우선적으로 보는 이유를 설명할 수 있다
- `jj`에서 대상을 고르는 문제와 변경을 조작하는 문제를 구분할 수 있다

### 3주차: commit rewrite와 히스토리 정리

목표는 `jj`에서 히스토리를 사후 정리하는 흐름을 자연스럽게 익히는 것이다.

읽을 문서:

- `Tutorial`의 `Moving content changes between commits`
- `Git comparison`의 rewrite 관련 설명
- `CLI revision options`의 `squash`, `restore`, `diff` 예시

핵심 개념:

- `jj split`
- `jj squash -i`
- `jj diffedit`
- `jj rebase`
- `jj restore`

실습:

1. 의도적으로 잘못 나뉜 commit 3개를 만든다
2. `jj squash -i`로 일부 변경을 부모로 옮긴다
3. `jj split`으로 하나의 commit을 둘로 나눈다
4. `jj diffedit`으로 commit의 차이만 수정한다
5. `jj rebase` 후 descendant가 어떻게 따라 움직이는지 확인한다
6. `jj restore --from F --to T` 패턴으로 파일 상태를 선택적으로 되돌린다

체크포인트:

- Git에서 `add -p`로 하던 일을 `jj`에서는 어떤 조합으로 처리하는지 설명할 수 있다
- "작업 중간에 commit을 잘못 만들어도 나중에 구조를 다시 잡을 수 있다"는 감각이 생긴다
- `restore`가 "히스토리 삭제"가 아니라 "다른 revision의 내용을 가져오는 조작"이라는 점을 설명할 수 있다

### 4주차: conflict와 undo를 안전장치로 체득하기

목표는 `jj`를 안심하고 쓰게 만드는 핵심 기능을 이해하는 것이다.

읽을 문서:

- `Tutorial`의 `Conflicts`
- `Tutorial`의 `The operation log`
- `Working copy`의 conflict 설명
- `CLI revision options`의 `restore`/`revert` 예시

핵심 개념:

- conflict가 나도 작업이 중단되지 않는다
- conflict는 commit 상태로 기록될 수 있다
- operation log는 repo 조작 이력을 되돌리는 기반이다
- 잘못된 조작은 `undo`와 revision 선택 조합으로 복구하는 사고방식이 중요하다

실습:

1. 같은 줄을 서로 다르게 수정한 commit을 만든다
2. 충돌을 유도한다
3. `jj resolve` 또는 수동 편집으로 해결한다
4. `jj diff`로 결과를 확인한다
5. `jj squash`로 해결 내용을 적절한 commit에 반영한다
6. `jj op log`를 확인한다
7. 직전 조작을 되돌리는 연습을 한다

체크포인트:

- 왜 `jj`는 conflict를 commit에 담아둘 수 있는지 설명할 수 있다
- operation log가 reflog보다 어떤 점에서 강력한지 설명할 수 있다
- "파일을 되돌리는 일"과 "조작 자체를 되돌리는 일"의 차이를 설명할 수 있다

### 5주차: 원격 저장소와 실제 협업 흐름

목표는 개인 실험용 사용을 넘어, 실제 GitHub 협업 흐름에 `jj`를 적용하는 것이다.

읽을 문서:

- `Working with GitHub`
- `Git compatibility`
- `Bookmarks`
- `Multiple remotes`
- `Config`의 `git.fetch`, `git.push`, `revset-aliases` 예시

핵심 개념:

- bookmark는 named pointer다
- current branch 개념 없이도 push/pull이 가능하다
- stack을 먼저 만들고, 필요할 때 bookmark를 붙이는 흐름이 자연스럽다
- fork와 upstream을 분리한 multiple remotes 구성이 실전에서 자주 쓰인다
- 기본 fetch/push remote를 설정해 두면 반복 입력을 줄일 수 있다

실습:

1. `jj new main`으로 시작한다
2. 2~3개의 commit stack을 만든다
3. `jj bookmark create`로 이름을 붙인다
4. `jj bookmark track`으로 추적 대상을 연결한다
5. `jj git push --allow-new`를 사용한다
6. `jj git fetch` 후 원격 상태를 다시 해석한다
7. 저장소 설정에 `git.fetch`, `git.push`를 넣어 기본 동작을 고정한다
8. 다른 사람의 bookmark를 받아와 읽는다

체크포인트:

- 왜 `jj`에는 current branch 개념이 없는지 설명할 수 있다
- bookmark와 Git branch의 공통점/차이점을 말할 수 있다
- `origin`과 `upstream`을 분리했을 때 왜 `jj` 설정이 더 중요해지는지 설명할 수 있다

### 6주차: 설정, alias, fileset으로 실전 생산성 높이기

목표는 "`jj`를 아는 상태"에서 "`jj`를 매일 편하게 쓰는 상태"로 넘어가는 것이다.

읽을 문서:

- `Config`
- `Filesets`
- `revset-aliases` 예시
- `aliases` 예시

핵심 개념:

- 반복되는 revset은 alias로 추상화할 수 있다
- 반복되는 파일 경로 조건은 fileset alias로 정리할 수 있다
- 설정은 user/repo/workspace 범위에 맞게 분리해야 한다

실습:

1. 자주 보는 revset을 2개 alias로 만든다
2. 자주 쓰는 log 명령을 command alias로 만든다
3. lockfile 묶음 같은 fileset alias를 만든다
4. `jj log -r 'remote_bookmarks()..'` 같은 조회를 자신의 alias로 치환한다
5. 개인 저장소와 팀 저장소에서 어떤 설정을 나눌지 표로 정리한다

체크포인트:

- alias가 단순 단축키인지, 아니면 "내 작업 모델을 코드화한 것"인지 설명할 수 있다
- revset alias와 command alias의 역할 차이를 설명할 수 있다
- fileset이 필요한 이유를 경로 기반 반복 작업 관점에서 설명할 수 있다

## 공식 문서 기준 보강 포인트

이번 보강에서 공식 문서 기준으로 특히 중요하다고 판단한 추가 주제는 아래와 같다.

- `Config`: `jj`는 전역 설정뿐 아니라 저장소별, 작업공간별 설정을 나눠 두는 흐름이 실전에서 중요하다.
- `CLI revision options`: `jj`는 "무엇을 조작할지"를 revision 선택 옵션으로 정밀하게 지정하는 경우가 많다.
- `restore`: Git의 단순 checkout 감각으로 보면 헷갈리기 쉬우므로 별도 학습이 필요하다.
- `revset-aliases`와 `aliases`: 초급을 넘어서면 생산성 차이가 크게 난다.
- `filesets`: 경로 기반 반복 작업을 줄이는 데 유용하다.
- `multiple remotes`: 개인 fork와 upstream을 함께 쓰는 GitHub 협업에서는 사실상 필수에 가깝다.

## 매주 공통 복습 과제

각 주가 끝날 때 아래 과제를 수행한다.

1. 이번 주 핵심 개념 3개를 문장으로 요약한다
2. 핵심 명령 10개를 목적과 함께 적는다
3. 일부러 실수한 뒤 복구 절차를 실행한다
4. 같은 상황을 Git으로 하면 어떻게 했을지 비교한다

## 실전 전환 기준

아래 질문에 대부분 답할 수 있으면, 개인 프로젝트나 일부 브랜치 작업부터 `jj`를 실전에 투입해도 된다.

- working copy commit 모델을 설명할 수 있는가?
- `jj log -r`로 원하는 범위를 어느 정도 바로 찾을 수 있는가?
- `--from`, `--to`, `--into` 계열 revision 옵션을 읽고 해석할 수 있는가?
- 잘못 만든 commit을 `split`, `squash -i`, `diffedit`로 고칠 수 있는가?
- `restore`를 이용해 특정 revision의 내용을 원하는 대상으로 가져올 수 있는가?
- conflict가 나도 당황하지 않고 해결 흐름을 설명할 수 있는가?
- `jj op log` 기반으로 복구 가능성을 이해하고 있는가?
- bookmark를 이용한 push 흐름을 설명할 수 있는가?
- 자주 쓰는 revset이나 log 조회를 alias로 정리할 수 있는가?

## 피해야 할 학습 방식

- Git 대응 명령만 표로 외워서 시작하기
- 공식 문서를 읽지 않고 치트시트만 반복 보기
- 검색이나 AI 답변을 먼저 보고 손을 움직이기
- 연습 없이 개념만 읽고 넘어가기
- 하루에 너무 많은 명령을 한꺼번에 익히기

## 요약

`jujutsu` 학습의 핵심은 명령어 개수보다 작업 모델의 전환이다.  
즉, `working copy`, `change ID`, `revset`, `revision 선택 옵션`, `rewrite`, `restore`, `conflict`, `operation log`, `bookmark`, `config/alias`를 순서대로 체득해야 한다.  
이때 ACM 글의 권장처럼 짧은 세션, 간격 반복, 회상 연습, 다양한 예시, 꾸준한 그래프 읽기를 결합하면 가장 안정적으로 익힐 수 있다.
