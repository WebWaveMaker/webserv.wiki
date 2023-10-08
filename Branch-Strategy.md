<details>  
<summary>Reference</summary>  
<a href="https://techblog.woowahan.com/2553/" target="_blank">우린 Git-flow를 사용하고 있어요</a>
<br/>
<a href="https://til.younho9.dev/log/2021/2021/07/06/hello-git-flow/" target="_blank">hello-git-flow</a>
<br/>
<a href="https://github.com/petervanderdoes/gitflow-avh" target="_blank">gitflow-avh</a>
<br/>
<a href="https://m.blog.naver.com/adamdoha/222712473510" target="_blank">[Gitflow] 깃플로우 브랜치 전략</a>
<br/>
<a href="https://techblog.woowahan.com/2614/" target="_blank">코드리뷰 적응기(feat. 파일럿 프로젝트)</a>
</details>

# 작업을 할 때 지켜야할 서로 간의 약속
> 작업을 할 때 지켜야 할 몇 가지 약속이 있습니다.

1. 작업을 시작하기 전에 JIRA 티켓을 생성합니다.
2. 하나의 티켓은 되도록 하나의 커밋으로 합니다.
3. 커밋 그래프는 최대한 단순하게 가져갑니다.
4. 서로 공유하는 브랜치의 커밋 그래프는 함부로 변경하지 않습니다.
5. 리뷰어에게 꼭 리뷰를 받습니다.
6. 자신의 Pull Request는 스스로 merge 합니다.

## Git-flow 전략 간단하게 살펴보기

Git-flow를 사용했을 때 작업을 어떻게 하는지 살펴보기 전에 먼저 Git-flow에 대해서 간단히 살펴보겠습니다.  
Git-flow에는 5가지 종류의 브랜치가 존재합니다. 
항상 유지되는 메인 브랜치들(main, develop)과 일정 기간 동안만 유지되는 보조 브랜치들(feature, release, hotfix)이 있습니다.

- main : 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
- feature : 기능을 개발하는 브랜치
- release : 이번 출시 버전을 준비하는 브랜치
- hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치

![image](https://github.com/WebWaveMaker/webserv/assets/89189246/899d62d2-a8d8-4bce-b7e5-a5ab0a2587c8)

# Git-flow + jira branch name rule
```
jira ticket WWM-42의 feature branch를 생성할 때

![image](https://github.com/WebWaveMaker/webserv/assets/89189246/7f58f2ab-270f-4cb4-82a3-66cbd9d29a86)

feature/WWM-42
```

# Git-flow 기반 브랜치 전략

## 개요

우리 팀은 Git-flow 브랜치 전략을 사용하여 소프트웨어 개발을 진행하고 있습니다. 이 문서에서는 Git-flow 브랜치 전략에 대한 개요와 주요 개념을 설명합니다.

## Git-flow의 구성 요소

Git-flow 전략은 다음과 같은 주요 구성 요소로 구성됩니다.

### 1. main 브랜치

- main 브랜치는 제품으로 출시될 수 있는 안정적인 상태의 코드를 관리합니다.

### 2. develop 브랜치

- develop 브랜치는 다음 출시 버전을 개발하는 데 사용됩니다.
- 모든 기능 브랜치가 여기에서 분기됩니다.

### 3. feature 브랜치

- feature 브랜치는 새로운 기능을 개발하는 데 사용됩니다.
- 각 기능은 별도의 feature 브랜치로 시작하고, 완료 시 develop 브랜치로 병합됩니다.

### 4. release 브랜치

- release 브랜치는 출시를 준비하는 데 사용됩니다.
- QA 과정에서 발견된 버그 수정은 release 브랜치에 반영됩니다.

### 5. hotfix 브랜치 (선택 사항)

- hotfix 브랜치는 출시 버전에서 발생한 긴급한 버그 수정을 위한 브랜치입니다.
- main 브랜치와 develop 브랜치에 병합됩니다.

## 작업 프로세스

우리 팀의 작업 프로세스는 다음과 같습니다.

### 1. 티켓 처리하기

- 작업을 시작하기 전에 JIRA 티켓을 생성합니다.
- 각 티켓은 되도록 하나의 커밋으로 완료됩니다.
- 커밋 그래프를 최대한 단순하게 유지합니다.

### 2. develop 변경사항을 feature로 가져오기 (선택 사항)

- feature 브랜치에서 작업하다가 develop의 변경 사항이 필요한 경우, develop 브랜치를 feature 브랜치로 가져옵니다.

### 3. 완료된 기능을 이번 출시 버전에 포함시키기

- feature 브랜치에서 개발이 완료되면 해당 기능을 develop 브랜치로 병합합니다.

### 4. QA(Quality Assurance) 시작하기

- 개발된 기능이 모두 완료되면 QA를 시작하기 위해 release 브랜치를 생성합니다.

### 5. QA 중 버그 수정하기

- QA 중 발견된 버그는 버그 티켓으로 처리하고 해당 브랜치에서 수정합니다.
- 버그 수정은 동료 리뷰를 거친 후 merge됩니다.

### 6. 앱 출시

- 모든 QA 및 버그 수정이 완료되면 release 브랜치를 master와 develop에 merge하고 출시 태그를 추가합니다.

