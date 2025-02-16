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

## 1.2. 왜 인증 토큰을 생성하나요?
> 인증 토큰을 중간에 생성하는 것은 Spring Security의 디자인 패턴을 따른 것 입니다.<br>
> <br>
>
> **1.2.1. 인증 방식의 추상화**<br>
> - `UsernamePasswordAuthenticationToken`은 `Authentication` 인터페이스를 구현합니다. 이를 통해 email/password 외에도 다양한 인증 방식(OAuth, JWT)을 동일한 인터페이스로 처리할 수 있습니다. 즉 인증 토큰은 "어떤 방식으로 인증할 것인가"를 캡슐화한 것 입니다.<br>
> <br>
>
> **1.2.2. 인증 상태 관리**<br>
> - 인증 토큰은 2가지 상태를 가집니다.<br>
> ```
> // 인증 전 상태
> new UsernamePasswordAuthenticationToken(email, password);
> 
> // 인증 후 상태
> new UsernamePasswordAuthenticationToken(userDetails, null, authorities);
> ```
> <br>
>
> **1.2.3. 책임 분리**<br>
> - `SecurityAuthFilter`: POST 요청에서 인증 정보 추출<br>
> - `AuthenticationMager`: 인증 프로세스 관리<br>
> - `AuthenticationProvider`: 구체적인 인증 로직 수행<br>
> - 토큰은 이들 사이의 표준화된 `데이터 전달 객체 역할`을 하게 됩니다.
> <br>
>
> **1.2.4. 보안 강화**<br>
> - 인증 정보가 토큰 객체로 캡슐화되어 있어 직접적인 password 노출을 방지합니다.
> - 인증 프로세스 전체에서 일관된 형태로 인증 정보를 다룰 수 있습니다. 

<br>

## 1.3. 시퀸스 다이어그램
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

<br>

### 1.4. 문제점 및 해결안
> 인증 방식을 하나의 클래스로 구현하였는데, 만약 새로운 인증 방식으로 변경하게 되면 기존 코드를 수정해야 하는 문제가 발생합니다. 기존 코드의 변경 없이 새로운 클래스를 추가 하기 위해서는 인증 방식을 추상화한 인터페이스를 생성하고 구현체를 통해 인증 방식을 구체화하는 것이 좋을 것 같습니다. 그러면 다양한 인증 방식을 쉽게 변경 가능할 것 같습니다. 