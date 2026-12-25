# FoodOrder 기술 실험 및 검증 기록

- 기준: [ARCHITECTURE.md](ARCHITECTURE.md), [TEST_PLAN.md](TEST_PLAN.md), ADR-12
- 실제 실행 결과와 검증하지 않은 항목을 구별한다. 서비스 기능 구현 완료를 의미하지 않는다.

## 2026-12-24 — 초기 환경 구축 및 의존성 보안 개선

### 목적과 구성

Mac mini ARM64에서 초기 FE/BE 및 격리된 Docker DB/통합 웹 실행의 기준선을 확보한다. 초기 런타임 설정 커밋은 frontend b555180, backend 8a8f27a, infra 0618aa8, 설계 docs 2b1bfd8. 작업 브랜치 chore/app-bootstrap, 문서 docs/align-design. 실제 서비스 기능, 시드, 외부 결제·주소 연동은 미구현.

| 구성 | 버전 |
|---|---|
| Node / npm | 24.24.0 / 11.21.3 |
| FE | React 19.2.4, TypeScript 6.0.3, Vite 8.4.6, React Router DOM 7.18.8, Axios 1.23.0, Tailwind 4.3.4, shadcn 4.24.1/Radix Nova |
| BE | Java 21, Spring Boot 4.2.0, Gradle 9.8.2, JUnit 6, Testcontainers |
| 통합 이미지 | postgres:18.7-bookworm, eclipse-temurin:21.0.12_8-jre-noble, caddy:2.10.2-alpine |

### 실행 및 결과

| 검사 | 결과 | 근거 |
|---|---|---|
| FE 설치 및 lockfile, shadcn 구성 | PASS | 실제 파일과 npm ls 확인 |
| FE TypeScript 및 Vite 빌드 | PASS | 사용자 Mac 일반 터미널 및 에이전트 재실행 |
| Gradle Wrapper/BE 빌드 | PASS | 사용자 로컬 실행, 생성 JAR 및 공식 Wrapper SHA-256 일치 확인 |
| 초기 JUnit 및 DB 통합 | PASS | JUnit XML: 3 테스트, 실패/오류/건너뜀 0 |
| npm audit | PASS | 초기 high 3/critical 1; Axios, React Router DOM/RR, Vite 동일 메이저 업데이트 이후 0개; JSON 결과 확인 |
| 개발 및 통합 Compose 설정 검사 | PASS | docker compose config --quiet (예시 환경값) |
| 보안 업데이트 이후 통합 HTTP | PASS (사용자 일반 터미널) | docker compose ps에서 BE/DB healthy, Caddy Up; Web 200, 미구현 API 403 |
| 기존 환경 변경 | 변경 없음 | 로컬 전용 포트 및 프로젝트별 named volume, 시스템/기존 DB 무변경 |

### 한계 및 다음 단계

- fsevents@2.3.3 설치 스크립트 승인 경고는 남아 있으며 선택적 개발 의존성이다. 승인 정책은 변경하지 않았다. 실제 Vite HMR은 NOT_RUN.
- 에이전트 자체의 npm 외부 네트워크 및 Docker Engine/로컬 웹 접속은 제한된다. 사용자 일반 터미널에서 실행한 결과와 에이전트 직접 검증을 구분했다.
- Windows 앱/Compose, DB 재시작 보존, 전체 서비스 보안, 실제 서비스 기능 및 외부 TEST API 연동은 NOT_RUN.
- 다음: ERD의 물리 설계 확정, Flyway 인증 관련 테이블부터 생성, 격리 Testcontainers에서 제약 검증 후 개발 DB에 비파괴 마이그레이션 적용.

## 2026-12-24 — V1 인증 스키마 검증

- 기능 범위: AUTH-01~03 / ERD §4.1~4.3 / ADR-08, ADR-11. 승인된 BIGINT IDENTITY, 이메일 정규화/UQ 및 상세주소 선택 정책을 ERD/API에 기록.
- 브랜치: backend feature/auth-schema (초기화 기준 afcde4f).
- 파일: V1__create_auth_tables.sql (users, refresh_sessions, refresh_tokens), AuthSchemaIntegrationTest.java.
- 검증 명령: Java 21 세션에서 ./gradlew test --tests 'com.foodorder.AuthSchemaIntegrationTest'.
- 결과: 사용자 Mac 일반 터미널 BUILD SUCCESSFUL; 실제 JUnit XML 5 tests, failures 0, errors 0, skipped 0. Flyway V1 적용 로그 확인, 소스와 빌드 리소스 SHA-256 일치.
- 검증 범위: V1 적용 및 3개 테이블, ID 자동 채번/정규 이메일 유일성, 역할/닉네임 제약, 7일 세션 상한, 회전 토큰 유일성/이전 토큰 동일 세션 참조/해시 유일성.
- 기존 개발/통합 DB에는 미적용. 토큰 발행·검증, 인증/인가, 동시 갱신 서비스, 모든 실제 API는 미구현/미검증. 적용된 V1 SQL은 변경하지 않고 후속 변경은 새 마이그레이션으로 추가한다.

## 2026-12-24 — V2 음식점·메뉴·주소 스키마 검증

- 범위: ERD §4.4~4.8, REST-01~02/MENU-01/AUTH-03/OWN-02~03/ADDR-01. 작업 브랜치 backend feature/restaurant-schema, develop 기준 357785e.
- 파일: V2__create_restaurant_tables.sql, RestaurantSchemaIntegrationTest.java. V2의 5개 테이블 44개 컬럼과 ERD 일치, V1 SHA-256 유지 및 V2 빌드 리소스 일치.
- 검증: Mac 일반 터미널 Java 21에서 ./gradlew test, BUILD SUCCESSFUL (11초). 실제 JUnit XML 전체 15개(기존 8개, 신규 7개) 통과, 실패/오류/건너뜀 0개.
- V2 검증: V1/V2 적용 순서 및 8개 테이블, 카테고리 유일/표시 순서, 음식점 필수 카테고리/금액 범위, OWNER 1:1, 주소 상세 선택/FK, 메뉴 가격·상태 및 복합 참조용 유일 제약.
- 기존 개발/통합 DB에 V1/V2 미적용. OWNER 역할·활성 검증, 주소 소유권, 공개 규칙, 메뉴 판매 가능 여부 및 서비스 API는 후속 구현 영역이다.
- 다음: V3 카트/주문 스냅샷, 복합 FK, 중복 제출·진행 주문 유일성 및 상태 제약을 별도 기능 단위로 작성·검증한다.

## 2026-12-24 — V3 장바구니·주문 스키마 검증

- 범위: ERD §4.9~4.13 및 §5.1, ADR-09/11. 브랜치 backend feature/order-schema, docs docs/order-schema. V2 기준 backend 2462478, docs d23bb35.
- 파일: V3__create_cart_and_order_tables.sql, OrderSchemaIntegrationTest.java, RestaurantSchemaIntegrationTest.java(후속 마이그레이션 허용하도록 버전 검사 보완). V3 5개 테이블 추가로 누적 13개/18개. V1/V2 SHA-256 유지, V1~V3 소스 및 빌드 리소스 해시 일치.
- 검증: 사용자 Mac 일반 터미널 Java 21에서 전체 Gradle 테스트 BUILD SUCCESSFUL (13초). JUnit XML 직접 확인: 전체 25개(기존 15개, 신규 10개) 통과, 실패/오류/건너뜀 0개.
- V3 검증: Flyway 적용 순서, 카트 유일성·음식점 혼합 방지·수량, 고객 주소/카트 소유 참조, 주문 금액 산식·최소금액, 요청 키·카트 버전별 진행 주문 부분 유일성, 주문 항목 음식점 일치·행 금액, 스냅샷 유지, 종료 의사·시각 제약, 상태 이력의 행 단위 허용 전이.
- 격리 PostgreSQL 18.7 Testcontainers만 검증. 기존 개발/통합 DB에는 V1~V3 미적용. 실제 서비스 권한, 최신 가격 및 카트 총종류 검증, 주문 상태와 이력의 트랜잭션 일관성, 결제 연동은 후속 구현·검증 대상이다.
- 다음: V4 결제 집약 상태·멱등 요청·호출 이력 3개 테이블.

## 2026-12-24 — V4 결제·멱등성 스키마 검증

- 범위: ERD §4.14/4.15/4.18, PAY-01~02, ADR-09/11. 브랜치 backend feature/payment-schema, docs docs/payment-schema. V3 기준 backend 624f461, docs b3a9d78.
- 파일: V4__create_payment_tables.sql, PaymentSchemaIntegrationTest.java. 3개 테이블(40개 컬럼) 추가로 누적 16개/18개. 사용자 승인: 결제별 STARTED/UNKNOWN APPROVE/CANCEL 부분 유일 인덱스, QUERY 제외.
- 검증: Java 21 직접 컴파일 성공, 사용자 Mac 일반 터미널 전체 Gradle 테스트 BUILD SUCCESSFUL (14초). JUnit XML 직접 확인: 전체 35개(기존 25개, 신규 10개) 통과, 실패/오류/건너뜀 0개. V1~V3 SHA-256 유지, V1~V4 소스와 빌드 리소스 일치.
- V4 검증: Flyway 적용 순서, 주문당 결제 유일성, LIVE 금지, 금액 및 승인/취소 필드, 승인 거래 참조 유일성, 요청 키 범위와 해시, 미확정 변경 시도 중복 차단 및 QUERY 허용, 시도 참조/부모 동일 결제/자기 참조 제한, 연산·결과·금액 제약.
- 격리 PostgreSQL 18.7 Testcontainers만 검증. 기존 개발/통합 DB에는 V1~V4 미적용. 실제 PG 업체 선정·호출, 주문 금액 일치, 승인 상태 전이·경합·복구 서비스, 멱등 응답 처리는 후속 구현 및 검증 대상이다.
- 다음: V5 리뷰 및 관리 변경 감사 로그 2개 테이블.

## 2026-12-24 — V5 리뷰·관리 감사 스키마 및 전체 ERD 검증

- 범위: ERD §4.16/4.17, REV-01~02, ADM-01, ADR-07/10/11. 브랜치 backend feature/review-audit-schema, docs docs/review-audit-schema. V4 기준 backend fe20fc1, docs cd799c6.
- 파일: V5__create_review_and_audit_tables.sql, ReviewAuditSchemaIntegrationTest.java. 2개 테이블(22개 컬럼) 추가. 사용자 승인: ADMIN A48/A50/A55 공백 정규화 후 사유 1~500자 및 감사 로그 reason_text 추가(민감정보 포함 금지, 서비스 검증).
- 검증: Java 21 직접 컴파일 성공, 사용자 Mac 일반 터미널 전체 Gradle 테스트 BUILD SUCCESSFUL (15초). JUnit XML 직접 확인: 전부 43개(기존 35개, 신규 8개) 통과, 실패/오류/건너뜀 0개.
- V5 검증: Flyway 1~5 순서/18개 테이블 존재, 별점과 본문 경계, 삭제 후 리뷰 유일성 유지, 숨김 메타데이터, 수정 시 숨김 유지, 숨김/삭제 제외 조회 조건과 집계, 리뷰 FK/버전, 감사 행위자·대상·JSON 객체·사유 제약.
- 최종 정적 대조: V1~V5 SQL과 ERD에서 테이블 18/18개 및 컬럼 189/189개의 이름·선언 SQL 타입 일치. V1~V4 소스 SHA-256 유지, V1~V5 소스와 빌드 리소스 일치.
- 격리 PostgreSQL 18.7 Testcontainers만 적용·검증. 기존 개발/통합 DB에는 V1~V5 미적용. 리뷰 소유권·완료 주문·관리자 권한, 삭제/숨김 상태 전이, 감사 payload 허용 목록·민감정보 검사·동일 TX 기록, 서비스 API는 후속 검증 대상이다.
- 다음: 승인 후 V5 로컬 커밋, 작업 브랜치 develop 통합 및 비파괴 개발 DB 마이그레이션 적용.

## 2026-12-24 — V1~V5 develop 통합 및 로컬 개발 DB 적용

- backend V5 41f5f26, docs V5 100478f 한국어 로컬 커밋 후 사용자 Mac 일반 터미널에서 작업 브랜치 Push 및 develop PR 병합. GitHub API와 로컬 develop에서 backend 23557bd, docs ac1dc37 확인. main은 backend 61d69c4, docs 90af0a5 유지. frontend/infra 변경 없음.
- 대상: 별도 Compose 프로젝트 foodorder-local, PostgreSQL 18.7, 호스트 127.0.0.1:5433, DB foodorder, 전용 볼륨 foodorder-local_db_data. 기존 Homebrew 5432 및 foodorder-integrated는 적용 대상 아님.
- 실행: 프로젝트 루트의 로컬 전용 sync-schema-develop-mac.sh 및 migrate-local-db-mac.sh. 적용 전 전용 컨테이너/볼륨/포트/이력 확인, 백업 생성, Java 21로 재빌드한 JAR의 migration 리소스 비교 후 프로젝트 Flyway 라이브러리로 migrate 및 validate.
- 사용자 일반 터미널 출력: Flyway version 1~5 성공(t) 5행, 18개 도메인 테이블과 189개 컬럼 검증 성공. 로컬 백업 파일 존재 및 권한 0600 확인. 에이전트 Docker 소켓 접근은 제한되어 DB 직접 재조회는 못 했으며 실제 적용 결과는 사용자 실행 로그에 근거한다.
- 미검증: 통합 DB 적용 및 서비스 API 구현, DB 재시작 보존, Windows, DBeaver 직접 연결. 다음: JPA Entity/Repository 및 인증 기능 구현.

## 2026-12-25 — 인증 영속 계층 (검증 대기)

- 범위: AUTH-01~03, USER-01의 기반 / ERD §4.1~4.3 / ADR-01, ADR-08. 이전 개발 DB 적용 기록은 backend 42a1d89, docs 6e759e2 로컬 커밋(미Push). 작업 브랜치 backend feature/auth-persistence, docs docs/auth-persistence.
- 구현: User/UserRole, RefreshSession/RefreshToken, UserRepository/RefreshSessionRepository/RefreshTokenRepository. Flyway V1 컬럼 매핑, IDENTITY/UUID, User 낙관적 버전, 세션 절대 만료 불변, 토큰 digest 복사 및 이전 토큰 참조 ID, 세션 행 잠금 조회 및 현재 토큰 조회. FK는 명시적 ID로 매핑하여 불필요한 연관 객체 로딩을 피하고 DB 제약 유지.
- 검증: 기존 V1~V5 SQL SHA-256 유지 및 Java 21 직접 컴파일 성공(신규 소스 8개). AuthPersistenceIntegrationTest 6개 작성: 고객·역할/활성 매핑, 낙관적 버전 증가, UUID/절대 만료/잠금 조회, digest/토큰 회전 이력, 폐기 후 현재 토큰 제외. Gradle Wrapper 실행은 에이전트의 ~/.gradle 잠금 파일 쓰기 제한으로 BLOCKED; 일반 Mac 터미널 전체 ./gradlew test 필요(기존 43 + 신규 6 = 예상 49).
- 미구현: 회원가입 입력/이메일 정규화, 해싱 알고리즘 및 비밀번호 정책, 로그인·JWT·CSRF·쿠키·동시 탭 및 재사용 처리, 실제 인증/인가 API. DB 제약·행 잠금 빌딩 블록을 만든 것이므로 실제 동시 회전이나 로그인 보호를 검증했다고 간주하지 않는다. 기존 개발/통합 DB 변경 및 원격 작업 없음.

- 일반 Mac 터미널 재시도: BUILD FAILED (4초), 7개 통합 테스트 클래스 initializationError, BootstrapTest 단위 테스트 1개 통과. JUnit XML 원인: Testcontainers 2.0.5 valid Docker environment 없음, /var/run/docker.sock 대상 소켓 미존재; desktop-linux의 ~/.docker/run/docker.sock 연결도 no such file or directory. 실제 통합 테스트 본문 실행 전 BLOCKED. Docker Desktop 기동 및 엔진 정상 확인 후 재실행 필요. 앱 코드/기존 마이그레이션/DB 변경 없음.

- Docker Desktop 복구 후 사용자 Mac 일반 터미널 재실행 BUILD SUCCESSFUL (26초). JUnit XML 직접 확인: 총 49개(신규 AuthPersistenceIntegrationTest 6개 포함), 실패/오류/건너뜀 0. 통합 테스트 BLOCKED 해소. V1~V5 SHA-256 그대로 유지. 인증 영속 계층 검증 PASS; 실제 인증 API와 경합/권한 테스트는 후속 단계.

## 2026-12-25 — A01·A02 회원가입 및 CSRF 보호 (검증 대기)

- 범위: AUTH-01, A01/A02, T-AUTH-01-01~04, TP-API-A01/A02, ADR-08/11. 사용자 승인: Argon2id, 회원가입 포함 모든 인증 POST의 CSRF 및 Origin 검증. 이전 영속 계층 backend eba74fe/docs a6f4bf0 로컬 커밋.
- 구현: SignupInput/SignupService/PasswordConfig/AuthController, 공통 API 성공·오류 envelope, AuthOriginFilter 및 Spring Security 사전 세션 CSRF(XOR 마스킹), 로컬 HTTP 전용 쿠키 설정. CUSTOMER 강제, 정규화된 이메일의 DB UQ 경합 대응, 비밀번호 원문 미저장/미반환, 기존 미구현 API 차단.
- Argon2id: OWASP 최소 권고 m=19456 KiB, t=2, p=1, salt 16B/hash 32B, BouncyCastle bcprov-jdk18on 1.85.2(Maven Central 확인; 실제 Gradle 해석/다운로드 및 성능 검증 대기). 근거: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html 및 https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html, https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html.
- 테스트: SignupIntegrationTest 10개 작성(실제 CSRF 토큰/세션, 정상 가입/정규화/Argon2id, 중복·동시 가입, 필드 주입 및 입력 제한, Unicode 64자/고유 salt, CSRF 누락/위조/타 세션, Origin 거절/허용 포트, 잘못된 JSON 및 미구현 인증 차단). Java 21 캐시 라이브러리 직접 컴파일 PASS; 실제 Gradle 및 Testcontainers 회귀 대기(49+10=59 예상). 실제 새 의존성, 서버 cookie 헤더·프록시 및 비용 측정은 검증 필요.
- 미구현: A03~A07 JWT 로그인/갱신/로그아웃/인가/프로필, Refresh 쿠키 및 다중 탭 회전 정책, 인증 rate limit 및 사용자 브라우저/Postman 테스트. 배포 전 HTTPS Secure 쿠키와 정확한 환경별 Origin 설정 필요. V1~V5 변경 없음.

- 추가 검증: pgJDBC logServerErrorDetail=false 적용(공식 https://jdbc.postgresql.org/documentation/use/), DB 예외 응답은 비민감 공통 오류로 매핑. fixture Argon2id encode/verify 시간 측정 출력 추가(값 미노출). 최종 Java 21 직접 컴파일 PASS, Gradle Wrapper --offline test는 기존 캐시 잠금 파일 접근 제한으로 BLOCKED. 일반 터미널에서 네트워크 접근 가능한 전체 test 실행 필요.

- 사용자 Mac 일반 터미널 재검증 BUILD SUCCESSFUL (30초), 실제 JUnit XML 59/59(신규 회원가입/CSRF 10/10), 실패/오류/건너뜀 0. BouncyCastle 1.85.2 실제 캐시 확인; fixture Argon2id encode 19ms/verify 18ms. V1~V5 해시 변경 없음. A01/A02 MockMvc+Testcontainers 검증 PASS, 실제 브라우저/프록시/Cookie 헤더 및 Postman은 NOT_RUN.
- 추가 로컬 Java 21 비용 비교(동일 Spring Security crypto 7.2.0/BouncyCastle 1.85.2, fixture 비밀번호, 각 워밍업 후 3회의 중앙값, -Xmx512m): m=19456KiB/t=2/p=1 encode 16ms/verify 16ms, m=65536KiB/t=3/p=1 98/100ms, m=131072KiB/t=3/p=1 211/214ms. 단일 실행 성능이며 운영 동시 부하 검증 아님. 현재 테스트된 최소 비용 유지; 강화 선택은 다음 인증 작업에서 사용자 결정 후 재검증.


## 2026-12-26 — A03 로그인·JWT 및 A06 본인 조회 (검증 대기)

- 사용자 승인: Argon2id m=65536 KiB/t=3/p=1, HS256 환경별 32B 이상 랜덤 키, 로컬 키 신규 생성, Refresh 난수/digest/절대 만료/쿠키 및 엄격한 회전 재사용 정책. 근거: OWASP Password Storage Cheat Sheet, RFC 8725, RFC 9700 §4.14.
- 대상: AUTH-02, USER-01, A03/A06, T-AUTH-02 및 TP-API-A03/A06. 가입의 기존 해시 검증 호환 유지(과거 해시 자동 재해시는 미구현). 기존 V1~V5 변경 없음.
- 구현: LoginService, AccessTokens, RefreshTokenCodec, RefreshCookie, JwtConfig, SessionAuthentication, UserController. 로그인 성공 시 세션/토큰 digest 원자 저장, CSRF 세션 무효화, Access 서명/클레임/DB 검사 및 현재 사용자 역할 확인. 미구현 경로 차단 유지. 로컬 전용 키 파일 생성(0600, Git 제외, 값 기록 금지).
- 테스트: 기존 59개에 5개 추가(정상 로그인/쿠키/digest/절대 만료/본인 조회, 잘못된 자격증명/비활성/필드 주입, CSRF/Origin, 변조·만료·aud/iss·폐기, 세 역할 및 비활성 Access 차단). 테스트 전용 별도 키. 전체 Gradle/Testcontainers 검증 전 완료/커밋/Push 금지. A04/A05, 실제 쿠키 전달 및 프론트 탭 조정, 운영 로그인 제한, 통합 환경 키/쿠키 분리는 후속 단계.
- 검증: Mac Darwin arm64, Java 21 캐시 라이브러리 직접 컴파일 PASS(테스트 포함), 두 저장소 diff --check PASS. Gradle Wrapper --offline test는 ~/.gradle/wrapper 잠금 파일 접근 제한(Operation not permitted)으로 테스트 시작 전 BLOCKED. 일반 Mac 터미널에서 전체 테스트(예상 64개) 재실행 필요. 기존 DB/통합 컨테이너/원격 작업 없음.
- 사용자 Mac 일반 터미널 재검증 BUILD SUCCESSFUL (21초). JUnit XML 직접 확인: 전체 64개, 실패/오류/건너뜀 0, SignupIntegrationTest 15개 포함. A03/A06 및 비용 강화 PASS(자동 검증 범위). 실제 브라우저/통합 키 설정 및 A04/A05는 후속.


## 2026-12-26 — A04 Refresh 회전 및 재사용 차단 (검증 대기)

- 범위: AUTH-02, A04, TP-API-A04, ADR-08 / DB-03. 로그인/본인 조회 검증 후 backend ca8c007, docs 70ca646 로컬 커밋. 큰 인증 작업 종료 전 Push/PR/merge 없음.
- 구현: RefreshService, AuthGrant, RefreshCookie, AuthController, RefreshTokenRepository, BootstrapSecurityConfig. 해시 scalar 세션 ID 조회→세션 비관적 행 잠금→토큰 재조회(READ COMMITTED)→소비/flush→새 digest와 이전 ID 삽입, 동일 절대 만료. 재사용/비활성은 현재 토큰 및 해당 세션 폐기, 의도적 거절에도 커밋(NoRollbackFor=Rejected); 예기치 않은 오류는 전체 롤백. 다른 세션은 보존. A04의 CSRF 세션 유지, 본문 없음, Refresh 쿠키 단일 검사, 실패 쿠키 제거. 근거: RFC 9700 §4.14 및 PostgreSQL transaction isolation 문서.
- 신규 테스트 7개: 동일 세션/절대 만료/해시·이전 참조, 재사용 및 타 세션 격리/Access 차단, 동시 요청의 200+401 및 폐기, 누락/위조/중복 쿠키와 본문 거절, 만료/비활성, CSRF/Origin, 서명 실패 전체 롤백. 전체 예상 71개. 테스트는 격리 Testcontainers DB 및 fixture 키만 사용.
- 기존 V1~V5 SQL, Local/통합 DB 및 키 파일 변경 없음. 프론트 탭 단일 갱신, 로그아웃 A05, 프로필 A07, 브라우저/Postman/통합 설정 및 운영 요청 제한 후속.
- 검증: Mac Darwin arm64 Java 21 캐시 라이브러리 직접 컴파일 PASS(신규 테스트 포함), git diff --check PASS. Gradle --offline test는 ~/.gradle/wrapper 잠금 파일 접근 제한(Operation not permitted)으로 실행 전 BLOCKED. 사용자 일반 터미널에서 전체 ./gradlew test(예상 71개) 필요. 이번 A04는 미커밋.
- 사용자 Mac 일반 터미널 재검증 BUILD SUCCESSFUL (24초). JUnit XML 전체 71개, SignupIntegrationTest 22개(신규 갱신 7개 포함), 실패/오류/건너뜀 모두 0. 동시 회전/재사용 폐기/서명 실패 롤백 PASS. A04 자동 검증 완료, 실제 브라우저/프론트 탭 조정은 미검증.


## 2026-12-26 — A05 로그아웃 및 세션 폐기 (검증 대기)

- 범위: AUTH-02, A05, T-AUTH-02-04, TP-API-A05, SEC-ADR08. A04 검증 후 backend 9ce6db7, docs 070d72a 한국어 로컬 커밋. 큰 회원·인증 작업 종료 전 Push/PR/merge 없음.
- 사용자 승인: Refresh 쿠키 또는 유효 Access, 둘 다 동일 sid, 확인된 폐기/만료 쿠키 및 인증 정보 없는 재요청 204, 위조/불일치 401. CSRF/Origin 및 본문 없음, 성공 시 쿠키 제거 및 CSRF 세션 무효화. 만료 JWT를 보내지 않고 쿠키로 종료한다.
- 구현: LogoutService, 공통 SessionRevocation, RefreshService/RefreshCookie/AuthController/BootstrapSecurityConfig. 같은 세션 행 잠금으로 회전·종료 직렬화, 현재 토큰과 세션을 LOGOUT으로 폐기, 기존 Access 차단, DB 커밋 성공 후 브라우저 Refresh 만료 쿠키/CSRF 상태 제거. 이미 소비된 쿠키도 본인 세션 종료에만 허용; 잘못된 인증/CSRF·본문 오류 시 변경 없음. 근거: Spring Security Handling Logouts 공식 문서 및 ADR-08.
- 신규 테스트 6개: 쿠키 종료/세션 격리/기존 Access·Refresh 거절, Access 단독/둘 일치, 세션 불일치/위조/중복, 무자격 재요청 및 알려진 만료, CSRF·Origin·본문·만료 Bearer, 동시 갱신·종료 후 생존 토큰 없음. 전체 예상 77개. Java 21 캐시 라이브러리 직접 컴파일 PASS. 실제 Gradle/Testcontainers 검증 대기.
- 기존 Flyway V1~V5, 개발/통합 DB/키/다른 프로젝트 변경 없음. A07 및 실제 브라우저·Postman·통합 키/쿠키 설정, 프론트 메모리·탭 동기화 및 운영 요청 제한은 후속.
- 검증: git diff --check PASS, Gradle --offline test 실행 전 ~/.gradle/wrapper 잠금 파일 접근 제한으로 BLOCKED. Mac 일반 터미널 전체 test 필요(77개 예상). A05 변경 미커밋.
- 사용자 Mac 일반 터미널 BUILD SUCCESSFUL (301ms, 4 tasks up-to-date). 기존 JUnit XML 직접 확인(01:15:43, 신규 소스보다 최신): 총 77개, SignupIntegrationTest 28개(신규 로그아웃 6개 포함), 실패/오류/건너뜀 0. 이 호출은 재실행하지 않고 현재 입력과 일치하는 Gradle 결과를 재사용했다. A05 자동 테스트 PASS. 실제 브라우저/Postman은 후속.


## 2026-12-26 — A07 CUSTOMER 프로필 수정 (검증 대기)

- 범위: USER-01, AUTH-03의 프로필 권한, A07, T-USER-01-01~03, TP-API-A07. A05 검증 후 backend 7e040a2, docs 61b7b42 한국어 로컬 커밋. 사용자 승인: CUSTOMER만 닉네임 수정, OWNER/ADMIN 본인 조회만 허용.
- 구현: UserProfileService, UserController, NicknameInput, JsonInput, 가입/로그인 공통 JSON 검증 사용. 서버 JWT sub 기반 본인 및 DB 최신 활성/역할 검사, 단일 nickname 2~30 Unicode 코드 포인트, 동일 입력 무변경, 기존 @Version 충돌 처리 409 VERSION_CONFLICT. A07 Bearer 전용 정확한 PATCH 경로만 CSRF 예외; 쿠키 기반 인증 POST CSRF/Origin 검증 유지, CORS 추가 허용 없음. 근거: API §3.3 및 Spring Security CSRF RequestMatcher 공식 문서.
- 신규 테스트 6개: 본인 수정/타인 보존/버전·해시/동일 입력, Unicode 및 잘못된 JSON 경계, 비허용 필드, O/A 및 현재 DB 역할 검사, 미인증·쿠키 단독·만료·폐기 Bearer 거절, 비활성 및 외부 Origin preflight 승인 없음. 전체 예상 83개. JPA 버전 충돌 기반은 이전 AuthPersistenceIntegrationTest 검증, A07 API의 실제 동시 충돌 409 별도 테스트는 아직 없음.
- Java 21 직접 컴파일 PASS. 기존 마이그레이션 V1~V5, DB 및 로컬 키 변경 없음. A07 실제 Gradle/Testcontainers 검증 대기. 큰 회원·인증 작업 최종 회귀, Postman/동일 오리진 환경 검증 및 프론트 구현 구분은 후속.
- 추가: 낙관적 잠금 충돌 409 오류 응답 단위 테스트 1개(ApiExceptionHandlerTest) 추가, 직접 컴파일 PASS. 최종 예상 84개(77+6 통합+1 단위). diff --check PASS, Gradle Wrapper --offline test 실행 전 ~/.gradle/wrapper 접근 제한으로 BLOCKED. 일반 터미널에서 전체 강제 재실행 필요. A07 미커밋.
- 사용자 Mac 일반 터미널 강제 재실행 BUILD SUCCESSFUL (30초, 4 tasks executed). JUnit XML 전체 84개, SignupIntegrationTest 34개(6개 신규), ApiExceptionHandlerTest 1개, 실패/오류/건너뜀 0. A07 자동 검증 PASS. 실제 HTTP/통합 Compose 검증은 별도 수행.


## 2026-12-26 — 인증 A01~A07 실제 통합 HTTP/Postman 검증 준비

- A07 전체 84/84 확인 후 backend d2e88e5, docs f30ef58 로컬 커밋. 사용자 승인: 기존 foodorder-integrated(8081)만 대상, 통합 전용 키/쿠키 분리, 기존 통합 DB 사전 확인·백업 후 Flyway V1~V5 적용 및 통합 web/backend 재시작. Local DB 및 타 프로젝트 미접촉.
- infra feature/auth-integration: compose.yml에 별도 환경키(누락 시 실패), 통합 쿠키 이름/Origin 지정. .env.auth-integrated 신규 생성(0600, Git 제외, 로컬 키와 다름을 값 미출력 검증). 기존 .env 및 로컬 키 변경 없음. Compose config --quiet (통합/개발) PASS. 로컬 전용 bootstrap-mac.sh의 통합 Compose 옵션을 별도 env 파일 사용으로 갱신.
- infra/scripts/verify-auth-integrated-mac.sh: DB/볼륨/포트/이력 검증과 pg_dump 백업, 기존 JAR 보관, 통합 web/backend만 중지·재생성, Java 21 bootJar/Flyway 이력 및 테이블·컬럼 검증, 실제 auth-http-smoke.py 실행. 스크립트 bash -n 및 Python AST 구문 PASS. Docker API 접근 제한으로 실제 재시작/백업/마이그레이션/HTTP 검증은 사용자 일반 터미널 대기. 스크립트가 만드는 synthetic 계정 및 종료 이력은 삭제하지 않음.
- docs/postman/collections/foodorder-auth: 16개 v3 요청과 assertion 준비, Desktop용 호환 export는 루트 auth-postman-local.postman_collection.json(비민감, runtime only). YAML/JSON 구조 문법 검사 PASS, Postman CLI 부재로 v3 lint 및 실제 Desktop Runner NOT_RUN. Python 실제 HTTP 검증과 별도 증빙. Postman 로그/변수/쿠키 영속화 비활성화, 로컬 실행만.
- 이번 infra/docs 변경은 미커밋. 실제 통합·Postman 검증 통과 후 기록하고 관련 저장소별 한국어 커밋, 전체 종료 기준에 맞추어 Push/PR/develop 병합. 프론트 인증 UI 및 브라우저 탭 조정은 별도 후속 범위.
- 사용자 첫 통합 실행: 빈 DB 컨테이너 ID 및 service db is not running 출력으로 BLOCKED. 기존 스크립트가 잘못된 사전 성공 메시지를 출력했으므로 성공으로 간주하지 않는다. 스크립트 수정: compose ps --all --quiet db로 정지 컨테이너 포함, 프로젝트/서비스/볼륨/포트 검증 후 기존 컨테이너만 start 및 건강상태 제한 대기. 빈 ID/명령 실패/불일치 시 명시적 STOP 및 즉시 종료; 새 DB/볼륨 자동 생성 금지. 실제 Docker는 에이전트 접근 불가. /bin/bash 3.2 구문 및 mock 빈 ID/정지 DB 시작 실패 시 후속 백업/마이그레이션/웹 변경 없음 검증 PASS. 일반 Mac 터미널 재실행 필요.

- 사용자 Mac 일반 터미널 재실행 PASS: 기존 정지 통합 DB 안전 시작, private port/volume 검증, Flyway 이력 0건에서 V1~V5 5건 성공. pg_dump 아카이브 검증 및 기존 JAR 보존(로컬 0600 확인), Java 21 bootJar BUILD SUCCESSFUL, 기존 DB 동일 ID/볼륨 보존 및 18테이블/189컬럼 확인, 통합 backend/db/web healthy. 실제 동일 오리진 HTTP A01~A07 64/64 PASS(웹/SPA, Actuator 외부 차단, CSRF·Origin, 가입·중복, 로그인, 쿠키 속성, 조회·권한 주입 차단, 닉네임, 회전·재사용/세션 폐기, 타 세션 보존, 로그아웃/재갱신 차단). 개발 DB와 타 프로젝트 변경 없음.
- 에이전트 Mac Postman Desktop 12.39.6 Local View에서 호환 v2.1 JSON을 import하고 Functional/Local 1회 실제 수행: 16개 요청, 33/33 assertion PASS, 실패/오류/건너뜀 0, 1.293초. Keep variable values OFF, logs OFF, 쿠키 사용 ON; 세션 응답/쿠키 저장 옵션은 비활성화되어 변경할 수 없었음. 가상 계정/런타임 토큰만 사용, 마지막 로그아웃 및 Refresh 쿠키 삭제 확인, Cloud 업로드/공유하지 않음. 재현용 JSON 저장, 앱이 생성한 로컬 작업 파일은 Git 제외. v3 CLI lint NOT_RUN.
- 회원·인증 백엔드 A01~A07 종료 검증: JUnit 84/84, HTTP 64/64, Postman 33/33 PASS. 프론트 인증 UI/브라우저 세션 복구·동시 탭, 운영 HTTPS/rate limit 및 Windows 통합 검증은 후속 범위로 유지. 백업 및 비밀 키는 로컬 전용.
