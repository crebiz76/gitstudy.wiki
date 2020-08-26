# gitstudy
...
***

***

## git

### # 설치하기

* git : https://git-scm.com/ (git 설치 프로그램)
* Visual Studio Code: https://code.visualstudio.com/ (코드 에디터 프로그램)

***

### # 설정하기(사용자 등록하기)

**`git config --global user.name "<user name>"`**

**`git config --global user.email "<user email>"`**

### # 설정 확인하기

**`git config --global --list`**

### # 설정하기(Alias 등록하기)

**`git config --global alias.l "log --oneline --all --graph"`**

**`git config --global alias.undo "reset --hard HEAD@{1}"`**

### # 설정하기(Merge & Diff 툴 등록하기)

**`git config --global diff.tool bc3`**

**`git config --global difftool.bc3.path="c:\program files\beyond compare 4\bcompare.exe"`**

**`git config --global difftool.prompt=false`**

**`git config --global merge.tool bc3`**

**`git config --global mergetool.bc3.path="c:\program files\beyond compare 4\bcompare.exe"`**

**`git config --global mergetool.prompt=false`**

***

### # 저장소 만들기

**`git init`**

**`git init <folder name>`**

### # 파일 추가하기

**`git add <file name>`**

**`git add *`**

**`git add .`**

### # 상태 확인하기

**`git status`**

### # 파일 확정하기

**`git commit`**

**`git commit -m "<이번 확정본에 대한 설명>"`**

**`git commit -am "<이번 확정본에 대한 설명>"`**

### # 이력 확인하기

**`git log`**

**`git log  --oneline`**

**`git log  --oneline --graph`**

**`git log  --oneline --graph -<n>`**

***

### # 확정 변경하기

**`git commit --amend -m "변경할 메시지" // 마지막 commit 메시지만 변경한다. `**

**`git revert <commit id> // <commit id> 버전으로 되돌린다. 이력은 유지한다. `**

**`git reset <commit id> // <commit id> 버전으로 되돌린다. 이력은 삭제한다. `**

### # 확정 취소하기

**`git reset --soft HEAD^ // 최종 커밋(HEAD) 취소. Index와 변경된 파일은 남아있다.`**

**`git reset (--mixed) HEAD^ // 최종 커밋(HEAD) 취소. 변경된 파일은 남아있다.`**

**`git reset --hard HEAD^ // 최종 커밋(HEAD) 취소하고 변경된 파일까지 복구한다. `**

### # 브랜치 사용하기

**`git branch <branch name>  // <branch name>으로 branch 생성`**

**`git branch -d <branch name> // <branch name>의 branch 삭제`**

**`git branch // branch 확인하기`** 

**`git checkout <branch name> // <branch name>의 branch로 이동하기`**

**`git checkout -b <branch name> // <branch name>의 branch를 생성하고 이동하기`**

### # 통합(merge) 하기 

**`git merge <branch name> // <branch name>의 내용을 현재 branch에 통합하기. `**

**`git merge --no-ff <branch name> // <branch name>의 내용을 현재 branch에 통합하기. (merge commit 생성하기) `**

**`git merge --abort // merge 취소하기. `**

### # 충돌(conflict) 처리하기

**`git mergetool  // merge 툴을 이용하여 conflict 처리하기 `**

***

### # 원격저장소 설정하기(서버 등록하기)

**`git remote add origin <server name> // <server name>의 서버를 등록한다. `**

**`git remote // 원격 저장소 확인하기`**

### # 원격저장소 설정하기(인증하기)

**`$ssh-keygen // 인증키 생성`**

**`$cd /c/Users/<user name>/.ssh  // 인증키 생성 확인`**

**`$cat id_rsa.pub // 인증키 확인 및 복사`**

** 원격저장소에 인증키 등록 **

### # 원격저장소 이용하기 

**`git fetch origin <branch name> // <branch name>의 원격저장소 내용을 가져오기`**

**`git pull origin <branch name> // <branch name>의 원격저장소 내용을 가져와서 merge하기`**

**`git push origin // 로컬저장소 내용을 <server>에 발행하기`**

***

### # 기타

**`git rebase`**

**`git cherry-pick`**

***

## gitflow

### Git-flow 전략의 필요성
하나의 제품을 만들기 위해 여러 아이템들의 통합 개발이 필요하다.
* 형상 관리 및 유지 보수가 무엇보다도 중요하다.
* 개발 단계에서 실시간성이 보장되어야 한다.

각 아이템별로 형상 관리를 위해 하나의 형상 관리 툴을 사용해야 한다.
* 일관성 없는 툴의 사용은 개발 단계에서 형상 관리의 문제점을 낳는다.
* 개발 단계뿐만 아니라, 배포 단계에서도 문제가 발생할 수 있다.

형상 관리 툴은 유지 보수 및 중앙 집중형 방식이 아닌 분산형 방식을 사용해야 한다.
* 중앙 집중형 방식은 서버(Server)에 문제 발생 시 작업을 할 수가 없다.
* 여러 명의 작업자가 동시에 사용 가능하도록 해야 한다.

### Git-flow 전략(실습)

[git-flow ](https://images.app.goo.gl/NJDsqcPLAUF2Houw8)

![git-flow](https://images.app.goo.gl/NJDsqcPLAUF2Houw8)

Git-flow 따라하기
git-flow의 예제를 기반으로 동일하게 구현함으로써 git의 사용법을 익히고 git-flow를 이해한다.

시간의 흐름대로 작성한다. 각 브랜치는 브랜치명과 동일한 텍스트 파일(.txt)을 만든다.

### # 저장소 초기화 
**`git init gitflow_ex`**
### # 폴더 이동
**`cd gitflow_ex`**
### # 파일 생성(master.txt) 
**`echo "master" > master.txt`**
### # 추가
**`git add master.txt `**
### # 커밋
**`git commit -am "master 1"`**
### # 태그
**`git tag 0.1`**

---

### # develop 브랜치 생성 & 체크아웃
**`git checkout -b develop `**
### # 파일 생성(develop.txt)
**`echo "develop" > develop.txt`**
### # 추가
**`git add develop.txt `**
### # 커밋
**`git commit -am "develop 1"`**

---

### # 파일 수정(develop.txt)
**`echo "develop" >> develop.txt`**
### # 커밋
**`git commit -am "develop 2"`**
### # 파일 수정(develop.txt)
**`echo "develop" >> develop.txt`**
### # 커밋
**`git commit -am "develop 3"`**

---

### # feature/a 브랜치 생성
**`git branch feature/a`**
### # feature/b 브랜치 생성
**`git branch feature/b`**
### # feature/a 체크아웃
**`git checkout feature/a`**
### # 파일 생성(feature_a.txt)
**`echo "feature/a" > feature_a.txt`**
### # 추가 
**`git add feature_a.txt `**
### # 커밋
**`git commit -am "feature/a 1"`**

---

### # develop 체크아웃 
**`git checkout  develop `**
### # 파일 수정(develop.txt)
**`echo "develop" >> develop.txt`**
### # 커밋
**`git commit -am "develop 4"`**

---

### # feature/b 체크아웃
**`git checkout feature/b`**
### # 파일 생성(feature_b.txt)
**`echo "feature/b" > feature_b.txt`**
### # 추가 
**`git add feature_b.txt `**
### # 커밋 
**`git commit -am "feature/b 1"`**

---

### # master 체크아웃
**`git checkout master`**
### # hotfix 브랜치 생성 & 체크아웃
**`git checkout -b hotfix`**
### # 파일 생성(hotfix.txt)
**`echo "hotfix" > hotfix.txt`**
### # 추가
**`git add hotfix.txt `**
### # 커밋
**`git commit -am "hotfix 1"`**

---

### # master 체크아웃
**`git checkout master`**
### # 파일 수정(master.txt)
**`echo "master" >> master.txt`**
### # 커밋
**`git commit -am "master 2"`**
### # hotfix 머지 
**`git merge --no-ff hotfix`**
### # 태그 
**`git tag 0.2`**

---

### # feature/a 체크아웃 
**`git checkout feature/a`**
### # 파일 수정(feature_a.txt)
**`echo "feature/a" >> feature_a.txt`**
### # 커밋
**`git commit -am "feature/a 2"`**

---

### # feature/b 체크아웃 
**`git checkout feature/b`**
### # 파일 수정(feature_b.txt)
**`echo "feature/b" >> feature_b.txt`**
### # 커밋
**`git commit -am "feature/b 2"`**

---

### # develop 체크아웃 
**`git checkout  develop `**
### # 파일 수정(develop.txt)
**`echo "develop" >> develop.txt`**
### # 커밋
**`git commit -am "develop 5"`**

---

### # hotfix 머지 
**`git merge --no-ff hotfix `**
### # hotfix 브랜치 삭제하기 
**`git branch -d hotfix`**
### # feature/b 체크아웃 
**`git checkout feature/b`**
### # 파일 수정(feature_b.txt)
**`echo "feature/b" >> feature_b.txt`**
### # 커밋
**`git commit -am "feature/b 3"`**

---

### # develop 체크아웃 
**`git checkout  develop `**
### # 파일 수정(develop.txt)
**`echo "develop" >> develop.txt`**
### # 커밋
**`git commit -am "develop 6"`**

---

### # feature/b 머지 
**`git merge --no-ff feature/b`**
### # feature/b 브랜치 삭제  
**`git branch -d feature/b`**
### # release 브랜치 생성 & 체크아웃
**`git checkout -b release`**
### # 파일 생성(release.txt)
**`echo "release" > release.txt`**
### # 추가 
**`git add release.txt `**
### # 커밋
**`git commit -am "release 1"`**

---

### # 추가 
**`echo "release" >> release.txt`**
### # 커밋 
**`git commit -am "release 2"`**

---

### # develop 체크아웃
**`git checkout develop`**
### # 파일 수정(develop.txt)
**`echo "develop" >> develop.txt`**
### # 커밋
**`git commit -am "develop 7"`**

---

### # release 머지 
**`git merge --no-ff release `**
### # feature/a 체크아웃
**`git checkout feature/a`**
### # 파일 수정(feature_a.txt)
**`echo "feature/a" >> feature_a.txt`**
### # 커밋
**`git commit -am "feature/a 3"`**

---

### # develop 체크아웃
**`git checkout develop`**
### # feature/b 생성 & 체크아웃
**`git checkout -b feature/b`**
### # 파일 수정(feature_b.txt)
**`echo "feature/b" >> feature_b.txt`**
### # 추가 
**`git add feature_b.txt `**
### # 커밋
**`git commit -am "feature/b 4"`**

---

### # release 체크아웃
**`git checkout release `**
### # 추가 
**`echo "release" >> release.txt`**
### # 커밋 
**`git commit -am "release 3"`**
### # feature/b 체크아웃
**`git checkout feature/b`**
### # 파일 수정(feature_b.txt)
**`echo "feature/b" >> feature_b.txt`**
### # 커밋
**`git commit -am "feature/b 5"`**

---

### # release 체크아웃
**`git checkout release `**
### # 추가 
**`echo "release" >> release.txt`**
### # 커밋 
**`git commit -am "release 4"`**

---

### # develop 체크아웃
**`git checkout develop `**
### # 파일 수정(develop.txt)
**`echo "develop" >> develop.txt`**
### # 커밋
**`git commit -am "develop 8"`**

---

### # release 머지 
**`git merge --no-ff release `**
### # feature/b 체크아웃 
**`git checkout feature/b`**
### # 파일 수정(feature_b.txt)
**`echo "feature/b" >> feature_b.txt`**
### # 커밋
**`git commit -am "feature/b 6"`**

---

### # master 체크아웃
**`git checkout master `**
### # 파일 수정(master.txt)
**`echo "master" >> master.txt`**
### # 커밋
**`git commit -am "master 3"`**

---

### # release 머지
**`git merge --no-ff release`**
### # 태그 
**`git tag 1.0`**
### # release 브랜치 삭제  
**`git branch -d release`**
### # feature/a 체크아웃
**`git checkout feature/a `**
### # 파일 수정(feature_a.txt)
**`echo "feature/a" >> feature_a.txt`**
### # 커밋
**`git commit -am "feature/a 4"`**

---

### # develop 체크아웃
**`git checkout develop `**
### # 파일 수정(develop.txt)
**`echo "develop" >> develop.txt`**
### # 커밋
**`git commit -am "develop 9"`**

---

### # feature/b 머지
**`git merge --no-ff feature/b`**
### # feature/a 머지
**`git merge --no-ff feature/a`**
### # feature/b 삭제
**`git branch -d feature/b`**
### # feature/a 삭제
**`git branch -d feature/a`**
### # release 브랜치 생성 & 체크아웃
**`git checkout -b release`**
### # 추가 
**`echo "release" >> release.txt`**
### # 커밋 
**`git commit -am "release 5"`**

---

### # develop 체크아웃
**`git checkout develop `**
### # 파일 수정(develop.txt)
**`echo "develop" >> develop.txt`**
### # 커밋
**`git commit -am "develop 10"`**

---

### # release 머지
**`git merge --no-ff release`**
### # master 체크아웃
**`git checkout master `**
### # 파일 수정(master.txt)
**`echo "master" >> master.txt`**
### # 커밋
**`git commit -am "master 4"`**

---

### # release 머지
**`git merge --no-ff release `**
### # release 브랜치 삭제  
**`git branch -d release`**

---
