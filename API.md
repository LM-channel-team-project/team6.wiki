#### ✔️ API

| Feature | Method | URL       | Desc                 |
| ------- | ------ | --------- | -------------------- |
| Auth    | GET    | /auth     | 모든 유저 조회       |
|         | GET    | /auth/:id | 특정 유저 조회       |
|         | POST   | /auth     | 회원 가입            |
|         | PUT    | /auth/:id  | 회원 정보 수정       |
|         | DELETE | /auth/:id  | 회원 탈퇴            |
|         |        |           |                      |
| Post    | GET    | /post     | 모든 글 조회         |
|         | GET    | /post/:id | 특정 글 조회(디테일) |
|         | POST   | /post     | 새 글 작성           |
|         | PUT    | /post/:id | 글 수정              |
|         | DELETE | /post/:id | 글 삭제              |