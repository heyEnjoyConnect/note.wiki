## commit 수정 및 이전 버전으로 돌아하기
```
// 바로 이전 commit message수정
$ git commit --amend

// 이전 버전으로 돌아아기
$ git reset HEAD^
$ git reset HEAD~2
$ git reset HEAD~3

$ git push origin +master

// reset 취소
$ git reflog
3f6db14 HEAD@{0}: HEAD~: updating HEAD  
d27924e HEAD@{1}: checkout: moving from d27924e0fe16776f0d0f1ee2933a0334a4787b4c  
57e53a0 HEAD@{2}: modify : bug 수정

$ git reset --hard HEAD@{1}
```