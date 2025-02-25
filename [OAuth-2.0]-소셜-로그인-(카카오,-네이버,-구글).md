## 1. OAuth 기반 인증/인가 개요

이번 인증/인가 리팩토링에서는 OAuth 2.0 기반의 소셜 로그인 기능을 추가 구현하였습니다.
다양한 소셜 로그인 공급자(카카오, 네이버, 구글)를 통합할 수 있도록 일관된 구조로 개발하였으며,
보안 및 유지보수성을 고려하여 JWT 기반의 인증 시스템과 연계하였습니다.

하지만 인증 전략을 추상화하는 과정에서 각 공급자의 API 응답이 상이하여 일부 커스텀 로직이 필요했으며,
일부 기능은 비즈니스 로직과 결합되어 유지보수 시 주의가 필요합니다.

(현재 프로젝트에서는 JWT 기반의 인증/인가 전략을 적용하였습니다.)

주요 목표:
- OAuth 2.0을 활용한 소셜 로그인 구현
- JWT 기반 인증 시스템과 연계
- 기존 회원은 로그인 처리, 신규 회원은 자동 가입 후 로그인

## 2. 



## 3.






## 4. 시퀀스 다이어그램 


![image](https://github.com/user-attachments/assets/2c2f6f1b-68c1-4451-be49-5872e6439eff)


📝 시퀀스 다이어그램 주요 흐름
1.	사용자(User) 가 프론트엔드에서 카카오 로그인 버튼을 클릭함
2.	React(Front-end) 가 카카오 로그인 URL (https://kauth.kakao.com/oauth/authorize) 로 리디렉트
3.	카카오(Kakao Auth Server) 가 인가 코드 (Authorization Code)를 반환
4.	React 가 받은 인가 코드를 백엔드(Spring 서버)로 전송
5.	Spring 백엔드(MemberService) 가 인가 코드를 이용해 카카오 서버에 Access Token 요청
6.	카카오(Kakao Auth Server) 가 Access Token을 반환
7.	Spring 백엔드 가 Access Token을 이용해 사용자 정보 요청
8.	카카오(Kakao Auth Server) 가 사용자 정보를 반환
9.	Spring 백엔드(MemberService) 가 DB에서 해당 사용자가 존재하는지 확인
- 기존 회원 → 로그인 처리
- 신규 회원 → 회원가입 후 로그인 처리
10.	Spring 백엔드 가 JWT 토큰을 생성하여 React로 반환
11.	React 가 JWT 토큰을 저장하고 로그인 완료

## 5. 결론 및 향후 개선 사항

현재 구현된 사항:
- OAuth 기반 카카오 로그인 구현 완료
- JWT 인증 적용 및 보안 필터 구성 완료
- 기존 회원 로그인 / 신규 회원 자동 가입 처리 적용

추후 개선 필요 사항:
- 카카오 이외에 네이버, 구글 소셜 로그인 추가
- 리프레시 토큰을 적용하여 JWT 갱신 기능 추가
- HTTPS 적용 및 OAuth 보안 강화


