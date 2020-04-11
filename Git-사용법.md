# Git Manual Site
https://git-scm.com/book/en/v2 \
https://backlog.com/git-tutorial/kr/

## Git 명령어들
### `git init`
로컬 저장소를 만든다. 로컬저장소는  `.git` 파일이다.
### `git status`
`.git` 이 생성되어있는 디렉토리에서 현재 깃의 상태를 보여준다.
### `git add`
commit을 하기 전 해야하는 단계로 `git add *` 로 모든 파일을 추가할수있다.
### `git commit`
보통 commit 메세지를 꼭 남겨야하므로 `git commit -m '메세지'`의 형식으로 사용한다.
### `git push`
이 명령어는 commit 한 파일들을 원격 git에 업로드 동기화 하는 역할을 한다.
### `git branch`
#### git branch 브랜치의 생성
신규 브랜치를 생성할 경우 -b 플래그를 사용하여 브랜치 생성이 가능합니다.\
`git checkout -b branchName`   //   브랜치를 생성하고 동시에 이동함\
`git branch`   //   로컬에 존재하는 로컬 브랜치 조회\
`git branch -r`   //   로컬에 저장된 리모트 브랜치 조회\
`git branch -a`   //   모든 브랜치 정보 조회\

#### 리모트 브랜치 정보를 업데이트
아래 방법으로 현재 로컬이 바라보고 있는 원격 저장소, 리모트 정보가 업데이트 되었을 경우 확인할 수 있습니다.\
`git remote update`
`git fetch --prune`

#### git 리모트에 위치한 브랜치(remote branch)를  삭제 방법
 만약 브랜치명이 remote_branch라면 아래처럼 커맨드를 입력합니다.
`git push origin --delete remote_branch`  //  저장된 리모트 브랜치 정보를 삭제함

정상적으로 삭제되는 경우 아래처럼 나타납니다.
- [deleted]       remote_branch

#### git 로컬 브랜치의 삭제방법
로컬에 위치한 브랜치를 삭제하는 경우 명령어입니다.\
`git branch -D branchName`\
-d 로 하면 삭제 -D 로 하면 강제삭제이다. commit 한 이력이 있을 경우 그냥 삭제가 안된다. \
`git push origin :branchName` \
위의 경우, local의 branch는 삭제 되었으나, remote branch는 삭제가 아직 되지 않았습니다. remote branch를 삭제하기 위해서는, 위의 command를 수행합니다.\
`git branch -v` 명령을 실행하면 브랜치마다 마지막 커밋 메시지도 함께 보여준다.\
원격 저장소의 branch 리스트를 확인하는 방법이 있다. `$ git branch -r` 옵션을 주면 원격 저장소의 branch 리스트를 볼 수 있고, `$ git branch -a` -a 옵션을 주면 로컬, 원격 모든 저장소의 branch 리스트를 볼 수 있다.

### `git checkout`
브랜치를 전환할 때 쓰는 명령어.\
만약 원격 저장소의 `feature/create-meeting branch`를 가져오고 싶다면, `$ git checkout -t origin/feature/create-meeting` 처럼 하면 된다.\

`origin` 의 의미 \
브랜치 이름으로 많이 사용하는 “master” 라는 이름이 괜히 특별한 의미를 가지는 게 아닌 것처럼 “origin” 도 특별한 의미가 있는 것은 아니다. git init 명령이 자동으로 만들기 때문에 사용하는 이름인 “master” 와 마찬가지로 “origin” 도 git clone 명령이 자동으로 만들어주는 리모트 이름이다. git clone -o booyah 라고 옵션을 주고 명령을 실행하면 booyah/master 라고 사용자가 정한 대로 리모트 이름을 생성해준다.
### `git remote update`
먼저 원격의 브랜치에 접근하기 위해 해주는 명령어.


