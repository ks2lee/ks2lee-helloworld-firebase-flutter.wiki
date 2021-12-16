### 참고 링크 자료
게임 (기본 개념  파악)

**직전 작업 커밋** - 작업완료 커밋 후 **커밋 메시지**를 변경하고 싶을 때 (작성자 수정 참고)
``` bash
#메시지수정
git commit --amend --message="수정할 메시지" --no-edit
#작성자수정 예시 
git commit --amend --author="kslee<ks.lee@icloud.com>" --no-edit
```
```
#sourcetree 툴에서
1. 좌측 상단의 커밋 아이콘을 클릭
2. 우측 하단의 "Commit options"  를 클릭한 후에 메뉴에서 Amend latest commit 클릭
```

**직전 작업 커밋** - 작업완료 커밋 후 **누락된 작업내용**을 바로 직전 커밋에 추가하고 싶을 때  
``` bash
#수정한 모든 파일 stage에 추가 - 특정 파일만?
git add .
git commit --amend
```

**직전 작업이 아닌 커밋의 메시지는??** 
```bash
git rebase -i <수정할 커밋들의 부모 커밋>
#커밋 메시지 수정 화면에서 
#pick 을 edit 로 변경한 후 :wq 저장 종료한다.
#edit 로 변경한 첫번째로 선택된 커밋의 메시지를 변경한다.
git commit --amend --message="수정할 메시지" --no-edit
#변경 완료 후 edit 로 변경한 커밋 갯수만큼 커밋 위치를 이동하여 변경작업을 반복한다.
git rebase --continue 
```
참고 링크 : https://mizzo-dev.tistory.com/entry/git-commit-edit

```
#sourcetree 툴에서는?
1. 수정할 커밋들의 부모 커밋 오른쪽 클릭 "Rebase children of <커밋ID> interactively..." 항목을 선택한다.
2. 팝업된 대화상자에서 메시지를 수정할 커밋의 "Amend commit?" 체크박스를 선택한다.
3. 좌측 상단의 커밋 아이콘을 클릭
4. 우측 하단의 "Commit options"  를 클릭한 후에 메뉴에서 Amend latest commit 클릭하여 메시지를 수정한다.
5. 메뉴 > Actions > Continue rebase 를 클릭한다.
```

수정된 사항을 원격저장소에 강제로 올리기
```bash
git push --force
```

자세히 알아보기 : https://git-scm.com/book/ko/v2/Git-도구-히스토리-단장하기