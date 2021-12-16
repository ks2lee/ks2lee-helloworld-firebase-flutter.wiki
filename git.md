# git

### 참고 링크 자료
게임 (기본 개념  파악)

**직전 작업 커밋** - 작업완료 커밋 후 커밋 메시지를 변경하고 싶을 때 (작성자 수정 참고)
``` bash
#메시지수정
git commit --amend --message="수정할 메시지" --no-edit
#작성자수정 예시 
git commit --amend --author="kslee<ks.lee@icloud.com>" --no-edit
```
**직전 작업 커밋** - 작업완료 커밋 후 누락된 작업내용을 바로 직전 커밋에 추가하고 싶을 때  
``` bash
#수정한 모든 파일 stage에 추가
git add .
git commit --amend
```


