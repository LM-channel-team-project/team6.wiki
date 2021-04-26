#### ✔️ API

| Column | Feature         | Method | URL                         | Desc                 |
| ------ | --------------- | ------ | --------------------------- | -------------------- |
| Auth   | FindAll         | GET    | /auth                       | 모든 유저 조회       |
|        | FindOne         | GET    | /auth/:id                   | 특정 유저 조회       |
|        | SignUp          | POST   | /auth/signup                | 회원 가입            |
|        | Local Login     | POST   | /auth                       | 로컬 로그인          |
|        | Update User     | PUT    | /auth/:id                   | 회원 정보 수정       |
|        | Delete User     | DELETE | /auth/:id                   | 회원 탈퇴            |
|        |                 |        |                             |                      |
| Oauth  | Kakao Login     | GET    | /auth/oauth/kakao           | 카카오 로그인        |
|        | Kakao Callback  | GET    | /auth/oauth/kakao/callback  | 카카오 콜백          |
|        | Github Login    | GET    | /auth/oauth/github          | 깃허브 로그인        |
|        | Github Callback | GET    | /auth/oauth/github/callback | 깃허브 콜백          |
|        |                 |        |                             |                      |
| Post   | Post            | GET    | /post                       | 모든 글 조회         |
|        |                 | GET    | /post/:id                   | 특정 글 조회(디테일) |
|        |                 | POST   | /post                       | 새 글 작성           |
|        |                 | PUT    | /post/:id                   | 글 수정              |
|        |                 | DELETE | /post/:id                   | 글 삭제              |