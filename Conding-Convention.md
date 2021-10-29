### 코딩 컨벤션

https://github.com/velopert/velog

#### 폴더명
- PascalCase
    - 컴포넌트 폴더 및 파일
- 
- 기본 : 소문자 kebab-case(단어 구분 기호에 하이픈(-))
- component: PascalCase

#### 파일명
- 기본 : camelCase
- Component : PascalCase

```
# frontend
api
constants
styles
    globalStyles.js
hooks
    useFoo.js
components
    LoginPage
        LoginHeader.jsx
        LoginForm.jsx
utils
    date-utils.js


# backend
backend
    src
        router
            auth
                index.js (라우팅 처리)
                auth.control.js
                auth.service.js
                auth.dao.js
```