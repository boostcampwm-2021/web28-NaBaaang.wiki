### 브랜치 전략

git flow를 기반으로 세움.

- **main** : 최종 배포를 위한 브랜치.
- **develop** : feature 브랜치 머지 및 main 브랜치에 머지 하기 전 개발 브랜치
- **config** : 개발 환경 설정을 위한 브랜치
    - config/[파트(fe/be)]-[issue 번호]
        - `config/fe-12`
- **feature** : 기능 단위로 개발하는 브랜치
    - feature/[administrator]/[파트(fe/be)]-[feature 이름]
        - `validate-loginpage` (V-O)
        - auth-logging
- **hotfix** : master 브랜치에서 발생한 버그를 수정하는 브랜치
    - hotfix/[administrator]/[bug 이름]
- **fix** : develop 브랜치에서 발생한 버그를 수정하는 브랜치
    - fix/[administrator]/[bug 이름]
- **refactor** : 여러 feature 브랜치들을 develop 브랜치에 merge 후 refactor하는 브랜치

![된다!!](https://i.imgur.com/805UVjw.png)

[참고자료1](https://hyeon9mak.github.io/git-branch-strategy/)
[참고자료2](https://www.youtube.com/watch?v=hOUv1KaJ0pQ&t=409s)


### PR 컨벤션

#### 제목
- [분야] Feat: PR 설명 (오늘 작업한 내용에 대한 설명)
    - feat: fo..... #1
    - feat: fo..... #2
    - feat: fo..... #3
    - feat: fo..... #4 
- [FE] Fix: 가계부 수정 친구 목록 화면 scale하면 화면 넘는 것 수정

#### 내용
- 완료한 Task 목록
     - ex) [x] A 기능 완료 #이슈 번호 
- 작업 설명
   - `완료한 Task 목록` 기반으로 설명??
- 데모 화면(FE 한정)
   


### COMMIT 컨벤션

- {category}: {한글설명} #{이슈 번호}
    - Ex) feat: 로그인 페이지 레이아웃 구현 #1
- 본문에는 commit에 대한 추가 설명(optional)
```
feat: 코드나 테스트를 추가했을 때
fix: 버그를 수정했을 때
remove: 코드를 제거했을 때
update: 코드보다는 문서나 라이브러리 등을 보완했을 때
docs: 문서를 수정했을 때
style: 코드 포맷팅에 대한 부분 변경, CSS 등
rename: 이름을 변경했을 때
move: 코드를 이동할 때
refactor: 코드 리팩토링
test: 테스트 코드 수정에 대한 커밋 
chore : 자잘한 수정(ex .gitignore 수정 같은 경우)
build : 빌드 관련 파일 수정에 대한 커밋
```