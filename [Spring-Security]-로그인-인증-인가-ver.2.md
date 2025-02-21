## 1. 인증/인가 개요
> 이번 인증/인가 리팩토링에서는 JWT 기반의 인증을 추가 구현하였습니다. 인증/인가 정책이 바뀔 경우를 대비하여 추상화된 인터페이스를 통해 다양한 인증 전략이 활용될 수 있도록 구현을 진행하였지만, 다른 기능의 비즈니스 로직까지 수정이 필요하고 유지보수 관점에서 쉽지 않을 것 같습니다. 실제 실무에서는 이와 같이 인증전략을 추상화하는 것은 어려울 것 같습니다.  
(그래서 이번 프로젝트는 JWT 기반의 인증/인가 전략을 사용하였습니다.)

<br>

## 2. 인증
### **2.1. 주요 컴포넌트 구성**
> | 컴포넌트 명 | 내용 |
> |------------|------|
> | SecurityConfig   | 보안 설정 클래스 |
> | AuthStrategy     | 인증 전략 인터페이스 |
> | JwtAuthStrategy  | JWT기반 인증 구현체 |
> | JwtFilter        | JWT 검증 필터 |
> | JwtTokenProvider | JWT 토큰 생성 및 검증 |
> | AuthenticationFillter | 사용자 인증 요청 처리 필터 |

### **2.2. 인증 시퀸스**  
`클라이언트 요청` → `AuthenticationFilter` → `AuthenticationManager` → 
`DaoAuthenticationProvider` → `UserDetailsService` → 
`인증 성공` → `AuthStrategy.onAuthSuccess()` → `JWT 생성` → `클라이언트 응답`

<br>

## 3. 세부 구현
### 3.1. SecurityConfig 설정
> | 설정 | 내용 |
> |------------|------|
> | @EnableWebSecurity    | Spring Security 활성화 |
> | PasswordEncoder       | BCrypt 암호화 알고리즘 사용 |
> | AuthenticationManager | 사용자 인증 관리자 구성 |
> | SecurityFilterChain   | HTTP 보안 필터 체인 설정 <br> - CSRF 보호 비활성화 <br> - 기본 폼 로그인/HTTP Basic 인증 비활성화 <br> - 요청 경로별 역할 기반 접근 제어 설정 <br> - CORS 설정 적용 |

```java
@Configuration
@EnableWebSecurity
@RequiredArgsConstructor
public class SecurityConfig {
    // 중요 보안 설정 구현
}
```

<br>

### 3.2. 인증 전략 패턴 (AuthStrategy)
인증 메커니즘(Session, JWT)을 동적으로 전환할 수 있는 확장성 있는 구조를 구현하였으나, 다른 비즈니스 로직에도 영향이 있을 수 있어 지속적인 연구가 필요합니다. (현재는 JWT만 활용하고 있음)

> | 설정 | 내용 |
> |------------|------|
> | @ConditionalOnProperty | 설정에 따라 동적으로 인증 전략 빈 등록 |
> | onAuthSuccess()        | JWT 토큰 생성 및 응답 헤더에 추가 |
> | configHttpSecurity()   | JWT기반 보안 설정 커스텀 적용 |
> | logout()               | 로그아웃 처리 구현 |

```java
@ConditionalOnProperty(name = "spring.auth.strategy", havingValue = "jwt")
public class JwtAuthStrategy implements AuthStrategy {
    // JWT 인증 전략 구현
}
```

<br>

### 3.3. JWT 토큰 관리 (JwtTokenProvider)
> | 설정 | 내용 |
> |------------|------|
> | 토큰 생성   | HMAC-SHA256 알고리즘을 사용한 서명 방식 |
> | 클레임 관리 | 사용자 이메일, 역할 정보 저장 |
> | 토큰 검증   | 만료 시간 검증, 서명 유효성 검증 |
> | 정보 추출   | 토큰에서 사용자 이메일과 역할 추출 |

```java
@Component
public class JwtTokenProvider {
    // JWT 토큰 생성, 검증, 정보 추출 기능
}
```

<br>

### 3.4. JWT 필터 (JwtFilter)
> | 설정 | 내용 |
> |------------|------|
> | OncePerRequestFilter 상속 | 각 요청당 한 번만 실행 보장 |
> | 토큰 추출                 | Authorization 헤더에서 Bearer 토큰 추출 |
> | 토큰 검증                 | 만료 여부 및 서명 검증 |
> | 인증 컨텍스트 설정         | 검증된 사용자 정보로 SecurityContext 구성 |

```java
public class JwtFilter extends OncePerRequestFilter {
    // 요청마다 JWT 검증 및 인증 컨텍스트 설정
}
```

<br>

### 3.5. 인증필터 (AuthenticationFilter)
> | 설정 | 내용 |
> |------------|------|
> | attemptAuthentication()      | 클라이언트 요청에서 자격 증명 추출 및 인증 시도 |
> | successfulAuthentication()   | 인증 성공 시 전략 패턴에 따른 후속 처리 |
> | unsuccessfulAuthentication() | 인증 실패 시, 401 Unauthorized 응답 |

```java
public class AuthenticationFilter extends UsernamePasswordAuthenticationFilter {
    // 사용자 로그인 요청 처리
}
```

<br>

## 4. 주요 보안 특징
### 4.1. STATELESS 세션 관리
- JWT기반 인증은 서버 측 세션 상태를 유지하지 않으므로 STATELESS 설정
- 각 요청은 자체적으로 인증 정보(JWT)를 포함
- 요청 처리 후 생성된 SecurityConText는 즉시 소멸

```java
http.sessionManagement(session -> session
    .sessionCreationPolicy(SessionCreationPolicy.STATELESS))
```

### 4.2. 권한 기반 접근 제어
- URL 패턴 기반의 세분화된 접근 제어
- ADMIN, USER 기반의 리소스 제어
- 인증되지 않은 요청에 대한 정책 적용

```java
.authorizeHttpRequests(authorizeHttpRequests -> authorizeHttpRequests
    .requestMatchers("/admin/**").hasRole(MemberRole.ADMIN.toString())
    .requestMatchers("/auth/**").hasAnyRole(MemberRole.ADMIN.toString(), MemberRole.USER.toString())
    .anyRequest().permitAll()
)
```

### 4.3. CORS 보안 설정
- 다양한 출처(도메인)의 리소스 접근 정책 설정
- 허용된 HTTP 메서드 및 헤더 설정
- 인증 정보(쿠키, 토큰) 포함 여부 설정

```java
@Bean
public CorsConfigurationSource corsSource() {
    // 교차 출처 리소스 공유 설정
}
```

<br>

## 5. 인증 시퀸스 다이어그램
```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant AF as AuthenticationFilter
    participant AM as AuthenticationManager
    participant DP as DaoAuthenticationProvider
    participant MDS as MemberDetailsService
    participant JAS as JwtAuthStrategy
    participant JTP as JwtTokenProvider

    %% 로그인 프로세스
    rect rgb(230,245,255)
    Note right of Client: 로그인 프로세스
    Client->>+AF: 1. POST /login (email, password)
    AF->>AF: 2. 요청 본문에서 자격 증명 추출
    AF->>+AM: 3. authenticate(UsernamePasswordAuthenticationToken)
    AM->>+DP: 4. authenticate(Authentication)
    DP->>+MDS: 5. loadUserByUsername(email)
    MDS-->>-DP: 6. UserDetails 반환
    DP->>DP: 7. 비밀번호 검증 (BCrypt)
    DP-->>-AM: 8. 인증된 Authentication 객체 반환
    AM-->>-AF: 9. 인증된 Authentication 객체 반환
    AF->>+JAS: 10. onAuthSuccess(req, resp, authentication)
    JAS->>+JTP: 11. createJwtToken(email, role)
    JTP-->>-JAS: 12. JWT 토큰 반환
    JAS->>JAS: 13. "Authorization: Bearer {token}" 헤더 추가
    JAS-->>-AF: 14. 완료
    AF-->>-Client: 15. 200 OK + JWT 토큰 (Authorization 헤더)
    end
    
    %% 로그아웃 처리
    rect rgb(255,240,230)
    Note right of Client: 로그아웃 프로세스
    Client->>+AF: 1. POST /logout + "Authorization: Bearer {token}" 헤더
    AF->>+JAS: 2. logout(req, resp)
    JAS->>JAS: 3. 로그아웃 응답 메시지 생성
    JAS-->>-AF: 4. 로그아웃 성공 응답
    AF-->>-Client: 5. 200 OK {"success": true, "message": "Logout Success"}
    Note over Client: 6. 클라이언트는 로컬 저장소에서<br/>토큰을 삭제해야 함
    end
```
```mermaid
sequenceDiagram
    participant Client as 클라이언트
    participant JF as JwtFilter
    participant JTP as JwtTokenProvider
    participant SC as SecurityContextHolder
    participant API as API Controller
    participant RS as Resource Service

    rect rgb(230,255,240)
    Note right of Client: 인증된 API 요청 처리
    Client->>+JF: 1. API 요청 + "Authorization: Bearer {token}" 헤더
    JF->>JF: 2. "Authorization" 헤더에서 토큰 추출
    JF->>+JTP: 3. 토큰 유효성 검증 (isJwtExpired)
    JTP-->>-JF: 4. 검증 결과
    
    alt 유효한 토큰
        JF->>+JTP: 5a. 토큰에서 사용자 정보 추출 (getEmail, getRole)
        JTP-->>-JF: 6a. email, role 반환
        JF->>JF: 7a. UserDetails 객체 생성
        JF->>+SC: 8a. SecurityContext에 Authentication 설정
        SC-->>-JF: 9a. 완료
        JF->>+API: 10a. 요청 전달 (필터 체인 계속)
        API->>+SC: 11a. 현재 인증된 사용자 조회
        SC-->>-API: 12a. Authentication 객체 반환
        API->>+RS: 13a. 비즈니스 로직 실행
        RS-->>-API: 14a. 처리 결과 반환
        API-->>-JF: 15a. API 응답
        JF-->>-Client: 16a. 200 OK + 응답 데이터
    else 유효하지 않은 토큰
        JF->>JF: 5b. 인증 시도 없이 필터 체인 계속
        JF->>+API: 6b. 요청 전달
        API->>API: 7b. 권한 검사 실패
        API-->>-JF: 8b. 403 Forbidden 응답
        JF-->>-Client: 9b. 403 Forbidden
    end
```

<br>

## 6. 보안 고려 사항
> 현재 개발 환경으로 HTTP를 사용하고 있습니다. 프로덕션 환경으로 배포를 목적으로 한다면 HTTPS를 적용하므로 추후 수정 예정입니다. 현재는 기본적인 JWT 인증만 구현하였으므로, 이후 리프레시 토큰 발급 및 로깅 & 모니터링 전략에 대해서도 보완이 필요할 것 같습니다.