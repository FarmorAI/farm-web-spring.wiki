# JWT 인증 방식 시큐리티 동작 원리

## 1. 회원가입
- POST: /join -> (DTO) -> JoinController -> (DTO) -> JoinService -> UserEntity -> UserRepository -> DB

## 2. 로그인(인증)
- POST: /login -> 