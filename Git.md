# Git

### fast-forward merge vs 3-way merge에 대해 설명
fast-forward merge는 예를 들어서 같은 줄기에 master branch가 뒤에 있고 slave branch가 앞에 있다고 했을때<br>
master branch(*)에서 `git merge slave`를 하면 단순히 master branch의 상태가 slave branch 위치로 이동하는 것을 말합니다.<br>
3-way merge도 예를 들어서 commit0를 기준으로 slave1 branch와 slave2 branch가 각각 commit1, commit2를 해서 갈라졌다고 했을때<br>
slave1 branch에서 `git merge slave2`를 하면 두 commit을 포함하는 새로운 commit이 생기는데 이를 3-way merge라고 합니다.<br>

<br>

### Interactive rebase

<br>

### 개요
<img src="https://user-images.githubusercontent.com/51109517/120794087-b9423680-c572-11eb-9444-aa4f16a04cc5.png" width=700 height=400/>
<img src="https://user-images.githubusercontent.com/51109517/120793890-6ff1e700-c572-11eb-9a42-b9d840779d75.png" width=700 height=400/>

### Repository 생성하기
<img src="https://user-images.githubusercontent.com/51109517/120793032-57350180-c571-11eb-97ed-611afe1187f4.png" width=400 height=400/>
<br>

<img src="https://user-images.githubusercontent.com/51109517/120799061-340e5000-c579-11eb-828b-5c48ed358f28.png" width=700 height=400/>

- commit: 하나의 버전을 만드는 것이라고 생각. 한번의 commit에는 여러개의 파일 또는 한개의 파일을 commit할 수 있다.
- Discard: Working directory에서 변경사항이 있는 파일들(unstaged files)을 변경 상태 이전으로 돌리고 싶을때 사용한다.
- Reset
  - Mixed: commit 내역이 5개 있다(1,2,3,4,5) 3번째 commit에서 Reset Mixed를 하게 되면 4, 5번째 commit이 사라지고 변경사항이 다 날라가는 것이 아니라 working copy로 간다.(즉, 4,5번째 commit의 변경 사항들이 있는채로 add 이전 상태로 가는 것임)
  - Hard: 예를 들어서 commit한 내역이 5개 정도된다. 그중에 3번째 커밋 이후에 한 4,5번째 커밋을 날려버리고 싶을 때 사용하는 기능(조심해서 사용해야 할 기능)
- Revert: 소스트리에서는 Reverse commit이다. 이 기능은 바로 코드들을 바로 전 커밋 단계상태로 만들면서 새로운 커밋을 하나 생성한다(새로운 커밋에는 Revert라고 뜸)
  - 바로 전단계 commit이 아닌 전전단계 등으로 넘어가려고 하면 conflict가 뜰 것이다.(전전 단계로 가려면 Revert 2번 하면 될듯)

- unstaged files(이 영역을 Working copy라고 부름) vs staged files(이 영역을 index 또는 staging area라고 부름)
  - unstaged files: 변경사항이 생긴 파일들의 목록이 뜨는 곳이다.
  - staged files: unstaged files 중에 선택해서 staged하면 이 곳으로 넘어온다.
    - Unstaged files을 선택하는 행위를 add라고 한다.(add하면 Staged files로 넘어간다.)
    - staging area에 올라와 있는 파일들을 commit하면 repository에 하나의 버전으로 올라간다.

- branch: branch를 하나 만들고(실험이란 브랜치) 마스터로 선택한 다음 commit을 총 3개했다. 마스터는 3개의 커밋을 실험 브랜치보다 앞서 있을 것이다. 이상태에서 실험 브랜치를 선택하면 실험 브랜치일때의 상황으로 코드들이 바뀐다.

- merge: 실험 브랜치, 마스터 브랜치가 있다. 실험 브랜치 내용을 마스터 브랜치로 merge하고 싶을 경우, 마스터 브랜치를 선택(checkout)하고 실험 브랜치 오른쪽 눌러서 merge를 누른다.

- merge conflict 해결:
<br>
<br>
<br>
충돌 최소화까지 정리하기

### fast-forward vs 3-way-merge
fast-forward는 단순히 포인터를 최신 커밋으로 옮기는 것을 말합니다.<br>
예를 들어서 commit 0,1,2가 순서대로 있고 commit 2에 master 브랜치가 있다고 칩니다.<br>
이 상태에서 새로운 브랜치인 slave가 commit 3을 만들었다고 칩니다.<br>
그리고 현재 브랜치인 slave에서 master 브랜치로 merge할 경우, master 브랜치가 commit 3로 단순히 옮기게 됩니다.<br>
그 이유는 commit3가 commit2에서 파생됐기 때문입니다.<br>
이런 상황을 fast-forward라고 합니다.<br>
  
<img src="https://user-images.githubusercontent.com/51109517/121125675-e2f4a980-c861-11eb-97bc-b7e760ce8d65.png" width=700 height=400/>
<br>

### 상대 참조

### Merge
<img src="https://user-images.githubusercontent.com/51109517/121136138-45ed3d00-c870-11eb-8183-442a8d6ad3d7.png" width=400 height=400/>

이 상태에서 `git merge main`하면 아무 일도 안 일어난다.<br>
<br>
<img src="https://user-images.githubusercontent.com/51109517/121136432-9e243f00-c870-11eb-8fd7-dcb731190ec7.png" width=400 height=450/>

이 상태에서 `git merge sub`하면 아래와 같이 된다.<br>

<img src="https://user-images.githubusercontent.com/51109517/121136700-e5123480-c870-11eb-9730-8d5c6fa3d02e.png" width=400 height=450/>

이게 fast-forward이다.
<br>

<img src="https://user-images.githubusercontent.com/51109517/121137027-3c180980-c871-11eb-9a5e-120a226f2390.png" width=600 height=300/>

이 상태에서 `get merge sub1`하면 아래와 같이 된다.<br>

<img src="https://user-images.githubusercontent.com/51109517/121137255-6f5a9880-c871-11eb-8840-38647738f4ff.png" width=600 height=400/>

이게 3-way merge이다.<br>


#### Reference>
- https://learngitbranching.js.org/?locale=ko