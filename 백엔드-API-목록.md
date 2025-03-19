## 1. SecurityConfig
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 로그인 | /api/login | POST | 사용자 로그인 | 로그인 정보 | JWT 토큰 |
| 로그아웃 | /api/logout | POST | 사용자 로그아웃 | 없음 | 결과 메시지 |

## 2. MemberController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 회원 전체 조회 | /api/member/admin | GET | 전체 회원 조회 (관리자 전용) | 없음 | List<MemberDto> |
| 회원 등록 | /api/member/join | POST | 회원 등록 | MemberDto | String |
| 닉네임 중복 검사 | /api/member/join/nickname<br>/{nickname} | GET | 닉네임 중복 검사 | 없음 | Boolean |
| 이메일 중복 검사 | /api/member/join/email/{email} | GET | 이메일 중복 검사 | 없음 | Boolean |
| 토큰으로 회원 조회 | /api/member/auth | GET | 토큰으로 회원 조회 | 없음 | MemberDto |
| ID로 회원 조회 | /api/member/auth/{memberId} | GET | ID로 회원 조회 | 없음 | MemberDto |
| 회원 수정 | /api/member/auth/{memberId} | PUT | 회원 수정 | Map<String, String> | String |
| 회원 삭제 | /api/member/auth/{memberId} | DELETE | 회원 삭제 | 없음 | Void |
| 사용자 정보 반환 | /api/member/user | GET | JWT 토큰을 이용해서 사용자 정보 반환 | 없음 | MemberDto |
| 프로필 이미지 업로드| /api/member/auth/upload-profile | PUT | 회원 프로필 이미지 업로드 | MultipartFile | Map<String, String> |
| 이메일 찾기 | /api/member/auth/find-email | POST | 아이디 찾기 | MemberDto | ResponseApi<br><Map<String,String>> |


## 3. NoticeController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 공지사항 목록 조회 | /api/notice/list | GET | 공지사항 목록 조회 | PageRequestDto | PageResponseDto<NoticeDto> |
| 공지사항 상세 조회 | /api/notice/{noticeId} | GET | 공지사항 상세 조회 | 없음 | NoticeDto |
| 공지사항 등록 | /api/notice | POST | 공지사항 등록 | NoticeDto | String |
| 공지사항 수정 | /api/notice/{noticeId} | PUT | 공지사항 수정 | NoticeDto | Map<String, String> |
| 공지사항 삭제 | /api/notice/{noticeId} | DELETE | 공지사항 삭제 | 없음 | String |

## 4. OrderController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 주문 생성 | /api/order | POST | 주문 생성 | OrderRequestDto | ResponseApi<OrderResponseDto> |
| 주문 조회 | /api/order/{orderNumber} | GET | 주문 조회 | 없음 | ResponseApi<List<OrderItemDto>> |
| 회원 주문 조회 | /api/order/member/{memberId}| GET | 회원 주문 조회 | 없음 | ResponseApi<List<OrderResponseDto>> |

## 5. CartController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 장바구니 추가 | /api/cart | POST | 장바구니에 상품 추가 | productId, quantity | ResponseApi<String> |
| 장바구니 목록 조회 | /api/cart | GET | 장바구니 목록 조회 | 없음 | ResponseApi<List<CartItemDto>> |
| 장바구니 상품 삭제 | /api/cart | DELETE | 장바구니 상품 삭제 | productId | ResponseApi<String> |

## 6. BoardController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 게시판 목록 조회 | /api/board/list | GET | 게시판 목록 조회 | PageRequestDto | PageResponseDto<BoardDto> |
| 게시판 상세 조회 | /api/board/{boardId} | GET | 게시판 상세 조회 | 없음 | BoardDto |
| 게시판 등록 | /api/board | POST | 게시판 등록 | BoardDto | String |
| 게시판 수정 | /api/board/{boardId} | PUT | 게시판 수정 | BoardDto | Map<String, String> |
| 게시판 삭제 | /api/board/{boardId} | DELETE | 게시판 삭제 | 없음 | Map<String, String> |

## 7. CommentController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 댓글 목록 조회 | /api/board/comments/{boardId} | GET | 댓글 목록 조회 | 없음 | List<CommentDto> |
| 댓글 추가 | /api/board/comments | POST | 댓글 추가 | CommentDto | Map<String, String> |
| 댓글 삭제 | /api/board/comments/{commentId} | DELETE | 댓글 삭제 | 없음 | Map<String, String> |
| 댓글 수정 | /api/board/comments/{commentId} | PUT | 댓글 수정 | CommentDto | Map<String, String> |

## 8. InquiryController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 문의 목록 조회 | /api/inquiry/list | GET | 문의 목록 조회 | PageRequestDto | PageResponseDto<InquiryDto> |
| 문의 상세 조회 | /api/inquiry/{inquiryId} | GET | 문의 상세 조회 | 없음 | InquiryDto |
| 문의 등록 | /api/inquiry | POST | 문의 등록 | InquiryDto | String |
| 문의 수정 | /api/inquiry | PUT | 문의 수정 | InquiryDto | String |
| 문의 삭제 | /api/inquiry/{inquiryId} | DELETE | 문의 삭제 | 없음 | String |

## 9. FileUploadController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 파일 업로드 | /api/upload | POST | 파일 업로드 및 처리 | List<MultipartFile> | Map<String, Object> |
| AI 결과 목록 조회 | /api/ai | GET | AI 결과 목록 조회 | 없음 | List<AiResultDto> |
| AI 결과 상세 조회 | /api/ai/{aiResultId} | GET | AI 결과 상세 조회 | 없음 | AiResultDto |
| AI 결과 삭제 | /api/ai/{aiResultId} | DELETE | AI 결과 삭제 | 없음 | String |

## 10. WeatherController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 날씨 정보 조회 | /api/weather | GET | 날씨 정보 조회 | lat, lon, baseDate, baseTime | Map<String, Map<String, Object>> |

## 11. AnalysisController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 분포 데이터 조회 | /api/distribution/get | GET | FastAPI에서 분포 데이터 조회 | 없음 | List<Map<String, Object>> |

## 12. InfoController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 블로그 정보 검색 | /api/info | GET | 블로그 정보 검색 | query (String) | Map<String, Object> |
| 기술 정보 조회 | /api/info/tech | GET | 기술 정보 조회 | query (String) | List<Map<String, String>> |
| 버그 정보 조회 | /api/info/bug | GET | 버그 정보 조회 | 없음 | List<Map<String, String>> |

## 13. SocialController
| API | 경로 | 메서드 | 설명 | 요청 형식 | 응답 형식 |
|--------------------|-------------------------------|---------|----------------------------------------|-------------------|-------------------|
| 소셜 로그인 카카오 | /api/member/social/kakao | POST | 소셜 로그인 카카오 | - | Map<String, Object> |
| 소셜 로그인 구글 | /api/member/social/google | POST | 소셜 로그인 구글 | - | Map<String, Object> |
| 소셜 로그인 네이버 | /api/member/social/naver | POST | 소셜 로그인 네이버 | - | Map<String, Object> |
| 네이버 토큰 발급 | /api/member/social/naver/token | GET | 네이버 토큰 발급 | code 파라미터 | Map<String, Object> |