# 1. Spring Security 로그인 인증 기능 구현

## 1.1. 로그인 인증 단계
| 순서 | 구분 | 내용 |
|------|------|------|
|1 | 로그인 요청 | - 클라이언트가 `/login` 엔드포인트로 email과 password를 포함한 POST 요청을 보냅니다. <br> - `SecurityAuthFilter`가 이 요청을 가로채서 처리합니다. |
|2 | 인증 토큰 생성 | - `SecurityAuthFilter`의 `attempAuthentication` 메서드 동작 <br> - 요청 body에서 email과 password를 추출 <br> - `UsernamePasswordAuthenticationToken` 토큰 생성 <br> - 이 토큰을 `AuthencicationManager`에 전달 |
|3 | 사용자 정보 조회 | - `DaoAuthenticationProvider`가 인증 프로세스를 처리 <br> - `MemberDetailsService`를 호출하여 사용자 정보 조회 <br> - `MemberMapper`를 통해 데이터베이스에서 사용자 정보 조회 <br> - 조회된 정보를 바탕으로 UserDetails 객체 생성
|4 | 비밀번호 검증 | - `DaoAuthenticationProvider`가 제공된 비밀번호와 저장된 비밀번호를 비교 <br> - 동작 테스트를 위해 평문 비교 진행(password 해시화 X)
|5 | 인증 완료 | - 인증 성공 시, HTTP 세션 생성(30분 타임아웃) <br> - 인증 실패 시, 401 Unatuthorized 응답 반환 

<br>

## 1.2. 시퀸스 다이어그램
```mermaid
sequenceDiagram
    participant C as Client
    participant AF as SecurityAuthFilter
    participant AM as AuthenticationManager
    participant AP as DaoAuthenticationProvider
    participant MDS as MemberDetailsService
    participant MM as MemberMapper
    
    C->>AF: POST /login (email, password)
    AF->>AF: Parse request body
    AF->>AM: authenticate(UsernamePasswordAuthToken)
    AM->>AP: authenticate()
    AP->>MDS: loadUserByUsername(email)
    MDS->>MM: getMemberByEmail()
    MM-->>MDS: Return MemberDto
    MDS-->>AP: Return UserDetails
    AP->>AP: Check password match
    AP-->>AM: Return Authentication
    AM-->>AF: Return Authentication
    AF->>AF: Create session
    AF-->>C: Return success/failure response
```