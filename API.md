# API — 음식 주문 웹 서비스 REST API 명세

- 프로젝트: food-order-service
- 작성일: 2026-12-24
- 버전: v0.1 (구현 전 API 계약 설계안)
- 기준: [REQUIREMENTS.md](REQUIREMENTS.md), [PRD.md](PRD.md), [FEATURES.md](FEATURES.md), [USER_FLOW.md](USER_FLOW.md), [ARCHITECTURE.md](ARCHITECTURE.md), [ERD.md](ERD.md)
- 후속: UI_DESIGN.md, TEST_PLAN.md, OpenAPI 및 Postman 컬렉션
- 상태: STEP 1~10과 ADR-01~11 적용. 이 문서는 내부 API 설계이며 실제 서버/외부 제공자 연동 완료를 뜻하지 않는다. 새 사용자 결정은 §2에 추적한다.

## 1. 범위 및 기본 규칙

- REST/JSON, 기준 경로 /api. Compose에서는 동일 오리진 프록시를 통하여 상대 경로로 호출한다. 실제 host/port는 초기화 단계에서 확정.
- 모든 API는 MVP 기능 ID 및 화면 흐름과 연결한다. P1/P2 및 제외 기능은 구현 범위와 구분한다.
- 비회원은 활성 음식점·메뉴·공개 리뷰 및 카테고리를 조회할 수 있다(AP-D01 확정). 장바구니·주문은 인증된 CUSTOMER만 사용한다. 저장 주소, 내 정보, 결제, 리뷰 작성 및 관리 API도 각 권한을 검증한다.
- 고객의 실제 금액 지불·배달은 없음. 외부 PG 테스트 키와 가상 데이터만 사용. 사용자 카드번호/CVC/서버 시크릿은 요청·응답·로그·DB에 포함시키지 않는다.
- 요청은 application/json(본문 없는 GET/DELETE 예외); JSON의 속성명 camelCase, 누락·null·빈 문자열 의미는 필드별로 명시.
- 다른 사용자의 ID나 role을 요청에 넣어 권한을 획득하지 못하도록 사용자 식별은 인증 정보에서 결정한다.
- BIGINT ID 및 version은 JavaScript 정수 정밀도 문제 방지를 위해 JSON의 10진 문자열(예: "42")로 제공·요청하는 안. UUID 요청키는 UUID 문자열. 금액은 KRW 정수 JSON number로서 합의 상한 및 JavaScript 안전 정수 이하; 서버는 BIGINT 및 오버플로 검증. 수량/별점/page는 정수 JSON number. 시각은 ISO 8601 UTC 문자열; 화면 KST 표시.
- 예시의 값은 가상 데이터이며 실제 토큰/키/거래 식별자가 아니다.
- 코드와 OpenAPI 명세를 구현할 때 URL/HTTP/DTO·에러 스키마·테스트를 일치시킨다.

## 2. 정책 및 의사결정

### 2.1 유지된 결정

| ID | 규칙 및 API 영향 |
|---|---|
| ADR-01 | Access + Refresh Token, 새로고침 시 유효 세션 복구 |
| ADR-02/04 | OWNER 한 명당 음식점 하나, 음식점도 OWNER 하나. owner API에서 인증된 OWNER의 음식점으로 고정 |
| ADR-03 | FE/API 동일 오리진 |
| ADR-05 | 음식점 대표 카테고리 하나 |
| ADR-06 | OWNER가 배달비·최소금액 설정, 주문 검증 및 당시 설정 스냅샷 |
| ADR-07 | 주문당 리뷰 하나, 삭제 뒤 재작성 불가 |

### 2.2 신규 사용자 결정 / 계약 설계안

이 섹션은 본 작성 과정의 신규 선택과 기존 D-01~12 및 ERD DB-01~10의 관계를 관리한다. 확정되지 않은 정책은 제안임을 명시한다.

| ID | 검토 항목 | 상태 및 계약 |
|---|---|---|
| AP-D01 | 비회원 공개 범위 | 사용자 확정: 활성 음식점·메뉴·공개 리뷰 조회 허용, 장바구니·주문은 로그인한 CUSTOMER만 가능(D-01 확정) |
| AP-D02 | 세션 만료 | 사용자 확정: Access Token 15분(900초), Refresh 세션 최초 로그인 기준 최대 7일(604800초). 회전해도 세션 절대 만료를 연장하지 않음; 저장·폐기·동시 탭 등 나머지 보안 정책은 검토 |
| AP-D03 | 최소 주문금액 | 사용자 확정: 배달비 제외 상품 합계(subtotalAmount)와 비교. subtotalAmount >= minimumOrderAmount일 때 최소금액 조건 충족 |
| AP-D04 | 리뷰 본문 | 사용자 확정: 별점 1~5 정수 필수, 리뷰 본문은 선택. 삭제 후 재작성 불가(ADR-07) 유지 |
| AP-D05 | 외부 제공자 | 사용자 확정: 현재 업체 독립 내부 계약 작성, 실제 연동 전에 공식 이용/테스트 조건을 조사하고 주소 검색·PG 업체 선정. 업체 자체는 아직 미확정 |
| AP-D06 | 수정 화면 상세 조회 | 사용자 확정: 기존 A01~A55 유지, A56(OWNER 메뉴 상세), A57(CUSTOMER 본인 리뷰 상세) 추가; 총 57개 HTTP API. |

### 2.3 기타 구현 전 확정 사항

- 계정 발급/배정은 통제된 개발 시드 절차 유지. 미배정 OWNER는 관리 요청 차단. 미배정/비활성 OWNER의 음식점 신규 주문 차단 확정(ADR-10).
- ADR-11 확정: 카트 서로 다른 메뉴 최대 30종, 메뉴별 수량 1~30개, 메뉴 단가 1~200,000원, 배달비 0~20,000원, 최소 주문금액 0~100,000원, 주문 총액 1~1,000,000원. 서버·ERD·DTO·CHECK/트랜잭션·테스트 동일 적용. PG 업체 상한이 더 낮으면 연동 전 승인받아 조정한다.
- 이메일 최대 254자 및 앞뒤 공백 제거·소문자 정규화 확정, 비밀번호 8~64 Unicode 코드 포인트(유효 UTF-8, 잘라내지 않음; Argon2id 적용, 최장 256 UTF-8 바이트), 닉네임 2~30자, 메뉴명 1~100자, 설명 1000자 이하, 이미지 URL 2048자 이하 허용 출처의 HTTPS 참조.
- 주소 기본 255자, 상세 255자, 우편번호 20자. 주소 검색 제공자 계약에 맞춰 조정. 상세주소는 기본주소만으로 사용 가능한 주소일 때 생략/빈 값 허용(사용자 확정 2026-12-24). 저장 시 NULL로 정리하며 주소/주문 검증에서 필요 여부를 확인한다.
- 회원·음식점 비활성화는 진행 중 주문/확인 필요 결제와 충돌 시 거절(ADR-10). 로그아웃/비활성·배정 변경의 동시 요청은 서비스에서 검증.
- OWNER는 배달비·최소금액 설정만 P0 추가. 전체 음식점 정보 수정, 이미지 업로드, 고급 통계, 소셜 로그인은 P1.
- PG 승인 유효시간·거래 식별자/웹훅·오류 매핑·복구 주기, 주소 검색의 검증 가능한 후보 식별자는 실제 계약 확인 전 미확정.

ADR-08~11의 확정 사항은 ARCHITECTURE §2.1.1을 따른다. A24/A27~29/A31/A35의 클라이언트 멱등키는 ERD idempotency_requests에 저장하며 PG 내부 시도와 분리한다.

## 3. 공통 응답 계약

### 3.1 성공

200 조회/갱신, 201 신규 생성, 202 승인/취소/확인 처리 중, 204 성공한 삭제/로그아웃 등 본문 없음. 생성 응답의 Location은 필요한 경우 제공한다.

```json
{
  "data": {
    "id": "123",
    "name": "가상 음식점"
  },
  "requestId": "example-trace-id"
}
```

목록은 같은 envelope의 data에 다음 페이지 객체를 담는다.

```json
{
  "data": {
    "items": [],
    "page": 0,
    "size": 20,
    "totalElements": 0,
    "totalPages": 0
  },
  "requestId": "example-trace-id"
}
```

page 0부터, size 기본 20·최대 100 제안. sort는 각 목록에 허용한 명시적 열거값만 지원한다. ID 보조 정렬로 동률 안정화. 0건/범위 이후 페이지는 정상 빈 items; 잘못된 음수·size 0·지원하지 않는 sort는 400. 실제 정렬/검색 제한은 쿼리 검증·실측 후 확정.

### 3.2 실패

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "reason": "QUANTITY_OUT_OF_RANGE",
    "message": "수량을 확인해 주세요.",
    "fields": [
      {"field": "quantity", "message": "허용된 수량 범위를 벗어났습니다."}
    ]
  },
  "requestId": "example-trace-id"
}
```

fields는 필드 오류가 있을 때만 제공. 오류는 제어용 안정적인 code/reason과 사용자용 메시지로 분리. 내부 스택/SQL/키·토큰·개인정보·PG 응답 원문 금지. 타인 리소스 및 공개 비활성 리소스는 404로 존재를 감추는 안, 역할 불일치는 403. 요청 ID는 서버가 생성하거나 검증한 비민감 상관 ID이며 Idempotency-Key와 구분.

| HTTP | code | 대표 reason / 처리 |
|---|---|---|
| 400 | VALIDATION_ERROR | INVALID_FIELD, INVALID_SORT, INVALID_PAGE, INVALID_QUANTITY, AMOUNT_OUT_OF_RANGE, PREVIEW_TOKEN_INVALID, INVALID_REQUEST_KEY |
| 401 | UNAUTHENTICATED | LOGIN_FAILED, TOKEN_EXPIRED, TOKEN_INVALID, REFRESH_EXPIRED, SESSION_REVOKED |
| 403 | FORBIDDEN | ROLE_NOT_ALLOWED, ACCOUNT_INACTIVE, OWNER_NOT_ASSIGNED, CSRF_INVALID |
| 404 | NOT_FOUND | RESOURCE_NOT_FOUND(타인/미배정 소유 리소스 포함) |
| 409 | CONFLICT | EMAIL_DUPLICATE, VERSION_CONFLICT, IDEMPOTENCY_CONFLICT, CART_RESTAURANT_CONFLICT, CART_EMPTY, CART_ITEM_LIMIT_EXCEEDED, ORDER_AMOUNT_LIMIT_EXCEEDED, RESTAURANT_NOT_ORDERABLE, MENU_UNAVAILABLE, PRICE_CHANGED, MINIMUM_ORDER_NOT_MET, ORDER_STATE_CONFLICT, PAYMENT_STATE_CONFLICT, REVIEW_ALREADY_EXISTS, ACTIVE_ORDER_EXISTS |
| 422 | EXTERNAL_FAILURE | PG_DECLINED 등 확인된 테스트 PG 명시 실패(상태값도 별도 조회 가능) |
| 429 | RATE_LIMITED | LOGIN_RATE_LIMIT, SEARCH_RATE_LIMIT 등 제한 적용 시. 구체 제한은 보안/업체 계약 후 확정 |
| 502/503 | EXTERNAL_FAILURE | ADDRESS_PROVIDER_ERROR, PG_UNAVAILABLE. 승인 결과가 불명확하면 이 코드로 실패 확정하지 않음 |
| 500 | INTERNAL_ERROR | 예기치 않은 장애, 비민감 추적 ID |
| 202 (성공 envelope) | RESULT_UNKNOWN(처리 코드) | PROCESSING, APPROVAL_UNKNOWN, CANCEL_UNKNOWN: data의 paymentStatus/processingCode로 반환하며 오류/승인 성공과 구분 |

PG 명시 승인 거절은 FAILED를 기록했을 때 422와 명시 실패 사유로 응답한다는 안. 사용자가 결제창을 중단했을 때 PG 거래 성공 여부가 불명확하면 확인 상태 조회를 안내한다. 비동기 처리 중인 202는 HTTP 오류 envelope를 반환하지 않으며 현재 주문·결제 상태를 표시한다.

### 3.3 인증/버전/중복 방지 공통 헤더

| 헤더 | 적용 | 규칙 |
|---|---|---|
| Authorization: Bearer (Access Token) | 보호 API | 사용자·세션·역할·소유권·활성 검사. 공개 GET은 생략 가능(보낸 잘못된 토큰을 무시하지 않음) |
| Cookie | refresh/logout 등 | Refresh Token HttpOnly 쿠키 확정, 원문 응답 JSON 없음 |
| X-CSRF-Token | 모든 인증 POST (가입·로그인·갱신·로그아웃) | 정확한 same-origin Origin 및 CSRF token 헤더 검증; bootstrap 아래 |
| Idempotency-Key: UUID | 주문 생성, 결제 시작/승인/보정, 고객 취소, OWNER 거절 등 외부 효과 작업 | 논리 요청별 키. 동일 키·동일 입력은 기존 결과/진행 상태, 같은 키 다른 입력은 409; 승인 타임아웃은 조회 우선 |
| expectedVersion | 장바구니/주문/OWNER 설정 및 메뉴 변경·관리 변경(지원 시) | JSON 본문 문자열 또는 명시 query, 현재 버전 검사 및 충돌 시 409. 별도 버전이 없는 리소스는 §4~11 정책 적용 |

서버는 actor/operation/client_key 유일 제약 및 요청 해시를 idempotency_requests에 영속화한다(ADR-09). 모든 쓰기 API에 단순 자동 재시도를 적용하지 않는다. 주문 요청은 orders.creation_request_id 및 정규 요청 해시와 연결하며 payment_attempts.idempotency_request_id는 내부 호출 ID와 별도로 논리 요청을 참조한다. 동일 키/동일 입력 재전송은 소유권·해시 검증 후 기존 결과 조회만 수행한다.

## 4. API 상세 — 인증 및 사용자

표기: G=비회원·공개, C=CUSTOMER, O=OWNER, A=ADMIN, U=적절한 활성 인증 계정, S=서버 내부 처리. 아래 행에는 요청·정상 코드/DTO·권한·검증·특정 실패를 정의하며 §3의 공통 오류와 §12의 DTO 필드를 함께 적용한다. 모든 경로 앞에는 /api를 붙인다.

| ID | 메서드 / 경로 | 권한 | 요청 | 성공 | 검사 및 실패 |
|---|---|---|---|---|---|
| A01 | GET /auth/csrf | G/U | 없음 | 200 CsrfToken | 가입·로그인·cookie 갱신/로그아웃 보호용 사전 인증 CSRF bootstrap. 토큰 인증의 대체 아님 |
| A02 | POST /auth/signup | G | email,password,nickname + CSRF 및 Origin | 201 UserSelf | 형식·길이·정규화 이메일(앞뒤 공백 제거·소문자) 중복, CUSTOMER 고정, 비허용 role 입력 400, 중복 409 |
| A03 | POST /auth/login | G | email,password + CSRF 및 Origin | 200 AuthResult + Refresh 쿠키 | 해시 일치, 활성, 잘못된 자격증명 401(존재 노출 금지), 제한 적용 시 429 |
| A04 | POST /auth/refresh | 갱신 세션 | Cookie + CSRF 및 Origin, body 없음 | 200 AuthResult + 회전 쿠키 | 세션/해시/만료/활성/소비 확인, 401 또는 403 |
| A05 | POST /auth/logout | 해당 세션 | Cookie/Access + CSRF 및 Origin, body 없음 | 204, 쿠키 제거 | 본인 세션만 폐기; 폐기/만료된 확인 가능 쿠키 또는 인증 정보 없음 204, 위조/불일치 401 |
| A06 | GET /users/me | U | 없음 | 200 UserSelf | 활성 본인, 비밀/해시 미반환 |
| A07 | PATCH /users/me | C | nickname | 200 UserSelf | CUSTOMER 본인만, 허용 필드만, role/email/password/status/id 등 400. OWNER/ADMIN 403 |

연결: AUTH-01~03, USER-01; UF-02~03, UF-15. 가입 이후 로그인으로 이동; 비밀번호 변경/재설정 및 소셜 로그인은 별도 승인 없이 추가하지 않는다.

### 4.1 Token 계약

- AP-D02 확정: Access Token의 유효기간은 발급 시점 기준 15분(900초). Refresh 세션은 최초 로그인부터 최대 7일(604800초), 회전/새로고침으로 절대 만료시간을 연장하지 않는다. 갱신 세션 만료 또는 폐기 시 재로그인이 필요하다.

- AuthResult는 accessToken 및 accessTokenExpiresInSeconds와 현재 사용자 공개 필드만 반환하고 Cache-Control: no-store를 적용한다.
- Refresh Token은 HttpOnly 쿠키에만 저장하고 서버는 갱신 세션/회전 토큰 해시를 보관한다(ADR-08). Access는 메모리에만 보관한다. 운영 HTTPS Secure 등 쿠키 속성 및 로컬 TLS/HTTP 개발 예외를 확정. Path·SameSite·CSRF·CORS/Origin 허용 목록을 함께 검토한다.
- 2026-12-25 사용자 승인: GET /auth/csrf(A01)의 응답 토큰을 모든 인증 POST(A02~A05)의 X-CSRF-Token 헤더로 전달하고 정확한 same-origin Origin 검증을 함께 통과해야 한다. 누락/위조/타 세션 토큰·미허용/불일치 Origin은 403 FORBIDDEN/CSRF_INVALID. 응답 Cache-Control: no-store.
- A01/A02 초기 로컬 구현: Spring Security HttpSessionCsrfTokenRepository와 기본 XOR 마스킹을 사용한다. FOODORDER_CSRF_LOCAL은 인증 정보가 아닌 CSRF 사전 상태만 저장하는 세션 쿠키(HttpOnly, SameSite=Strict, Path=/api/auth, Domain 미설정, 30분 유휴 만료). HTTP 로컬에서만 Secure=false; 배포 전 HTTPS 및 Secure=true 필수. 127.0.0.1의 5173/8080/8081을 허용하고 요청 대상과 Origin 전체가 일치해야 한다. 임의 Forwarded 헤더를 신뢰하지 않는다. Postman은 A01에서 받은 동일 쿠키·토큰과 직접 실행 주소 Origin을 사용한다. 로그인 성공 후 CSRF 세션을 무효화하므로 다음 인증 POST 전에 A01을 다시 호출한다. 갱신은 인증 정보와 분리된 CSRF 세션을 유지하여 중복 bootstrap/다중 탭 경합을 줄인다. CSRF 유휴 만료 시 A01을 다시 호출한다. 로그아웃 성공 시 CSRF 세션을 무효화한다. 실제 브라우저 쿠키 검증은 후속 단계.
- 회원가입은 입력 JSON의 email/password/nickname 문자열만 허용하며 다른 필드·중복 JSON 키·숫자 등의 자동 문자열 변환은 400으로 차단한다. 비밀번호는 잘라내거나 정규화하지 않고 Argon2id 해시만 저장한다. 가입 성공 시 세션/JWT를 자동 생성하지 않는다.
- 새로고침에서 갱신 시도 1회로 보호 화면 진입을 판단. 다수 401로 인한 refresh 호출은 클라이언트에서 합치고 서버 회전 경합을 제어한다. 갱신 실패 시 재로그인. 주문/결제 변경 요청은 자동 반복하지 않고 동일 키/기존 상태를 확인한다.
- 보호 요청마다 JWT 세션 식별자 및 세션 활성·만료·폐기 상태를 검사하여 기존 Access도 즉시 차단한다(ADR-08). 계정 비활성 시 유효한 토큰도 차단. 폐기된 세션 Access는 401 SESSION_REVOKED, 비활성 계정은 403 ACCOUNT_INACTIVE. 서명·클레임 오류 401 TOKEN_INVALID, 만료 401 TOKEN_EXPIRED. 로그인 잘못된 자격증명 및 비활성 계정은 동일한 401 LOGIN_FAILED로 처리하여 계정 존재를 노출하지 않는다.
- 2026-12-26 확정: HS256(환경별 최소 32B 랜덤 키), Access 15분, issuer/audience/sub/sid/iat/exp/jti 검증. Refresh 32B 랜덤 Base64url, DB SHA-256 digest, 로컬 쿠키 FOODORDER_REFRESH_LOCAL(HttpOnly, Strict, Path=/api/auth, Domain 없음), HTTPS Secure 필수, 로컬 HTTP 예외. 잔여 절대 7일 이내 Max-Age. 갱신 시 사용 토큰 재사용은 세션 전체 폐기, 다중 탭 single-flight 조정 및 재로그인 복구. A04 갱신 자동 테스트 PASS(2026-12-26); A05 자동 검증 PASS(2026-12-26), 브라우저 조정은 후속.
- A04는 Authorization 없이 Refresh 쿠키 하나와 CSRF/Origin 헤더만 보내며 본문은 금지(400). 보호 API에 사용하던 만료 Bearer를 갱신 요청에 추가하지 않는다. 성공 시 동일 sid, 새 JWT/Refresh, 절대 만료 유지. 미등록/형식 오류/중복/누락 쿠키 401 TOKEN_INVALID, 만료 401 REFRESH_EXPIRED, 폐기/재사용 401 SESSION_REVOKED, 비활성 403 ACCOUNT_INACTIVE. 재사용 또는 비활성 확인 시 해당 세션과 현재 토큰 폐기를 커밋하고 실패 응답한다. 인증 갱신 실패 시 만료 쿠키를 반환하되 CSRF/Origin 실패 및 본문 오류는 세션/쿠키를 변경하지 않는다. 네트워크/DB 장애에 대해 갱신 자동 재전송하지 않는다.
- A05 상세(2026-12-26 사용자 승인): Refresh 쿠키 또는 유효한 Access JWT(이미 서명·만료·DB 활성 검증)를 사용한다. 둘 다 제공되면 동일 sid인지 검증. CSRF/Origin은 모두 필수이며 본문 금지(400). 쿠키가 만료/폐기된 세션을 식별하거나 인증 정보가 없으면 성공 204(서버 데이터 변경 없음), 위조/누락이 아닌 잘못된 쿠키/중복 쿠키/세션 불일치는 401 TOKEN_INVALID. 이미 소비된 알려진 쿠키도 해당 세션 종료에만 사용 가능(갱신 불가). 만료/폐기된 Bearer를 보내면 일반 인증 오류, 쿠키로 종료할 때는 Bearer 생략. 성공 시 해당 활성 세션 및 현재 Refresh를 LOGOUT으로 폐기하고 쿠키 Max-Age=0, CSRF 세션 무효화, 클라이언트 Access 메모리 제거. 실패 시 다른 세션·쿠키·CSRF 상태 변경 없음. 다른 로그인 세션은 유지. 갱신과 동일한 세션 행 잠금을 사용한다.

- A07 상세(2026-12-26 사용자 승인): CUSTOMER만 nickname 문자열을 수정한다(2~30 Unicode 코드 포인트, 공백만 불가, 잘못된 Unicode/NUL 금지, 가입과 동일 규칙, 기존 문자열을 임의 정규화하지 않음). JSON 단일 필드만 허용하며 ID는 검증한 JWT sub에서 결정한다. OWNER/ADMIN은 A06 조회만 허용. 현재 사용자/역할/활성 상태 재검사, 동일 닉네임 재요청은 변경 없는 정상 200, JPA 낙관적 버전 충돌 409 VERSION_CONFLICT. A07은 Authorization Bearer 전용으로 쿠키/CSRF 세션을 인증으로 인정하지 않으므로 정확한 PATCH 경로에 한해 CSRF 검사 예외를 두며 쿠키 인증 POST(A02~A05)의 CSRF/Origin 보호는 유지한다.


## 5. API 상세 — 고객 주소 / 음식점 공개 탐색

| ID | 메서드 / 경로 | 권한 | 요청 | 성공 | 검사 및 실패 |
|---|---|---|---|---|---|
| A08 | GET /addresses/search | C | q,page,size(업체에 맞춰 조정) | 200 Page(AddressCandidate) | 길이, 빈 결과 정상, 외부 장애 502/503, 쿼터 제한 |
| A09 | GET /addresses | C | 없음 | 200 Address[] | 본인·미삭제 주소 |
| A10 | POST /addresses | C | candidateRef,detailAddress | 201 Address | 선택 결과 검증, 상세주소 형식, 실제 제공사 후보 확인 |
| A11 | PATCH /addresses/{addressId} | C | candidateRef(기본주소 변경 시),detailAddress(선택 수정) | 200 Address | 본인·미삭제, 변경 입력 필수, 주소 재검증 |
| A12 | DELETE /addresses/{addressId} | C | 없음 | 204 | 본인, 논리 삭제, 과거 스냅샷 보존 |
| A13 | GET /categories | G/U (공개) | 없음 | 200 Category[] | 활성 분류/표시 순서 |
| A14 | GET /restaurants | G/U (공개) | q?,categoryId?,sort?,page?,size? | 200 Page(RestaurantSummary) | 음식점/활성 메뉴명 부분 검색, 중복 제거, 활성/허용 공개 조건 |
| A15 | GET /restaurants/{restaurantId} | G/U (공개) | 없음 | 200 RestaurantDetail | 공개 활성 음식점, 404 비활성/없음 |
| A16 | GET /restaurants/{restaurantId}/menus | G/U (공개) | page?,size? | 200 Page(Menu) | 활성 음식점의 활성 메뉴, 품절은 표시 |
| A17 | GET /restaurants/{restaurantId}/reviews | G/U (공개) | page?,size? | 200 Page(PublicReview) | 활성 음식점, 숨김/삭제 제외, 최신순/ID 보조 |

연결: ADDR-01, REST-01~02, MENU-01, REV-02; UF-04, UF-06. 고객 ID, 상세 주소, 관리자 연락 정보 등 공개 범위 밖 데이터 미반환.

주소 후보 candidateRef는 업체 계약을 확인해 서버에서 후보를 검증할 수 있는 단기 참조 값을 발급하거나 재조회하는 방식으로 설계한다(임의 입력 baseAddress를 권위 있는 외부 조회 결과로 신뢰하지 않음). 실제 주소 API 업체·필드·쿼터·사용 조건은 미확정일 수 있으며 local/test 가상 주소만 사용.

음식점 sort 권고: NAME_ASC(기본), RATING_DESC, PRICE_ASC. 동률은 id ASC, 평점/대표가격 없는 경우 뒤. 대표가격은 판매 가능한 활성 메뉴의 최소 단가, 없으면 null. 검색어 q 기본 최대 100자 제안. 메뉴명 일치 음식점은 중복 없이 반환. 음식점 겸용 취급/미배정으로 신규 주문 제한인 경우 공개 여부와 주문 가능 여부를 구분한다. 공개 목록·평균·리뷰 수는 동일 공개 대상 규칙을 사용한다.

## 6. API 상세 — 장바구니 및 주문

| ID | 메서드 / 경로 | 권한 | 요청 | 성공 | 검사 및 실패 |
|---|---|---|---|---|---|
| A18 | GET /cart | C | 없음 | 200 Cart | 본인 카트, 없으면 빈 표현; 조회로 거래 생성하지 않음 |
| A19 | POST /cart/items | C | menuId,quantity,expectedVersion (빈 카트 예외 아래),replaceRestaurant=false | 200 Cart | 활성·판매·수량, 동일 메뉴 합산, 타 가게 409. 확인 true면 원자적 교체 |
| A20 | PATCH /cart/items/{itemId} | C | quantity,expectedVersion | 200 Cart | 본인, 현재 버전·판매 가능, 수량 검증 |
| A21 | DELETE /cart/items/{itemId} | C | expectedVersion query | 200 Cart | 본인·버전; 품절/비활성도 삭제 가능 |
| A22 | DELETE /cart/items | C | expectedVersion query | 200 Cart | 전체 항목 삭제 및 빈 카트; 버전 검증 |
| A23 | POST /orders/preview | C | addressId,cartVersion | 200 OrderPreview | 본인/유효 주소·장바구니, 모든 품절/수량/최소금액/총액 상한/활성 배정 OWNER 최신 검사; 주문·결제 생성 없음 |
| A24 | POST /orders | C | addressId,cartVersion,previewToken + Idempotency-Key | 201 OrderDetail(최초), 200 기존 주문 | 같은 키 동일 요청, 카트·주소·메뉴·금액 재검증; 충돌/변동/최소금액 미달/총액 초과/주문 불가 409 |
| A25 | GET /orders | C | status?,page?,size? | 200 Page(OrderSummary) | 본인 주문만, 최신순 |
| A26 | GET /orders/{orderId} | C | 없음 | 200 OrderDetail | 본인, 스냅샷/현재 주문·결제 상태, 리뷰 가능 여부 |
| A27 | POST /orders/{orderId}/cancel | C | expectedVersion,reason? + Idempotency-Key | 200 또는 202 OrderDetail | 본인 PENDING, 현재 상태 및 승인/취소 의사 검사, 접수 경합 409; §8 |

연결: CART-01, ORD-01~02, ADDR-01, PAY-02, ADR-06, UF-05~07, UF-10~11.

### 6.1 장바구니 교체/동시성

- GET /cart에 카트 행이 없다면 id:null, version:"0", restaurant:null, items:[]의 빈 표현을 반환한다. 최초 추가에서 expectedVersion "0"을 적용하며 생성 및 동시 요청은 users별 carts 유일성과 트랜잭션으로 보호한다.
- 타 음식점 요청시 replaceRestaurant=false 또는 생략은 409 CART_RESTAURANT_CONFLICT. 사용자 확인 후 같은 최신 버전으로 replaceRestaurant=true를 보내면 서버가 기존 항목 삭제·음식점 변경·신규 항목 추가를 한 TX로 수행한다. 반드시 소유·유효 수량·판매 가능 상태를 재검증하고, 실패하면 기존 카트 유지.
- Cart 응답에서 현재 예상 subtotalAmount, deliveryFee, minimumOrderAmount, estimatedTotal, meetsMinimum, canCheckout, unavailableItems를 반환한다. AP-D03 확정: meetsMinimum은 subtotalAmount >= minimumOrderAmount로 판정하며 배달비는 이 비교에 포함하지 않는다. estimatedTotal = subtotalAmount + deliveryFee이다. 카트에는 품절된 기존 항목이 남을 수 있어 표시하되 주문을 차단하고 삭제 가능. 최소금액 미달 또는 총액 100만원 초과인 카트도 기존 항목 삭제·수정 가능하며 canCheckout=false. 카트 30종 초과는 409 CART_ITEM_LIMIT_EXCEEDED, 메뉴별 합산 수량 30 초과는 400 INVALID_QUANTITY.
- 모든 변경은 상위 cart.version을 갱신하고, 이전 버전과 충돌하면 409 VERSION_CONFLICT. 최신 카트 다시 조회 후 사용자 확인. 다른 작업의 결과로 카트가 이미 비어 있는 동시 삭제는 정책에 따라 최신 상태를 반환하거나 충돌로 안내한다.

### 6.2 주문 미리보기와 확정 금액

AP-D03 확정: 상품 합계(subtotalAmount)는 메뉴 단가×수량의 합이며 최소 주문금액은 상품 합계만으로 비교한다. 배달비를 더해 최소금액을 충족시키는 것은 허용되지 않는다. 총액은 상품 합계+배달비이며 100만원 이하. 미배정/비활성 OWNER 음식점 신규 주문 차단(409 RESTAURANT_NOT_ORDERABLE, canCheckout=false), 총액 초과는 409 ORDER_AMOUNT_LIMIT_EXCEEDED. 예: 상품 14,000원, 배달비 2,000원, 최소금액 15,000원인 경우 총액 16,000원이더라도 주문 생성은 거절한다.

예시 POST /api/orders/preview 요청:

```json
{"addressId":"31","cartVersion":"7"}
```

정상 응답 예시(가상 메뉴 8,000원 × 2, 배달비 2,000원, 최소금액 15,000원):

```json
{
  "data": {
    "cartVersion":"7",
    "restaurantId":"11",
    "addressId":"31",
    "subtotalAmount":16000,
    "deliveryFee":2000,
    "minimumOrderAmount":15000,
    "totalAmount":18000,
    "meetsMinimum":true,
    "canCreateOrder":true,
    "previewToken":"<서버 발급 임시 확인 참조>",
    "previewExpiresAt":"2026-12-24T05:00:00Z"
  },
  "requestId":"example-trace-id"
}
```

previewToken은 A23 성공 시 필수 발급하는 서버 서명 확인 참조이며 유효기간은 발급 후 5분(ADR-09). A24 필수 입력이다. 고객/카트/버전/주소(내용 또는 변경 버전)/메뉴 단가·수량/음식점 배달비·최소금액/예상 합계와 만료 정보에 연결. 서명키 관리 및 구체 형식은 구현 전 검증한다. 개인정보 원문은 토큰에 포함시키지 않는다. 토큰이 없어도 DB 권한 확인을 우회할 수 없다.

POST /api/orders 는 Idempotency-Key와 previewToken을 함께 받고(신규 생성의 경우 누락/위조/만료 시 400, 기존 동일 키 재전송은 소유권·해시 확인 후 기존 결과 조회), 독립적으로 최신 데이터·금액·소유권을 검증한다. 미리보기 이후 단가/배달비/최소금액·주소·항목이 바뀌면 409 PRICE_CHANGED 또는 VERSION_CONFLICT로 다시 검토하도록 한다. 최소금액 위반은 409 MINIMUM_ORDER_NOT_MET이며 주문 생성 없음. 생성 시 주문·메뉴·주소·음식점 이름·배달비·최소금액 스냅샷, 상태 이력, PENDING + READY 결제행 생성. 실제 금액은 서버 계산값만 저장. 발생한 응답 유실은 같은 키로 조회/재응답되도록 계약하며 다른 키의 동일 카트·버전 중복 미종료 주문도 ERD 정책에 따라 차단한다.

## 7. API 상세 — 외부 테스트 결제

아래 경로는 **우리 서비스의 내부 API**이며 외부 PG 업체의 주소/메서드/SDK 인자와 동일하다는 의미가 아니다. 업체 선정·공식 계약 검증 이후 어댑터 세부 스키마를 잠근다.

| ID | 메서드 / 경로 | 권한 | 요청 | 성공 | 검사 및 실패 |
|---|---|---|---|---|---|
| A28 | POST /orders/{orderId}/payment/start | C | Idempotency-Key, expectedVersion | 200 PaymentStart 또는 202 PaymentStatus | 본인 PENDING, 종료 의사 없음, 유효 미승인 주문, 동일 준비/시도 조회; 확인 전 새 승인 금지 |
| A29 | POST /orders/{orderId}/payment/confirm | C | providerRef, providerOrderRef, reportedAmount? + Idempotency-Key | 200 또는 202 PaymentStatus | 본인 주문·PG 참조·서버 금액/상태, 실제 승인 API 검증 및 DB 반영; 422 명시 실패, 409 충돌 |
| A30 | GET /orders/{orderId}/payment | C | 없음 | 200 PaymentStatus | 본인, DB의 확인된 최신 상태 또는 확인 중, 실제 외부 조회 자동 난사 금지 |
| A31 | POST /orders/{orderId}/payment/reconcile | C | Idempotency-Key | 200 또는 202 PaymentStatus | 본인, 확인 필요 상태만 외부 조회/내부 보정 유도; 동시 요청·쿼터 제한 |
| S01 | 내부 PG 승인 서비스 (HTTP 공개 경로 없음) | S | 주문·거래 참조, 서버 가격, 서버 시도 ID | 내부 확인 결과 | 외부 TEST 환경, 금액/주문/거래·중복 확인 |
| S02 | 내부 PG 조회·취소 서비스 (HTTP 공개 경로 없음) | S | 거래/주문 참조, 승인 취소 금액, 작업 ID | 내부 확인 결과 | 실제 PG 상태 조회, 허용된 종료/승인 취소 의사, 확인 전 재호출 금지 |

연결: PAY-01~02, ORD-01~02, UF-08~09, UF-11. 외부 웹훅/콜백 HTTP 경로가 필요하다면 제공자 인증 방식, 재전송 ID, 이벤트 검증·중복 제거, replay 방어를 검토하여 [후속 연동 부록]에 추가한다. 공개적으로 임의 환불시킬 수 있는 HTTP 취소 API는 제공하지 않는다.

### 7.1 결제 단계

```mermaid
sequenceDiagram
    actor C as 고객
    participant F as React
    participant B as Backend
    participant D as PostgreSQL
    participant P as 외부 테스트 PG
    C->>F: 결제 시작
    F->>B: POST payment/start + 키
    B->>D: 본인 주문 및 기존 시도 상태 검증
    B-->>F: 서버 금액과 테스트 준비 정보
    F->>P: 업체 계약에 따른 테스트 결제 UI
    P-->>F: 결과 참조 또는 사용자 중단
    F->>B: POST payment/confirm + 키
    B->>D: 승인 시도 및 참조 커밋
    B->>P: 서버 TEST 승인 호출
    alt 외부 검증 및 DB 반영 완료
      P-->>B: 확인 결과
      B->>D: APPROVED 및 이력 반영
      B-->>F: 200 APPROVED
    else 명시 거절
      B->>D: FAILED
      B-->>F: 422 PG_DECLINED
    else 불명확 / DB 저장 실패
      B-->>F: 202 확인 중 (응답 가능 시)
      F->>B: GET payment 또는 허용 reconcile
      B->>P: 필요 시 거래 조회
      B->>D: 결과 확인·보정
    end
```

DB 반영 실패나 응답 유실은 항상 정상적으로 202를 반환할 수 있다는 보장이 없다. 응답 실패 자체로 새 결제 승인 버튼을 활성화하지 말고 기존 주문 및 시도 상태를 확인한다. 외부 성공 참조가 아직 없다면 주문번호 등으로 복구 가능한지 업체 선정 전에 확인한다. 시도 영속화 이후 네트워크 호출은 DB 트랜잭션과 별개이다.

### 7.2 결제 응답 및 보안

```json
{
  "data": {
    "orderId":"900",
    "orderNumber":"TEST-ORDER-900",
    "paymentStatus":"UNKNOWN",
    "orderStatus":"PENDING",
    "expectedAmount":18000,
    "approvedAmount":null,
    "canceledAmount":0,
    "processingCode":"APPROVAL_UNKNOWN",
    "retryAllowed":false,
    "reconcileAllowed":true
  },
  "requestId":"example-trace-id"
}
```

200/202의 상태를 반드시 확인한다. 실제 승인 성공은 PG 확인 및 DB 저장까지 완료된 APPROVED에서만 표현. 승인 이후 결제 금액과 주문 금액 불일치 시 성공으로 표시하지 않고 확인 필요 처리. reportedAmount는 비교용이며 권위 있는 금액이 아니다. providerRef의 실제 형식·반환 방식·비밀 정보 여부와 제공자 주문번호 필드 길이는 계약 후 확정. PG 테스트 클라이언트 값 외 서버용 secret은 노출하지 않는다. PaymentStart에 포함될 launchData의 하위 필드는 제공업체 선정 후 별도 스키마로 고정(개발 임의 추측 금지).

### 7.3 멱등과 PG 재시도

- 승인 호출 전에 영속적인 결제 시도/거래 참조 및 내부 요청키를 확보. 동일 클라이언트 키를 재전송하면 기존 상태 반환.
- 키가 달라도 PENDING 주문의 결제 집약 상태에서 신규 승인/취소 작업 선점을 검사하고 APPROVING/UNKNOWN 등의 요청을 중복 실행하지 않는다.
- 외부 업체가 멱등키를 지원하면 계약에 맞게 같은 요청에 일관된 external key를 사용. 지원하지 않으면 안전한 조회 가능성/재시도 불가 경계를 확정.
- 명시적 실패 뒤에만 기존 승인 없음·주문 유효성 확인 후 재시도 허용. 결과 불명확을 실패로 간주하지 않는다.
- POST reconcile은 승인 재호출이 아니라 조회/보정 요청이며 최신 상태가 확정되어 있으면 조회된 상태를 반환. 미확정 승인/취소의 반복 호출 제한, 보정 주기·만료 및 자동 복구는 제공업체 조건 검증 후 테스트.
- 별도의 외부 테스트와 Mock 기반 자동 테스트를 구분. SIMULATED 승인은 실제 TEST 거래 승인 증빙으로 보지 않는다.

## 8. API 상세 — 취소/거절 및 주문 상태 제약

| 현재 주문 | 실행자/요구 | 다음 상태 | 필요한 결제 상태 및 처리 |
|---|---|---|---|
| PENDING | C 본인 취소 | CANCELED 또는 종료 의사 기록 후 처리 | READY/FAILED면 승인 없음을 확인, APPROVED면 승인 취소 요청, APPROVING/UNKNOWN 조회 우선 |
| PENDING | 배정 O 접수 | ACCEPTED | APPROVED, 종료 의사 없음, 현재 버전 일치 |
| PENDING | 배정 O 거절 | REJECTED | APPROVED, 종료 의사 및 이력 영속화, 승인 취소 연계 |
| ACCEPTED | 배정 O 조리 | PREPARING | 허용 상태, 승인 완료 |
| PREPARING | 배정 O 배송 | DELIVERING | 허용 상태, 가상 배송 |
| DELIVERING | 배정 O 완료 | COMPLETED | 허용 상태 |
| COMPLETED/CANCELED/REJECTED | 일반 전이 | 불가 | 409, 임의 변경 금지 |

고객 취소 A27과 OWNER 거절 A35의 응답은 OrderDetail이다. 주문 종료와 결제 상태를 구분한다. 취소 의사가 저장된 경우 OWNER 접수 차단. 결제 취소가 불명확함을 확인하면 202, 취소가 명시 실패로 확인되면 주문 종료 상태 및 CANCEL_FAILED를 반환하여 미처리 거래를 명확히 표시한다. 승인 거래가 없는 고객 취소의 경우 paymentStatus READY/FAILED 등을 승인 취소 완료 CANCELED로 과장하지 않는다. 접수와 취소 경합은 한 유효한 전이만 커밋; 결제 취소는 종료 의사가 확정된 경로에서만 실행.

## 9. API 상세 — OWNER (한 음식점 배정)

| ID | 메서드 / 경로 | 권한 | 요청 | 성공 | 검사 및 실패 |
|---|---|---|---|---|---|
| A32 | GET /owner/restaurant | O | 없음 | 200 OwnerRestaurant | 인증 OWNER의 단일 배정 확인, 403 미배정 |
| A33 | GET /owner/orders | O | status?,page?,size? | 200 Page(OrderSummary) | 배정 음식점만, 미승인 신규 주문은 처리 목록 제외; 허용 거래 이력 |
| A34 | GET /owner/orders/{orderId} | O | 없음 | 200 OwnerOrderDetail | 배정 주문의 허용 내역만, 타 음식점 404 |
| A35 | POST /owner/orders/{orderId}/reject | O | expectedVersion,reason + Idempotency-Key | 200/202 OrderDetail | PENDING+APPROVED, 종료 의사/동시 경합, §8 |
| A36 | PATCH /owner/orders/{orderId}/status | O | expectedVersion,targetStatus | 200 OrderDetail | ACCEPTED/PREPARING/DELIVERING/COMPLETED 허용 전이만, 거절은 A35, 409 전이 위반 |
| A37 | GET /owner/menus | O | isActive?,isSoldOut?,page?,size? | 200 Page(Menu) | 배정 음식점 메뉴만, 비활성 관리 목록 가능 |
| A38 | POST /owner/menus | O | name,price,description?,imageUrl? | 201 Menu | OWNER 배정, 가격/필수값, 서버가 restaurantId 결정 |
| A39 | PATCH /owner/menus/{menuId} | O | expectedVersion,name?,price?,description?,imageUrl? | 200 Menu | 적어도 하나 허용 필드 변경, 소속/값/버전 검사 |
| A40 | PATCH /owner/menus/{menuId}/availability | O | expectedVersion,isSoldOut?,isActive? | 200 Menu | 상태 필드 하나 이상, 비활성 해제/판매 가능 조건 정책 확인 |
| A41 | PATCH /owner/restaurant/order-policy | O | expectedVersion,deliveryFee,minimumOrderAmount | 200 OwnerRestaurant | 배정 하나, 두 비음수 금액, 현재 버전 및 허용 범위. 주문 스냅샷 불변 |
| A56 | GET /owner/menus/{menuId} | O | 없음 | 200 Menu | 단일 배정 음식점 메뉴만(비활성 포함); 타 음식점/없음 404, 미배정 403 |

연결: OWN-01~02, ADR-02/04/06, UF-11~13. OWNER 요청에서 restaurantId를 받아 다른 음식점을 선택하게 하지 않는다. 관리자용 변경 이력은 유효 작업과 같은 TX로 기록한다. 배달비·최소 주문금액은 실제 결제액이 아닌 학습용 정책이며 신규 카트/주문 검토에 반영한다.

PATCH /owner/restaurant/order-policy 요청:

```json
{"expectedVersion":"3","deliveryFee":2000,"minimumOrderAmount":15000}
```

OWNER가 설정하기 전에 생성된 주문에는 기존 snapshot 값이 유지된다. 접수·조리·가상 배송·완료는 상태 전이 전후 DB와 이력이 동일하게 반영되어야 한다. 거절 사유는 1~500자 필수 권고; 고객에 표시할 때 필요한 내용만 노출하고 민감 내부 PG 오류를 포함하지 않는다.


## 10. API 상세 — 리뷰

| ID | 메서드 / 경로 | 권한 | 요청 | 성공 | 검사 및 실패 |
|---|---|---|---|---|---|
| A42 | POST /orders/{orderId}/review | C | rating 필수, content? 선택 | 201 MyReview | 본인 COMPLETED, 별점 1~5 정수 필수, 본문 선택, 주문당 평생 하나(DB UQ), 409 중복 |
| A43 | GET /reviews/me | C | page?,size? | 200 Page(MyReview) | 본인 리뷰, 삭제 제외 권고·숨김 표시 |
| A44 | PATCH /reviews/{reviewId} | C | rating?,content? | 200 MyReview | 본인·미삭제, 한 필드 이상, 숨김 상태 유지; 타인 404 |
| A45 | DELETE /reviews/{reviewId} | C | 없음 | 204 | 본인·미삭제, 논리 삭제; order_id UQ 보존 |
| A57 | GET /reviews/{reviewId} | C | 없음 | 200 MyReview | 본인 미삭제 리뷰만, 숨김 표시, 타인/삭제/없음 404 |

AP-D04 확정: 작성 시 rating은 필수이며 content는 생략 또는 null 가능. 공백만 있는 본문은 본문 없음으로 정규화하는 구현안(최대 길이 검증 별도). 수정 시 rating 또는 content 중 하나 이상을 전달하며 content:null은 본문 제거를 의미한다. rating:null은 허용하지 않는다. 공개 리뷰는 A17. 삭제 후 작성 A42는 409 REVIEW_ALREADY_EXISTS; 숨김 중 본인 수정 가능, 숨김 해제는 ADMIN 권한으로만 처리(ADR-10). 삭제/숨김은 공개 목록·리뷰 수·평균에서 함께 제외. MyReview는 사용자에게 숨김 상태를 표기하되 관리자 내부 사유의 노출 범위는 UI/API에서 결정한다.

## 11. API 상세 — ADMIN

| ID | 메서드 / 경로 | 권한 | 요청 | 성공 | 검사 및 실패 |
|---|---|---|---|---|---|
| A46 | GET /admin/dashboard | A | 없음 | 200 AdminDashboard | 기본 집계, 활성/공개 구분, 실제 매출로 표시하지 않음 |
| A47 | GET /admin/users | A | role?,isActive?,q?,page?,size? | 200 Page(AdminUser) | 비밀 정보 미반환, 필터 검증 |
| A48 | PATCH /admin/users/{userId}/active | A | isActive,expectedVersion,reason | 200 AdminUser | 대상 상태·권한, 진행 주문/확인 필요 결제 충돌, 자신의 관리자 계정 잠금 차단 권고 |
| A49 | GET /admin/restaurants | A | isActive?,categoryId?,q?,page?,size? | 200 Page(AdminRestaurant) | 활성/비활성 포함, 배정 표시 |
| A50 | PATCH /admin/restaurants/{restaurantId}/active | A | isActive,expectedVersion,reason | 200 AdminRestaurant | 진행 중 거래 충돌·버전 검사, 감사 기록 |
| A51 | GET /admin/orders | A | status?,paymentStatus?,restaurantId?,page?,size? | 200 Page(OrderSummary) | 전체 허용 조회 및 검증된 필터 |
| A52 | GET /admin/orders/{orderId} | A | 없음 | 200 AdminOrderDetail | 주문 및 결제 상태/필요한 비민감 이력만 |
| A53 | GET /admin/payments | A | status?,needsReconciliation?,page?,size? | 200 Page(AdminPaymentSummary) | 확인 필요 결제 등 조회, 전체 PG 원문/키 미노출 |
| A54 | GET /admin/reviews | A | restaurantId?,hidden?,deleted?,page?,size? | 200 Page(AdminReview) | 리뷰 공개/삭제 상태 포함 |
| A55 | PATCH /admin/reviews/{reviewId}/visibility | A | hidden,expectedVersion,reason | 200 AdminReview | ADMIN·미삭제·현재 상태 검사, 숨김/해제 이력, 공개 집계 변경 |

연결: ADM-01, REV-02, UF-16~18. A48/A50/A55는 expectedVersion 및 reason(공백 정규화 후 1~500자, 2026-12-24 사용자 승인) 필수(ADR-10). 민감정보가 포함된 사유는 저장하지 않으며 비민감 사유를 감사 로그 reason_text에 기록한다. 대상 버전 불일치 409, 상태 변경 및 감사 기록을 한 TX에서 저장하며 users/restaurants/reviews version을 증가시킨다. 리뷰 고객 수정·삭제도 version을 증가시킨다. 관리자는 임의 주문 상태/결제 승인/환불 요청 API를 갖지 않는다. OWNER/ADMIN 계정 발급 및 OWNER 배정은 통제된 절차로 수행하여 P0 공개 발급 API를 만들지 않는다. 회원 탈퇴/물리 삭제 또한 범위 밖이다.

## 12. DTO 필드 사전 (내부 API JSON 계약)

표의 ?는 해당 속성이 선택 또는 값 없음(null)일 수 있음을 의미한다. ID/version은 문자열, amount는 정수 원, time은 UTC ISO 문자열. Boolean 및 숫자 검증 엄격 적용. 필드가 요청에 없는 것과 null로 지우는 것을 구분(PATCH에서 nullable description/content/imageUrl 등만 null 허용). 아래 DTO는 명세용 논리 이름이며 실제 OpenAPI component schema로 옮긴다.

| DTO | 필수 출력 필드 및 선택 필드 | 비고 |
|---|---|---|
| CsrfToken | csrfToken:string | 노출 가능한 CSRF 값만, Refresh 원문 없음 |
| AuthResult | accessToken:string,accessTokenExpiresInSeconds:int,user:UserSelf | Refresh는 쿠키 |
| UserSelf | id,email,nickname,role,isActive | 비밀번호·세션 없음 |
| Category | id,name,displayOrder | 활성 공개 |
| AddressCandidate | candidateRef,baseAddress,postalCode? | 업체 계약상 검증 가능한 참조 |
| Address | id,baseAddress,detailAddress?,postalCode? | 본인만 |
| RestaurantSummary | id,name,category:Category,imageUrl?,representativePrice?,ratingAverage?,publicReviewCount,deliveryFee,minimumOrderAmount,orderable | 평균은 유효 리뷰 없으면 null |
| RestaurantDetail | RestaurantSummary + description?,baseAddress? | 공개 리뷰/메뉴 별도 API |
| Menu | id,name,price,description?,imageUrl?,isSoldOut,isActive,version | 고객 공개는 비활성 제외 |
| CartItem | id,menuId,menuName,quantity,unitPrice,lineAmount,available,itemVersion | 단가/합계는 현재 기준 |
| Cart | id?,version,restaurant?,items:CartItem[],subtotalAmount,deliveryFee,minimumOrderAmount,estimatedTotal,meetsMinimum,canCheckout,unavailableItems:string[] | 빈 카트 식별자 null, 금액 0, checkout false |
| OrderPreview | cartVersion,restaurantId,addressId,subtotalAmount,deliveryFee,minimumOrderAmount,totalAmount,meetsMinimum,canCreateOrder,previewToken,previewExpiresAt | 성공 시 모두 필수, 5분 유효; 토큰이 있어도 최신 데이터 재검증 필요 |
| OrderItemSnapshot | menuId,menuName,unitPrice,quantity,lineAmount | 주문 당시 값 |
| AddressSnapshot | postalCode?,baseAddress,detailAddress? | 주문 당시 값 |
| OrderSummary | id,orderNumber,restaurantId,restaurantName,status,paymentStatus,totalAmount,createdAt,version | 공개 필요한 목록 정보만 |
| OrderDetail | OrderSummary + items:OrderItemSnapshot[],subtotalAmount,deliveryFee,minimumOrderAmount,address:AddressSnapshot,completedAt?,terminatedAt?,cancellationRequested,reviewWritable,payment:PaymentStatus | 주문 당시 스냅샷, payment 상태는 최신 |
| PaymentStart | orderId,orderNumber,expectedAmount,paymentStatus,launchData? | launchData 실제 필드 업체 조사 후 확정, 서버 키 금지 |
| PaymentStatus | orderId,orderNumber,orderStatus,paymentStatus,expectedAmount,approvedAmount?,canceledAmount,processingCode?,retryAllowed,reconcileAllowed | 고객에 민감 PG 참조/오류 원문 미반환 |
| OwnerRestaurant | RestaurantDetail + isActive,version | 단일 배정, 현재 설정 |
| OwnerOrderDetail | OrderDetail 중 허용 주문 필드 + statusHistory | 필요한 가상 배송 주소만, 고객 이메일/결제 민감값 없음, reviewWritable 불필요 |
| PublicReview | id,authorDisplayName,rating,content?,createdAt,updatedAt | 내부 주문/고객/숨김 정보 없음 |
| MyReview | id,orderId,restaurantId,rating,content?,isHidden,createdAt,updatedAt | 삭제 제외 |
| AdminDashboard | userCount,activeUserCount,restaurantCount,activeRestaurantCount,orderCount,reviewCount,publicReviewCount,needsReconciliationCount | 삭제 리뷰 포함 전체 reviewCount 정의 표시, 실제 매출 아님 |
| AdminUser | UserSelf + createdAt,updatedAt,version | 해시/토큰 금지 |
| AdminRestaurant | RestaurantDetail + ownerId?,isActive,version | 현재 설정 및 배정 |
| StatusHistory | fromStatus?,toStatus,changedAt,reasonCode? | 내부 개인정보/민감 사유 제거 |
| AdminOrderDetail | OrderSummary + items,subtotalAmount,deliveryFee,minimumOrderAmount,payment,statusHistory | 최소 업무 값, 고객 세부 주소/개인정보 기본 제외 |
| AdminPaymentSummary | orderId,orderNumber,paymentStatus,environment,expectedAmount,approvedAmount?,canceledAmount,needsReconciliation,updatedAt | 비민감 추적 참조만 필요 시 추가 |
| AdminReview | id,orderId,restaurantId,rating,content?,isHidden,deletedAt?,hiddenAt?,createdAt,updatedAt,version | 비밀번호·토큰·개인정보 원문 제외 |

OwnerOrderDetail/AdminOrderDetail에 필요한 StatusHistory 배열은 현재 주문 소속 검증 후 조회. category/restaurant/menu/order/review 등의 DTO 필드 일부는 기능별 response projection으로 최소화한다. ID가 같은 의미인 경우 동일 타입/이름을 유지하고 nullable 속성은 OpenAPI에서 명시한다.

## 13. 요청/응답 예시 — 정상 주문·권한 오류

POST /api/orders (Authorization 헤더 및 Idempotency-Key 포함, 모두 가상):

```json
{"addressId":"31","cartVersion":"7","previewToken":"<서버 미리보기 참조>"}
```

201 응답의 주요 주문 데이터 발췌(전체 필드는 OrderDetail 계약):

```json
{
  "data": {
    "id":"900",
    "orderNumber":"TEST-ORDER-900",
    "status":"PENDING",
    "paymentStatus":"READY",
    "subtotalAmount":16000,
    "deliveryFee":2000,
    "minimumOrderAmount":15000,
    "totalAmount":18000,
    "version":"0"
  },
  "requestId":"example-trace-id"
}
```

최소 주문금액 미충족 시:

```json
{
  "error":{
    "code":"CONFLICT",
    "reason":"MINIMUM_ORDER_NOT_MET",
    "message":"음식점의 최소 주문금액을 확인해 주세요."
  },
  "requestId":"example-trace-id"
}
```

타 CUSTOMER가 /api/orders/900 직접 조회 시 404 RESOURCE_NOT_FOUND; CUSTOMER가 /api/owner/orders 또는 /api/admin/orders 호출 시 403 ROLE_NOT_ALLOWED. UI 경로 숨김과 별개로 서버 차단. 관리자 비활성화 및 OWNER 상태 변경은 이후의 실제 접근·요청에서 최신 활성/배정/상태를 검증한다.

## 14. 통합 사용자 흐름 및 API 추적

| 흐름 | API ID | 검증 시나리오 |
|---|---|---|
| 가입/인증/권한/복구 | A01~A07 | 가입·로그인·갱신·폐기·타 역할/타 ID 차단 |
| 공개 탐색 및 주소 | A08~A17 | 외부 주소 후보·본인 저장, 활성 목록/메뉴/리뷰 |
| 카트/주문 준비 | A18~A24 | 교체 확인, 품절/값/최소금액/배달비, 서버 계산, 중복 생성 |
| 주문 조회·고객 취소 | A25~A27 | 본인, 접수 전, 동시 경합, 승인 취소 연계 |
| 외부 테스트 PG | A28~A31, S01~S02 | 승인/거절/중복/응답 유실/보정/취소 조회 |
| OWNER | A32~A41, A56 | 배정 1:1, 접수~완료/거절, 메뉴 품절/비활성, 가격 설정 |
| 리뷰 | A42~A45, A57, A17 | 본인 완료 주문, 평생 한 건/숨김/삭제/평점 |
| ADMIN | A46~A55 | 기본 집계·회원/음식점 상태·조회·숨김/해제 및 임의 결제 금지 |

| 테스트 ID | 대표 요청/충돌 | 기대 결과 |
|---|---|---|
| API-T01 | 가입 role ADMIN, 중복 이메일 | 400 비허용 또는 일반 CUSTOMER 정책에 맞는 처리(본 계약 400), 중복 409 |
| API-T02 | 새로고침/만료 access, 회전/폐기 refresh | 정상 갱신 또는 401, 시스템 상태·원문 미반환 |
| API-T03 | 타인 주문/주소/OWNER 미배정 음식점 직접 ID | 404 또는 미배정 403, 변경 없음 |
| API-T04 | 카트 잘못된 수량/교체 미확인/버전 충돌 | 400/409, 기존 항목 보존 |
| API-T05 | 최소금액 미달 또는 배달비 변경 후 주문 생성 | 409, 최신 조건 검토, 기존 주문 금액 불변 |
| API-T06 | 가격 변조/preview 위조, 키 중복 | 서버 금액 검증, 400/409 또는 기존 결과 반환 |
| API-T07 | 승인 응답 유실·PG 명시 실패·동시 요청 | 202/422 또는 기존 상태, 외부 중복 승인 금지 |
| API-T08 | 접수 전 취소/OWNER 거절, 취소 응답 유실 | 종료와 PG 상태 구분, 조회 보정 |
| API-T09 | 접수와 취소 동시, 상태 건너뛰기 | 유효 전이 한 건, 409 |
| API-T10 | 미완료/타인/중복/삭제 후 리뷰 | 404/409, 기존 UQ 유지 |
| API-T11 | ADMIN 숨김·해제, OWNER 리뷰 수정 시도 | 권한 및 공개 목록/수/평균 일치 |
| API-T12 | 음식점 비활성/회원 비활성 중 진행 거래 | 제안 정책에 맞게 충돌 차단, 이전 주문 보존 |
| API-T13 | 외부 API 장애, 빈 결과, 서버 실패 | 정상 빈 목록과 오류 구분, 민감 데이터 미노출 |
| API-T14 | 동일 오리진 프록시에서 쿠키 갱신·직접 경로 | AUTH/CSRF/경로 구분 검증 |

실제 TEST_PLAN에서 Postman/API 단위·Spring 통합·DB 동시성·브라우저·실제 TEST 연동 검증을 분리하여 예상/실제 응답 및 증빙을 기록한다.

## 15. P1 및 P2 후보 경계

P1 기능은 채택 후 별도 API 명세로 확장하며 현재 코드/경로를 확정하거나 구현 대상으로 강제하지 않는다.

| 후보 | 경로 후보 / 역할 | 추가 계약 필요 |
|---|---|---|
| OWN-03 일반 음식점 정보 수정/리뷰 조회 | /owner/restaurant, /owner/reviews / O | 수정 허용 범위·숨김 리뷰 조회 여부 |
| ADM-02 상세 통계 | /admin/statistics / A | 기간/단위·시간대·집계 기준 |
| 찜/고급 필터 | /favorites, 음식점 검색 확장 / C·공개 | 본인·중복/조건 규칙 |
| 이미지 업로드 | 별도 승인 업로드 경로 / O 또는 A | 확장자/MIME/크기/저장·URL 검증 |
| 소셜 로그인·알림 | 별도 기능/권한 | 제공자·동의·인증/중복/비용 |
| EXP-01 | 초기 API와 분리된 실험 계약 | 취업 직무 실험의 측정·비용·보안 승인 |

## 16. 후속 확정 및 작업 순서

- AP-D05 확정: 외부 주소/PG 제공자는 실제 연동 전에 공식 조건·키/테스트 환경·승인/조회/취소·쿼터·웹훅을 조사하여 업체를 선정하고 실제 launchData 및 외부 참조/오류 매핑 계약을 추가해야 한다. 제공자별 endpoint/parameter는 이 문서에서 추측하지 않는다.
- ERD 보완: preview 발급/검증, 세션 갱신 및 폐기, PG 클라이언트 멱등키와 내부 시도 ID 관계, 종료 요청의 안전 재전송 및 관리자 상태 버전이 18개 테이블 설계(ADR-09/10 반영)로 보완했다. 실제 마이그레이션 및 동시성 검증 전에는 구현 완료로 표시하지 않는다.
- 2026-12-24 정합성 검토에서 FEATURES/USER_FLOW/ARCHITECTURE/ERD 및 테스트 문서에 최신 승인 정책을 반영했다.
- 다음 UI_DESIGN.md는 고객/OWNER/ADMIN 화면별 요청 API, 정상·오류·빈 결과·로딩·확인 중·권한 UX를 정의한다.
- TEST_PLAN.md에서 API-T01~14, DBT, FEATURES T/E2E 테스트를 구체화하고 실제 API 구현 때 OpenAPI/포스트맨 컬렉션과 비교한다.
- 문서 작성은 서버 구현, JWT/결제 업체 등록 또는 실제 PG 테스트 실행을 뜻하지 않는다. 미확정 제공자·정책 및 실제 JSON schema 검사와 HTTP/인증 테스트는 이후 진행한다.
