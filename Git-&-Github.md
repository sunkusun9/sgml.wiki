git은 소스 코드 중심의 협업 개발 도구.

기존에서 대부분 혼자일하여 

main 브랜치에 바로 업데이트를 하는 형식으로 git을 이용했습니다.

이러한, 혼자 일하는 행태에서 벗어나기 위해 우선적으로 필요한 게

바로, 개발자 / 분석가들의 협업에 중심에 있는 git의 기능을

협업적 측면에서 접근이 필요했습니다.

sgml에서 파악한 협업을 git의 개념과 기능들을 정리해봅니다. 

# git

## Local vs. Remote

Local은 말 그대로 작업자의 환경을 말하는 것이고, 

Remote는 원격 저장 공간을 말하는 것으로 보이는데, 

Origin이라는 것도 있어, 동일한 주체를 여러 단어로 말하는 것인지 혼란스러운 점이 있습니다. 

사용하면서 이 둘의 관계가 어떤 식으로 구성되고 관리가 되는지를 파악


## clone

git에 있는 활성 브랜치를 모두 local 영역으로 가져옵니다.

## Operation

### fetch

branch의 변경 사항을 가져옵니다. 

변경된 내용를 가져올 뿐 내가 작업하는 내용에는 반영하지 않습니다. 

**-p, --prune**  옵션: 원격브랜치에서 삭제된 브랜치르 로컬에서도 삭제합니다.

```
git fetch -p
```

### merge

fetch를 통해 내려 받은 변경 사항을 반영할 때, 충돌이 있을 경우 merge 과정이 필요합니다. 

command line에서 작업에 확인 했을 때는, merge의 내용을 남기게 하기 위한 에디터 화면이 나왔음, 선반영된 내용이 소스 코드를 단순 삭제한 것이여서 충돌 사항이 간단하여 자동으로 해결된 듯 보입니다. 코드 간의 조정이 필요할 경우에는 어떻게 충돌 내용을 조정할 지 확인이 필요합니다.

### pull

fetch + merge

Remote에 branch의 commit을 Local에 적용합니다. 

### diff

현재 branch의 변경 사항을 나열합니다.

--name-only: 이름만 출력합니다.

### add

stage에 변경된 파일을 추가

```
git add {파일명}
```

모든 변경 사항 stage에 추가

```
git add -A 
```

### commit 

stage의 내용을 branch에 반영

```
git commit -m "코밋메세지"
```

stage의 내용 초기화 

```
git reset
```
stage의 내용 조회

```
git status
```

### push

branch의 변경 사항을 remote 서버에 전달. 

```
git push
```


매번 인증 정보를 입력하지 않도록 하기 위해, GNOME keyring을 통해 인증 정보를 기억하도록 할 수 있습니다.
```
git config --global credential.helper manager
```

## Branch

독립적인 작업 공간이 쏙 들어오는 정의로 파악됩니다. 

- 대상 작업 공간의 생성 시점의 내용을 기준으로 별도의 작업 공간이 만들어 집니다.

### 관련 명령

- 현재 branch를 보여 줍니다.

```
git branch
```

**-a, --all**: 리모트를 포함한 모든 브랜치를 보여 줍니다.

```
git branch -a
```

- branch를 생성합니다.

```
git branch [branch name]
```

- 현재 작업 브랜치를 변경합니다.

```
git checkout [branch name] 
```

- Local branch에서 main branch 에 새로 추가된 내용을 반영

```
git checkout [branch name]

git pull origin main

git merge main 
```

- 스테이징 되지 않은 변경 사항을 마지막 상태로 되돌립니다.

```
git checkout -- .
```

- local branch 삭제

```
git branch -d [branch name]
```


생각 branch를 관리하는 방안을 연구할 필요가 있어 조사해봅니다.

- ChatGPT를 통해 파악한 결과, Branch를 관리하는 방안을 Flow라는 표현을 써서 나타내고 있고, 두 가지 예시를 얻었습니다.

1. Git Flow

- Master 브랜치: 제품의 현재 상태를 반영하는 메인 브랜치입니다. 항상 배포 가능한 상태를 유지해야 합니다.

- Develop 브랜치: 개발이 진행되는 주 브랜치입니다. 개발 팀의 모든 변경 사항이 여기에서 이뤄집니다.

- Feature 브랜치: 새로운 기능을 개발하는 데 사용되는 브랜치입니다. 각 기능이 개발되는 동안 이 브랜치를 사용합니다.

- Release 브랜치: 새로운 릴리즈를 준비하는 데 사용되는 브랜치입니다. QA와 테스트를 거친 후 Master 브랜치에 병합됩니다.

- Hotfix 브랜치: 배포된 제품에서 발생한 긴급한 버그 수정을 위한 브랜치입니다. Master 브랜치에서 분기되어 수정이 완료되면 Master와 Develop 브랜치로 병합됩니다.


2. GitHub Flow:

- Main 브랜치: Git Flow의 Master 브랜치와 유사하게, 제품의 현재 상태를 반영합니다. 새로운 코드는 항상 이 브랜치로 통합됩니다.

- Feature 브랜치: 개발할 새로운 기능을 개별적으로 개발하기 위한 브랜치입니다. 기능이 완료되면 Main 브랜치로 병합됩니다.

- Pull Request: 기능이나 수정 사항을 Main 브랜치에 병합하기 전에 다른 개발자들에게 리뷰를 요청하는 메커니즘입니다. 코드 리뷰, 테스트 등의 과정을 거쳐야 합니다.


활성 브랜치: <to do>


# Issue

파악한 Issue의 기능은 제목과 내용을 작성할 수 있습니다.

- 내용에는 첨부파일과 이미지를 넣을 수 있도록 되어 있습니다.

- Assignee라는 기능이 있어 이슈에 대한 담당자를 지정할 수 있게 되어 있습니다.

- 또한 branch와 연결하는 기능이 있는데, issue와 개발의 내용들을 연결할 수 있는 기능을 제공하고 있습니다.

branch에 대한 개념을 파악하여 정리할 필요가 있는데,

일단 임의로 branch를 만들어 Issue에 assignee가 되어 Issue를 처리해봅니다.


- branch에서 개발을 완료하면 pull request를 통해 main branch에 반영할 수 있도록 git 관리자에게 요청을 남길 수 있습니다.

- git 관리자는 pull request를 받으면 승인을 여부를 정할 수 있고, 승인하게 되면 main 브랜치에 반영됩니다. 

- 반영 후에는 git branch를 삭제할 수 있도록 버튼이 생깁니다. 작업 사항이 제대로 반영이 되었다면 삭제하면 됩니다. 


이 과정에서 소스 코드 리뷰 과정을 포함할 수 있고 담당자를 정할 수가 있습니다. 이 기능을 살펴볼 필요가 있겠어요.

# Personal access tokens

git에서 권한이 필요한 작업을 할 때의 인증 토큰입니다.. 

Setting > Developer Settings에서 설정할 수 있습니다.

토큰으로 할 수 있는 작업 또한 지정할 수 있습니다. 

> Private Repository에서 clone이 되지 않았을 때 repo 권한을 부여 해주면 해결할 수 있었습니다.

# Rule

git의 branch 에 rule을 두어 변경의 제약을 두어 branch를 보호할 수 있는 방법입니다. 

연구가 필요해보임

# Wiki

Wiki를 통해 파악한 지식을 남기려고 합니다.

**Page**

하나의 대주제로 생각할 수 단위로 내용을 구성하면 될 듯합니다. 

사이드바에서는 네비게이트를 할 수 있게 되어있는데 이는 Page 안에 있는 Header의 내용을 보여주고 있습니다.

이런 점에서 Page를 구성하는 Header를 사용하여 계측 구조로 Page의 내용을 구성할 수 있는 걸로 파악됩니다. 



일단 프로젝트의 요건들을 Issue로 어느 정도까지 관리할 수 있는지를 검토해보고자 합니다.

Issue에서는 당장에 생각나는 요건을 정의해보기로 합니다.

Issue에서 SGML의 demo 프로젝트를 만들자 라는 내용을 작성합니다.

이와 동시에 SGML에 관련 작은 수정 사항을 만들어 여러 개의 이슈를 만들어 봅니다.
