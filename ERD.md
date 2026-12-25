# ERD — 음식 주문 웹 서비스 데이터베이스 설계

- 프로젝트: food-order-service
- 작성일: 2026-12-24
- 버전: v0.1 (논리·물리 설계 초안, DDL 미적용)
- 대상: PostgreSQL 18 (초기 이미지 18.7-bookworm)
- 기준: [REQUIREMENTS.md](REQUIREMENTS.md), [PRD.md](PRD.md), [FEATURES.md](FEATURES.md), [USER_FLOW.md](USER_FLOW.md), [ARCHITECTURE.md](ARCHITECTURE.md)
- 후속: API.md, UI_DESIGN.md, TEST_PLAN.md 및 Flyway 마이그레이션

## 1. 의사결정

### 1.1 사용자 확정 (2026-12-24)

| ID | 결정 | 적용 |
|---|---|---|
| ADR-04 | 음식점당 OWNER 한 명 | 기존 ADR-02(OWNER당 음식점 하나)와 결합해 현재 배정은 양방향 1:1 |
| ADR-05 | 음식점당 대표 카테고리 하나 | restaurants.category_id 단일 FK |
| ADR-06 | 음식점별 배달비·최소 주문금액 설정 | restaurants 설정 컬럼과 주문 당시 금액 스냅샷, 서버 최소금액 검증 |
| ADR-07 | 리뷰 삭제 후 재작성 불가 | reviews.order_id 평생 UNIQUE, 논리 삭제 |

ADR-06은 FEATURES D-04의 배달비 0원·최소 주문금액 별도 제한 없음 제안을 대체한다. 0원을 설정값으로 허용하는 확정 정책이며 일괄 0원으로 고정하지 않는다. OWNER의 배정 음식점 배달비·최소금액 설정은 P0에 필요한 최소 관리 기능으로 추가한다. OWN-03의 나머지 기능을 일괄 P0로 승격하지 않는다. ADR-01(Access Token + Refresh Token), ADR-02(OWNER당 한 음식점), ADR-03(Compose 동일 오리진)은 유지한다. 초기 작성의 이전 제안은 2026-12-24 정합성 검토에서 최신 ADR-01~11 및 AP-D01~06로 갱신했다.

### 1.2 물리 설계 제안(사용자 확정과 구분)

| ID | 제안 및 후속 확정 |
|---|---|
| DB-01 | 내부 BIGINT PK는 PostgreSQL IDENTITY 자동 채번(사용자 승인 2026-12-24). 시간 TIMESTAMPTZ, 금액 BIGINT 원 단위, API 제출키 UUID. V1은 GENERATED ALWAYS AS IDENTITY를 사용한다. |
| DB-02 | 현재 배정 양방향 1:1. 미배정 준비 상태 관리 접근 및 신규 주문 금지(ADR-10), 배정 변경 절차는 후속 검증. |
| DB-03 | 갱신 세션과 회전 토큰 해시/만료/폐기/소비 이력 분리, 15분/7일, 로그아웃 세션 Access 차단(ADR-08). 구체 토큰 형식·동시 탭/재사용 대응 검증 예정. |
| DB-04 | 카트 서로 다른 메뉴 최대 30종, 메뉴별 수량 1~30개, 메뉴 단가 1~200,000원, 배달비 0~20,000원, 최소 주문금액 0~100,000원, 주문 총액 1~1,000,000원. 상품 합계 기준 최소금액 검사. ADR-11 확정. 카트 항목 개수는 카트 잠금/트랜잭션으로 검증. |
| DB-05 | 카트·항목 버전, 제출 키로 중복 방지, 승인 후 사용 항목만 안전 삭제. |
| DB-06 | 주문당 결제 집약 행 하나 및 여러 승인·조회·취소 시도 기록. 외부 식별자/멱등/조회 계약 PG 선정 후 확정. |
| DB-07 | 진행 중 주문/미해결 결제가 있으면 계정·음식점 비활성화 제한, 과거 사본 보존, ADMIN 사유/버전 검증(ADR-10). |
| DB-08 | 숨김과 논리 삭제 분리, 모두 공개 리뷰/수/평균 제외, 별점 필수·본문 선택, 재작성 금지(ADR-07/10/11, AP-D04). |
| DB-09 | 일반 복합 인덱스, 부분 검색 실측 후 최적화. |
| DB-10 | 단가·배달비·최소금액이 주문 검토 중 변경되면 재확인. 생성된 주문의 계약 금액은 스냅샷 유지. |

## 2. 전체 ERD (18개 테이블)

```mermaid
erDiagram
    USERS ||--o{ REFRESH_SESSIONS : has
    REFRESH_SESSIONS ||--o{ REFRESH_TOKENS : rotates
    USERS ||--o| RESTAURANT_OWNERS : assigned
    RESTAURANTS ||--o| RESTAURANT_OWNERS : managed_by
    CATEGORIES ||--o{ RESTAURANTS : classifies
    USERS ||--o{ ADDRESSES : owns
    RESTAURANTS ||--o{ MENUS : offers
    USERS ||--o| CARTS : owns
    RESTAURANTS o|--o{ CARTS : selected
    CARTS ||--o{ CART_ITEMS : contains
    MENUS ||--o{ CART_ITEMS : referenced
    USERS ||--o{ ORDERS : places
    RESTAURANTS ||--o{ ORDERS : receives
    ADDRESSES ||--o{ ORDERS : source
    CARTS ||--o{ ORDERS : originates
    ORDERS ||--|{ ORDER_ITEMS : contains
    MENUS ||--o{ ORDER_ITEMS : source
    ORDERS ||--|{ ORDER_STATUS_HISTORY : tracks
    USERS o|--o{ ORDER_STATUS_HISTORY : acts
    ORDERS ||--|| PAYMENTS : payment_state
    PAYMENTS ||--o{ PAYMENT_ATTEMPTS : tracks
    ORDERS ||--o| REVIEWS : reviewed
    USERS ||--o{ MANAGEMENT_AUDIT_LOGS : actor
    USERS ||--o{ IDEMPOTENCY_REQUESTS : initiates
    ORDERS o|--o{ IDEMPOTENCY_REQUESTS : references
    IDEMPOTENCY_REQUESTS o|--o{ PAYMENT_ATTEMPTS : initiates
```

| 관계 | 규칙 |
|---|---|
| 사용자→갱신 세션→토큰 | 각각 1:N, 폐기/만료 세션 접근 금지 |
| OWNER↔음식점 | 현재 배정 0..1:0..1; 양방향 유일 제약 |
| 카테고리→음식점 | 1:N, 음식점의 대표 분류 필수 |
| 고객→주소 | 1:N, 본인만 |
| 고객→장바구니→항목 | 1:0..1, 1:N, 동일 음식점 |
| 고객/음식점/주소/카트→주문 | 각각 1:N, 본인 카트·주소, 스냅샷 |
| 주문→항목/상태 이력 | 1:N, 주문 최소 1개 항목 및 생성 이력 |
| 주문→결제→시도 | 1:1, 1:N, 승인/조회/취소 추적 |
| 주문→리뷰 | 1:0..1, 삭제 후에도 유일성 유지 |
| 사용자→멱등 요청→주문 | 사용자·작업 범위별 키 유일, 주문 참조는 최초 생성 전 NULL 가능 |

## 3. 물리 설계 공통 규칙

PK=기본키, FK=외래키, UQ=유일, NN=NOT NULL, CK=CHECK. 아래 타입·길이·기본값은 설계안이며 실제 DDL 적용 전 검증한다. BIGINT PK는 PostgreSQL IDENTITY 자동 채번으로 확정하며 V1은 GENERATED ALWAYS AS IDENTITY. 상태 VARCHAR+CHECK, 시간 TIMESTAMPTZ, 정수 금액 BIGINT를 사용한다. 주문번호는 서버에서 생성하고 유일성 보장. 금액 곱셈/덧셈 오버플로 검사 및 업무 상한을 서버에서 검증한다. 날짜는 저장과 표시의 시간대를 구분(KST 화면). 기본 FK 삭제 동작은 RESTRICT/NO ACTION, 거래 데이터와 이력은 보존한다. 교차 행·교차 테이블 업무 제약은 CHECK만으로 해결할 수 없으므로 FK/UQ와 서비스 트랜잭션/조건부 변경을 함께 사용한다. 공개 API에 엔티티를 직접 반환하지 않는다.

## 4. 테이블 상세

### 4.1 users — 사용자 (AUTH-01~03, USER-01, ADM-01)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 사용자 |
| email | VARCHAR(254) | NN, UQ | 정규화 이메일 |
| password_hash | VARCHAR(255) | NN | 비밀번호 해시 |
| nickname | VARCHAR(30) | NN | 표시 이름 |
| role | VARCHAR(20) | NN, CK | CUSTOMER/OWNER/ADMIN |
| is_active | BOOLEAN | NN, default true | 활성 |
| created_at | TIMESTAMPTZ | NN | 생성 |
| updated_at | TIMESTAMPTZ | NN | 수정 |
| deactivated_at | TIMESTAMPTZ | NULL | 비활성 시각 |
| version | BIGINT | NN, default 0 | 관리자 상태 변경 동시성 |

일반 가입 CUSTOMER 고정. 이메일은 앞뒤 공백 제거 및 소문자 정규화 후 유일 저장(사용자 승인 2026-12-24). DB CHECK/UQ로 정규형과 중복을 검증하며 서비스에서도 동일한 규칙을 적용한다. 이메일 형식 및 Unicode 정규화 호환성은 인증 구현 전 검증한다. 실제 비밀번호·토큰 원문 금지. (role,is_active,id) 관리 조회 인덱스.

### 4.2 refresh_sessions — 인증 세션 (AUTH-02, ADR-01)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | UUID | PK | 세션 식별자 |
| user_id | BIGINT | NN, FK users.id | 본인 |
| created_at | TIMESTAMPTZ | NN | 로그인 생성 |
| expires_at | TIMESTAMPTZ | NN | 세션 만료 |
| last_used_at | TIMESTAMPTZ | NULL | 마지막 성공 갱신 |
| revoked_at | TIMESTAMPTZ | NULL | 폐기 |
| revoke_reason | VARCHAR(40) | NULL | 비민감 사유 |

(user_id,revoked_at), expires_at 인덱스 제안. 만료>생성, 활성 사용자·세션을 매번 검증. 로그아웃 세션 폐기, 비활성 회원의 세션 및 기존 액세스 접근 차단. Access JWT의 세션 식별자로 활성/만료/폐기 세션을 매 보호 요청 검사하여 로그아웃 세션 기존 Access 차단(ADR-08).

### 4.3 refresh_tokens — 토큰 회전 이력 (AUTH-02)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 토큰 행 |
| session_id | UUID | NN, FK refresh_sessions.id | 소속 세션 |
| token_hash | BYTEA | NN, UQ | 고엔트로피 토큰 다이제스트 |
| previous_token_id | BIGINT | NULL, FK refresh_tokens.id, UQ | 이전 회전 토큰 |
| issued_at | TIMESTAMPTZ | NN | 발급 |
| expires_at | TIMESTAMPTZ | NN | 만료 |
| consumed_at | TIMESTAMPTZ | NULL | 사용 완료 시각 |
| revoked_at | TIMESTAMPTZ | NULL | 폐기 |

원문·쿠키 미저장. 이전 토큰이 같은 세션이어야 하므로 복합 FK 후보 또는 서비스 검증. (session_id,issued_at DESC) 인덱스; 세션당 미소비·미폐기 토큰 1개 부분 UQ 권고. 현재 시간 조건을 부분 인덱스에 직접 사용하지 않고 회전/폐기 상태를 TX로 변경. 재사용 감지/다중 탭 충돌은 API와 보안 설계에서 확정.

### 4.4 categories — 대표 카테고리 (REST-01~02)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 카테고리 |
| name | VARCHAR(50) | NN, UQ | 분류명 |
| is_active | BOOLEAN | NN, default true | 선택·공개 상태 |
| display_order | INTEGER | NN, default 0, CK >=0 | 표시 순서 |
| created_at | TIMESTAMPTZ | NN | 생성 |
| updated_at | TIMESTAMPTZ | NN | 수정 |

시드 분류; 별도 카테고리 관리 화면은 신설하지 않는다. 비활성 분류의 음식점 공개 규칙은 API 설계에서 확정. (is_active,display_order,id) 조회.

### 4.5 restaurants — 음식점 (REST-01~02, OWN-02/03, ADM-01, ADR-05/06)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 음식점 |
| category_id | BIGINT | NN, FK categories.id | 대표 카테고리 |
| name | VARCHAR(100) | NN | 학습용 표시명 |
| description | VARCHAR(1000) | NULL | 설명 |
| base_address | VARCHAR(255) | NULL | 공개/가상 주소 |
| image_url | VARCHAR(2048) | NULL | 허용 이미지 참조 |
| delivery_fee | BIGINT | NN, CK 0~20000 | 음식점별 배달비(원) |
| minimum_order_amount | BIGINT | NN, CK 0~100000 | 음식점별 최소 주문금액(원) |
| is_active | BOOLEAN | NN, default true | 활성 |
| version | BIGINT | NN, default 0 | 가격 설정/활성 등 변경 버전 |
| created_at | TIMESTAMPTZ | NN | 생성 |
| updated_at | TIMESTAMPTZ | NN | 수정 |
| deactivated_at | TIMESTAMPTZ | NULL | 비활성 시각 |

배달비·최소금액은 초기 생성/시드 때 명시(0 허용). 배정 OWNER에 한해 해당 설정 변경 P0 추가; ADMIN 직접 변경 권한은 후속 확정. 현재 주문 검토에 최신 설정 반영, 기존 주문 값 보존. (is_active,category_id,name,id) 인덱스. 실제 데이터 출처/라이선스는 docs/시드 메타 기록.

### 4.6 restaurant_owners — 현재 OWNER 배정 (AUTH-03, ADR-02/04)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| owner_id | BIGINT | PK, FK users.id | OWNER |
| restaurant_id | BIGINT | NN,UQ, FK restaurants.id | 담당 음식점 |
| assigned_at | TIMESTAMPTZ | NN | 배정 |
| assigned_by | BIGINT | NULL, FK users.id | 지정 주체(시드는 NULL 가능) |

PK/UQ로 양방향 최대 1개. 사용자 role=OWNER 및 활성 상태 검증은 서비스 책임. 준비 상태의 미배정 계정은 관리 접근 불가. 배정 변경 기록은 관리 감사로그로 보존하고 진행 주문·결제와 충돌 제한 정책 검토.

### 4.7 addresses — 고객 주소 (ADDR-01)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 주소 |
| user_id | BIGINT | NN, FK users.id | 소유 고객 |
| postal_code | VARCHAR(20) | NULL | 우편번호 |
| base_address | VARCHAR(255) | NN | 기본 주소 |
| detail_address | VARCHAR(255) | NULL | 상세주소(기본주소만 충분하면 선택) |
| provider_ref | VARCHAR(255) | NULL | 업체 제공 식별값 |
| created_at | TIMESTAMPTZ | NN | 생성 |
| updated_at | TIMESTAMPTZ | NN | 수정 |
| deleted_at | TIMESTAMPTZ | NULL | 논리 삭제 |

UQ(id,user_id), (user_id,deleted_at,id) 인덱스. 본인·미삭제 주소만 새 주문 선택. 기존 주문의 주소 스냅샷 유지. 가상 실습 주소만 사용.

### 4.8 menus — 메뉴 (MENU-01, OWN-02)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 메뉴 |
| restaurant_id | BIGINT | NN, FK restaurants.id | 소속 |
| name | VARCHAR(100) | NN | 이름 |
| price | BIGINT | NN, CK 1~200000 | 현재 단가(원) |
| description | VARCHAR(1000) | NULL | 설명 |
| image_url | VARCHAR(2048) | NULL | 허용 참조 |
| is_sold_out | BOOLEAN | NN, default false | 품절 |
| is_active | BOOLEAN | NN, default true | 공개/활성 |
| version | BIGINT | NN, default 0 | 변경 버전 |
| created_at | TIMESTAMPTZ | NN | 생성 |
| updated_at | TIMESTAMPTZ | NN | 수정 |
| deactivated_at | TIMESTAMPTZ | NULL | 비활성 |

UQ(id,restaurant_id), (restaurant_id,is_active,is_sold_out,id) 인덱스. 품절 활성 메뉴 표시 가능, 담기/주문 불가, 비활성 공개 제외. 원본 가격을 변경해도 주문 항목 스냅샷 불변.

### 4.9 carts — 장바구니 (CART-01)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 장바구니 |
| user_id | BIGINT | NN,UQ,FK users.id | 고객 |
| restaurant_id | BIGINT | NULL, FK restaurants.id | 선택 음식점 |
| version | BIGINT | NN, default 0 | 항목/교체 변경 버전 |
| created_at | TIMESTAMPTZ | NN | 생성 |
| updated_at | TIMESTAMPTZ | NN | 수정 |

UQ(id,restaurant_id), UQ(id,user_id) 복합 FK 대상. 빈 카트의 restaurant_id는 NULL로 정리. 거래 참조가 있으므로 현재 장바구니 행 자체는 보존하는 안. 장바구니 금액은 현재 서버 메뉴·음식점 조건 계산값.

### 4.10 cart_items — 장바구니 항목 (CART-01)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 항목 |
| cart_id | BIGINT | NN, FK carts.id | 카트 |
| menu_id | BIGINT | NN, FK menus.id | 메뉴 |
| restaurant_id | BIGINT | NN | 동일 음식점 검증 |
| quantity | INTEGER | NN, CK 1~30 | 수량 |
| version | BIGINT | NN, default 0 | 항목 변경 버전 |
| created_at | TIMESTAMPTZ | NN | 생성 |
| updated_at | TIMESTAMPTZ | NN | 수정 |

UQ(cart_id,menu_id), 복합 FK(cart_id,restaurant_id)→carts(id,restaurant_id), (menu_id,restaurant_id)→menus(id,restaurant_id). 모든 항목 변경과 cart.version 증가를 같은 TX. 교체 확인 시 기존 항목 삭제 및 카트 음식점 변경, 새 항목 추가를 한 TX로 처리. 실패 시 롤백.

### 4.11 orders — 주문 및 스냅샷 (ORD-01~02, OWN-01, ADR-06)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 주문 |
| order_number | VARCHAR(64) | NN,UQ | 외부용 주문번호(길이 PG 검토) |
| customer_id | BIGINT | NN, FK users.id | 고객 |
| restaurant_id | BIGINT | NN, FK restaurants.id | 음식점 |
| address_id | BIGINT | NN, FK addresses.id | 주소 원본 |
| source_cart_id | BIGINT | NN, FK carts.id | 주문 카트 |
| source_cart_version | BIGINT | NN | 당시 카트 버전 |
| creation_request_id | UUID | NN | 제출 식별자 |
| creation_request_hash | BYTEA | NN, 비어 있지 않은 값 | 정규 요청 충돌 판별 (사용자 승인) |
| status | VARCHAR(20) | NN, CK §5.1 | 주문 상태 |
| restaurant_name_snapshot | VARCHAR(100) | NN | 당시 음식점명 |
| postal_code_snapshot | VARCHAR(20) | NULL | 당시 우편번호 |
| base_address_snapshot | VARCHAR(255) | NN | 당시 기본주소 |
| detail_address_snapshot | VARCHAR(255) | NULL | 당시 상세주소(원본 정책과 동일) |
| subtotal_amount | BIGINT | NN, CK 1~1000000 | 상품 합계 |
| delivery_fee_snapshot | BIGINT | NN, CK 0~20000 | 당시 배달비 |
| minimum_order_amount_snapshot | BIGINT | NN, CK 0~100000 | 당시 최소 주문금액 |
| total_amount | BIGINT | NN, CK 1~1000000 | 상품합계+배달비 |
| termination_requested_at | TIMESTAMPTZ | NULL | 종료 의사 확정 |
| termination_requested_by | BIGINT | NULL, FK users.id | 종료 요청자 |
| termination_target | VARCHAR(20) | NULL, CK CANCELED/REJECTED | 취소/거절 의사 |
| version | BIGINT | NN, default 0 | 동시성 버전 |
| created_at | TIMESTAMPTZ | NN | 주문 생성 |
| updated_at | TIMESTAMPTZ | NN | 변경 |
| completed_at | TIMESTAMPTZ | NULL | 완료 |
| terminated_at | TIMESTAMPTZ | NULL | 취소/거절 완료 |

- UQ(customer_id,creation_request_id). 같은 키의 다른 요청 다이제스트는 충돌 반환.
- UQ(id,restaurant_id), 복합 FK(address_id,customer_id)→addresses(id,user_id), (source_cart_id,customer_id)→carts(id,user_id).
- 동일 (source_cart_id,source_cart_version)의 미종료 주문에 부분 UNIQUE 적용 확정(상태 PENDING~DELIVERING, 사용자 승인). 이미 종료된 주문의 미확정 결제가 재주문과 충돌하는지는 서비스에서 검증. 동일 키 요청은 새 주문을 만들지 않는다.
- CK total_amount=subtotal_amount+delivery_fee_snapshot; subtotal_amount>=minimum_order_amount_snapshot. 종료 의사 필드 동시 NULL 또는 유효 값 검사. COMPLETED의 completed_at 및 CANCELED/REJECTED의 terminated_at 필수, 그 외 NULL. 종료 의사 확정 시 주문 접수 차단은 서비스 책임.
- 인덱스(customer_id,created_at DESC,id), (restaurant_id,status,created_at DESC,id), (status,created_at DESC).
- 원본 주소·배달비·최소금액·메뉴 변경이 기존 주문 금액을 바꾸지 않는다.

### 4.12 order_items — 주문 항목 스냅샷 (ORD-01)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 주문항목 |
| order_id | BIGINT | NN, FK orders.id | 주문 |
| restaurant_id | BIGINT | NN | 주문/메뉴 소속 |
| menu_id | BIGINT | NN, FK menus.id | 원본 메뉴 |
| menu_name_snapshot | VARCHAR(100) | NN | 당시 메뉴명 |
| unit_price_snapshot | BIGINT | NN, CK 1~200000 | 당시 단가 |
| quantity | INTEGER | NN, CK 1~30 | 수량 |
| line_amount | BIGINT | NN, CK >0 | 단가×수량; 합계와 총액 상한은 서비스 검증 |
| source_cart_item_id | BIGINT | NN | 사용 항목 추적값(삭제 가능한 카트 항목에 FK 없음) |
| source_cart_item_version | BIGINT | NN | 사용 항목 버전 |

UQ(order_id,menu_id), 복합 FK(order_id,restaurant_id)→orders(id,restaurant_id), (menu_id,restaurant_id)→menus(id,restaurant_id), CK line_amount=unit_price_snapshot×quantity. 항목 최소 1개, 모든 line_amount 합과 orders.subtotal 일치는 서비스 TX로 보장. 원본 카트 삭제 시에도 주문 항목 보존.

### 4.13 order_status_history — 주문 상태 변경 이력 (ORD-01~02, OWN-01)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 이력 |
| order_id | BIGINT | NN, FK orders.id | 주문 |
| from_status | VARCHAR(20) | NULL 최초 생성, CK | 변경 전 |
| to_status | VARCHAR(20) | NN, CK | 변경 후 |
| changed_by | BIGINT | NULL, FK users.id | 처리자/시스템 |
| reason_code | VARCHAR(40) | NULL | 비민감 사유 |
| reason_text | VARCHAR(500) | NULL | 제한된 사유 텍스트 |
| changed_at | TIMESTAMPTZ | NN | 시각 |

(order_id,changed_at,id) 인덱스. 생성은 from_status NULL→PENDING. V3 CHECK는 각 이력 행에서 §5.1 허용 전이를 검사한다. 실제 현재 상태·결제·권한 검사와 전이 및 이력은 같은 서비스 TX. 결제 상태만 바뀌는 경우 허위 주문 상태 이력을 추가하지 않는다.


### 4.14 payments — 주문 결제 집약 상태 (PAY-01~02)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 결제 |
| order_id | BIGINT | NN,UQ, FK orders.id | 연결 주문 |
| provider | VARCHAR(40) | NN | 테스트 PG 또는 시뮬레이션 분류 |
| environment | VARCHAR(12) | NN, CK TEST/SIMULATED | 라이브 금지 |
| status | VARCHAR(25) | NN, CK §5.2 | 결제 상태 |
| expected_amount | BIGINT | NN, CK 1~1000000 | 서버 저장 주문 금액 |
| approved_amount | BIGINT | NULL, CK >0 해당 시 | 검증 승인 금액 |
| canceled_amount | BIGINT | NN, default 0, CK >=0 | 검증 취소 금액 |
| approved_provider_payment_id | VARCHAR(255) | NULL | 승인 거래 참조 |
| approved_at | TIMESTAMPTZ | NULL | 승인 확인 시각 |
| canceled_at | TIMESTAMPTZ | NULL | 전액 취소 확인 시각 |
| version | BIGINT | NN, default 0 | 상태 동시성 |
| created_at | TIMESTAMPTZ | NN | 생성 |
| updated_at | TIMESTAMPTZ | NN | 변경 |

- order_id UQ; 주문 생성과 같은 TX에서 READY 행 생성(부모에 자식 존재는 FK만으로 보장하지 못하므로 서비스 확인).
- UQ(environment,provider,approved_provider_payment_id) 부분 유일 인덱스(승인 식별자 존재 시).
- expected_amount=orders.total_amount은 서비스로 검증. 승인 금액 존재 시 expected_amount와 일치; 취소 금액은 승인 금액 이하. 전액 취소만 지원하는 MVP에서 CANCELED는 검증된 취소 금액=승인 금액 및 승인 참조 존재. V4 CHECK는 승인 금액·참조·승인 시각의 동시 존재, 승인 상태와 승인 정보 일치 및 CANCELED 전액 취소 시각을 검증한다. 검증한 승인 정보를 덮어쓰지 않는 정책은 서비스에서 보장한다.
- TEST는 실제 외부 테스트, SIMULATED는 시드/대역용. 시뮬레이션 성공을 실제 PG 연동 검증으로 인정하지 않음.
- (status,updated_at,id) 미처리 거래 조회. 실제 카드 정보/PG 키/민감 응답 원문 금지.

### 4.15 payment_attempts — 승인·조회·취소 시도 이력 (PAY-02)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 시도 |
| payment_id | BIGINT | NN, FK payments.id | 집약 상태 |
| operation | VARCHAR(15) | NN, CK APPROVE/QUERY/CANCEL | 호출 종류 |
| request_id | UUID | NN,UQ | 내부 PG 시도 식별자 |
| idempotency_request_id | BIGINT | NULL, FK idempotency_requests.id | 클라이언트 요청으로 시작된 시도; 서버 보정은 NULL 가능 |
| provider_idempotency_key | VARCHAR(255) | NULL | PG 지원 시 요청 참조 |
| provider_transaction_ref | VARCHAR(255) | NULL | 거래 조회 참조 |
| requested_amount | BIGINT | NULL, CK >=0 | 승인/취소 금액 |
| result | VARCHAR(20) | NN, CK STARTED/SUCCEEDED/FAILED/UNKNOWN | 호출 결과 |
| confirmed_provider_state | VARCHAR(40) | NULL | 확인된 외부 상태 매핑 |
| confirmed_amount | BIGINT | NULL, CK >=0 | 확인 금액 |
| error_code | VARCHAR(80) | NULL | 비민감 오류 |
| started_at | TIMESTAMPTZ | NN | 호출 전 기록 |
| finished_at | TIMESTAMPTZ | NULL | 결과 확인 |
| updated_at | TIMESTAMPTZ | NN | 보정 결과 |
| parent_attempt_id | BIGINT | NULL, FK payment_attempts.id | 원 시도 참조 |

request_id UQ, 동일 요청 키의 종류/금액/거래 충돌 검증. 부모 시도 동일 payment 여부는 V4 복합 FK로 검증하고 자기 자신 참조를 금지한다. 다단계 순환 및 멱등 요청의 대상 주문 일치는 서비스에서 검증. (payment_id,operation,started_at DESC,id), (result,started_at) 인덱스. 결제 상태를 조건부로 선점하여 진행 중 변경 호출을 하나로 제한하고 V4에서 payment_id 기준 STARTED/UNKNOWN APPROVE/CANCEL 시도의 부분 유일 인덱스를 적용(2026-12-24 사용자 승인; QUERY 제외 및 보정으로 기존 시도 결과를 먼저 확정). 조회의 SUCCEEDED는 조회 성공일 뿐 승인 성공이 아님. 외부 금액·주문번호·거래 상태 계약 검증 뒤 payments 반영. 실제 PG에서 예외적인 이중 승인이 확인되면 이력을 숨기지 않고 별도 정합성 보정 대상으로 보존하도록 구현 상세를 설계.

### 4.16 reviews — 리뷰 (REV-01~02, ADR-07)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 리뷰 |
| order_id | BIGINT | NN,UQ,FK orders.id | 본인 완료 주문 |
| rating | SMALLINT | NN, CK 1~5 | 별점 |
| content | VARCHAR(1000) | NULL | 본문 선택(최대 1000자) |
| is_hidden | BOOLEAN | NN, default false | 관리자 숨김 |
| hidden_at | TIMESTAMPTZ | NULL | 숨김 시각 |
| hidden_by | BIGINT | NULL, FK users.id | 관리자 |
| hidden_reason | VARCHAR(500) | NULL | 숨김 사유 |
| deleted_at | TIMESTAMPTZ | NULL | 고객 논리 삭제 |
| version | BIGINT | NN, default 0 | 고객 수정/삭제 및 ADMIN 공개 상태 변경 시 증가 |
| created_at | TIMESTAMPTZ | NN | 생성 |
| updated_at | TIMESTAMPTZ | NN | 수정 |

작성자·음식점은 orders를 통해 조회하는 안. order_id UQ는 삭제 후 유지하므로 신규 작성 불가. 공개 조건은 is_hidden=false AND deleted_at IS NULL 및 공개 음식점 정책. 목록/리뷰 수/평균에 동일 조건 적용. 리뷰 없음 평균 NULL/미표시 제안. 숨긴 리뷰의 고객 수정은 숨김 유지, 삭제 리뷰 재공개 금지. V5 CHECK는 숨김 상태에 숨김 시각·행위자·비공백 사유가 모두 존재하도록 하고, 숨김 해제 시 현재 숨김 필드를 NULL로 정리한다(이력은 감사 로그에 보존). 본인·COMPLETED 교차 테이블 검증은 서비스에서 시행. 공개 조회 조인 성능 실측 후 인덱스 추가.

### 4.17 management_audit_logs — 관리 변경 감사 이력 (AUTH-03, ADM-01, REV-02, ADR-06)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 감사 이력 |
| actor_id | BIGINT | NN, FK users.id | OWNER/ADMIN |
| action | VARCHAR(50) | NN | 배정/비활성/리뷰 숨김·해제/가격 설정 등 |
| target_type | VARCHAR(30) | NN | 허용 대상 유형 |
| target_id | BIGINT | NN | 유형별 논리 참조 ID |
| before_value | JSONB | NULL | 최소한의 변경 전 데이터 |
| after_value | JSONB | NULL | 최소한의 변경 후 데이터 |
| reason_code | VARCHAR(40) | NULL | 비민감 사유 코드 |
| reason_text | VARCHAR(500) | NULL, CK 비공백 | 실제 변경 사유(ADMIN A48/A50/A55는 서비스 필수) |
| created_at | TIMESTAMPTZ | NN | 활동 시각 |

target_id는 다형 논리 참조이므로 실제 대상 존재/소유권은 서비스에서 확인. 2026-12-24 사용자 승인: ADMIN A48/A50/A55 사유는 공백 정규화 후 1~500자이며 reason_text에 기록한다. 권한·작업별 사유 필수 여부 및 민감정보 제거는 서비스에서 보장한다. V5 CHECK는 JSONB가 객체 또는 SQL NULL인지 검사한다. JSONB는 허용 목록의 상태와 금액만 기록하며 엔티티 전체, 비밀번호, 토큰, 상세 주소, PG 원문 금지. 변경 TX와 같은 TX로 감사 기록 저장. (target_type,target_id,created_at DESC), (actor_id,created_at DESC) 인덱스. 관리자가 로그 수정/삭제하는 기능은 제공하지 않는다.

### 4.18 idempotency_requests — 클라이언트 논리 요청 기록 (ADR-09)

| 컬럼 | 타입 | 제약 | 의미 |
|---|---|---|---|
| id | BIGINT | PK | 요청 기록 |
| actor_id | BIGINT | NN, FK users.id | 요청자 |
| operation | VARCHAR(32) | NN, CK 허용 작업 | ORDER_CREATE/PAYMENT_START/PAYMENT_CONFIRM/ORDER_CANCEL/OWNER_REJECT/PAYMENT_RECONCILE |
| client_key | UUID | NN | Idempotency-Key |
| request_hash | BYTEA | NN | 정규화 요청 및 대상 식별자 다이제스트 |
| order_id | BIGINT | NULL, FK orders.id | 대상/결과 주문 참조 |
| state | VARCHAR(16) | NN, CK IN_PROGRESS/COMPLETED | 논리 처리 상태 |
| outcome_code | VARCHAR(80) | NULL | 확정 작업 결과의 비민감 코드(성공/실패) |
| created_at | TIMESTAMPTZ | NN | 처음 접수 |
| updated_at | TIMESTAMPTZ | NN | 상태 갱신 |

UQ(actor_id,operation,client_key); V4에서 요청 해시의 빈 바이트 배열 금지. 동일 키/다른 입력은 409, 같은 입력은 기존 주문 또는 현재 진행/확정 결과 반환. 기존 키는 토큰 만료와 별도로 해당 요청자의 소유권과 해시를 검사해 안전하게 조회한다. 신규 주문에는 유효 토큰 필수. 주문 생성의 기록과 orders.creation_request_id는 같은 TX에서 연결; 외부 효과 호출 전 선점과 요청/주문 참조를 영속화한다. payment_attempts.idempotency_request_id로 클라이언트 요청과 외부 시도를 연결하고 request_id 및 provider_idempotency_key는 개별 호출 식별에 사용하며 재전송은 새 승인 호출로 이어지지 않는다. 실제 외부 상태 불명확 시 기존 거래 조회/보정으로 복구. 요청의 개인정보·토큰·PG 원문은 기록하지 않는다. 레코드 수명과 실패/복구 상세는 PG 조건 및 구현 테스트 전 확정. 안전한 보존/정리 규칙 확정 전 삭제 금지.

A23 미리보기는 5분 유효한 서버 서명 토큰으로 발급하므로 별도 저장 테이블을 추가하지 않는다. 주문 생성은 토큰·소유권 및 최신 카트/주소/가격 검증을 독립적으로 수행한다.

## 5. 주문·결제 상태

### 5.1 주문 상태

```mermaid
stateDiagram-v2
    [*] --> PENDING: 주문과 READY 결제행 생성
    PENDING --> ACCEPTED: 승인 완료 + OWNER
    PENDING --> CANCELED: 본인 고객 취소
    PENDING --> REJECTED: 승인 완료 + OWNER 거절
    ACCEPTED --> PREPARING: 조리
    PREPARING --> DELIVERING: 가상 배달
    DELIVERING --> COMPLETED: 완료
    CANCELED --> [*]
    REJECTED --> [*]
    COMPLETED --> [*]
```

| 상태 | 필수 조건 |
|---|---|
| PENDING | 결제와 분리한 접수 전 상태, 승인 완료 및 종료 의사 없음일 때 OWNER 접수 가능 |
| ACCEPTED | 현재 PENDING+APPROVED 및 배정 OWNER·경합 확인 |
| PREPARING | ACCEPTED에서만 진입 |
| DELIVERING | PREPARING에서만, 가상 배송 |
| COMPLETED | DELIVERING에서만, completed_at 저장 |
| CANCELED | 본인 PENDING 취소, PG 상태 별도 추적 |
| REJECTED | 배정 OWNER의 승인된 PENDING 거절, PG 취소 연계 |

종료 상태 일반 역전 금지. 종료 의사가 확정된 미확정 승인 주문은 접수 차단, 늦게 승인 확인되면 결제 취소 연계.

### 5.2 결제 상태

```mermaid
stateDiagram-v2
    [*] --> READY
    READY --> APPROVING: 승인 요청
    APPROVING --> APPROVED: 검증 및 DB 반영
    APPROVING --> FAILED: 명시 실패
    APPROVING --> UNKNOWN: 불명확
    UNKNOWN --> APPROVED: 조회로 승인 확인
    UNKNOWN --> FAILED: 조회로 실패 또는 승인 없음 확정
    FAILED --> APPROVING: 안전 재시도
    APPROVED --> CANCEL_PENDING: 승인 취소 연계
    CANCEL_PENDING --> CANCELED: 취소 검증 완료
    CANCEL_PENDING --> CANCEL_FAILED: 명시 실패
    CANCEL_FAILED --> CANCEL_PENDING: 조회 후 허용 재시도
    CANCELED --> [*]
```

| 주문 × 결제 상태 | 의미 |
|---|---|
| PENDING × READY/APPROVING/FAILED/UNKNOWN | 접수 차단 |
| PENDING × APPROVED | 종료 의사/경합 없으면 접수 가능 |
| PENDING × UNKNOWN + 종료 의사 | 접수 차단 및 승인 확인/보정 |
| ACCEPTED/PREPARING/DELIVERING/COMPLETED × APPROVED | 정상 진행/완료 |
| CANCELED/REJECTED × CANCEL_PENDING/CANCEL_FAILED | 주문 종료와 별개로 승인 취소 미처리 |
| CANCELED/REJECTED × CANCELED | 전액 승인 취소 확인 완료 |
| CANCELED × READY/FAILED | 승인 없음 확인, PG 취소 호출 불필요 |

UNKNOWN/미처리 취소는 외부 조회로 확인할 때까지 유지. 주문 취소 의사와 별개로 실제 승인 금액 및 취소 금액을 기록. 교차 테이블 상태 검증 및 이전 상태 전이는 단순 CHECK로 보장되지 않으므로 트랜잭션 및 조건부 갱신으로 강제한다. 정확한 외부 코드 매핑과 만료는 PG 계약 확인 후 확정.

## 6. 음식점별 배달비·최소 주문금액 및 스냅샷

```text
line_amount = 서버 현재 단가 × 주문 수량
subtotal_amount = 모든 주문 항목 금액의 합
최소금액 검증 = subtotal_amount >= restaurants.minimum_order_amount (확정)
total_amount = subtotal_amount + restaurants.delivery_fee
```

가상 예시: 메뉴 8,000원 × 2개, 최소금액 15,000원, 배달비 2,000원이면 상품 합계 16,000원, 결제 총액 18,000원. 상품 합계가 14,000원이면 배달비를 더하기 전 최소금액 검사에서 주문 차단한다. 배달비·최소금액 0원 설정 허용, 금액 상한은 ADR-11 기준. 총액 100만원 초과 주문 생성 금지.

| 원본 변경 | 신규 주문 검토 | 기존 주문 |
|---|---|---|
| 메뉴 가격·이름 | 최신 값 표시/재확인 | unit_price/name_snapshot 유지 |
| 배달비 | 최신 음식점 설정 반영 | delivery_fee_snapshot 유지 |
| 최소금액 | 최신 금액으로 조건 검증 | minimum_order_amount_snapshot 유지 |
| 주소 | 최신 선택 가능 주소 | 주소 스냅샷 유지 |
| 비활성/품절 | 신규 주문 제한 | 이전 주문 이력 그대로 |

주문 생성 시 카트 버전·주소 소유·메뉴 소속/활성·수량·가격·음식점 설정을 재검증하고 스냅샷을 한 TX로 적재한다. 생성한 주문의 테스트 결제 금액은 서버 저장 합계를 사용한다.

승인 완료 뒤 카트 정리는 주문에 저장한 source_cart_item_id/version과 현재 행이 동일한 경우만 해당 사용 항목을 삭제하는 제안이다. 결제 진행 중 변경한 새 항목이나 수량을 덮어쓰지 않는다. 실패/취소일 때 기존 장바구니를 유지하며 사용자가 변경한 내용을 되돌리지 않는다. 삭제와 승인 반영의 TX 및 복구 경계는 구현에서 검증.

## 7. 트랜잭션 및 동시성 설계

### 7.1 인증 갱신

```mermaid
sequenceDiagram
    actor C as 브라우저
    participant S as Auth
    participant D as PostgreSQL
    C->>S: Refresh 쿠키 갱신 요청
    S->>D: 토큰 해시 및 세션/사용자 검증
    alt 유효
        S->>D: 이전 토큰 소비 + 새 해시 및 세션 갱신 TX
        D-->>S: 커밋
        S-->>C: Access Token + 새 Refresh 쿠키
    else 만료/폐기/재사용
        S->>D: 확정 정책에 따른 상태 폐기 등
        S-->>C: 갱신 실패 / 재로그인
    end
```

DB 커밋 실패 시 성공으로 표시하지 않는다. TTL/동시 탭·쿠키 및 CSRF·회전/재사용 대응의 구체 정책은 API/보안 설계 확정.

### 7.2 결제 외부 호출 TX 분리

```mermaid
flowchart TD
    A["주문 제출"] --> B["TX1 주문·항목·상태이력·READY 결제행"]
    B --> C["TX2 상태 선점 및 승인 시도 기록"]
    C --> D["외부 테스트 PG 승인 호출"]
    D --> E{"실제 승인 결과 검증"}
    E -->|승인 확인| F["TX3 APPROVED 및 승인 참조 저장"]
    E -->|명시 실패| G["FAILED 기록"]
    E -->|불명확 또는 DB 반영 실패| H["시도 STARTED / UNKNOWN 추적"]
    H --> I["별도 조회 시도 및 PG 조회"]
    I --> J{"거래 확인"}
    J -->|승인 확인| F
    J -->|실패 확정| G
    J -->|미확정| H
    F --> K{"종료 의사 확인"}
    K -->|없음| L["PENDING 주문 접수 가능"]
    K -->|있음| M["접수 차단 + 취소 요청 영속화 및 호출"]
    M --> N["취소 결과 검증 및 상태 반영"]
```

외부 호출 전 시도 기록을 영속 저장하고 식별자 기반 조회를 통해 승인/취소 응답 유실 및 DB 반영 실패를 복구한다. 외부 PG의 승인과 DB TX는 원자적이지 않으므로 장시간 DB 락으로 해결하지 않는다. UNKNOWN/CANCEL_PENDING 또는 오래된 STARTED를 복구 대상으로 유지, 미확정 상태 성공 표시 금지. PG가 주문번호/거래 식별자 조회를 지원하는지 실제 연동 전 확인한다.

| 위험 | DB 제약 | 서비스/트랜잭션 |
|---|---|---|
| 이메일 중복 | email UQ | 정규화·충돌 응답 |
| 중복 OWNER 배정 | 양방향 PK/UQ | 역할·활성·통제 배정 |
| 장바구니 혼합 | 복합 FK, 항목 UQ | 교체 확인, 버전 증가 |
| 중복 주문 | 고객+제출키 UQ, 동일 카트/버전 미종료 부분 UQ | 요청 비교, 기존 상태 조회 |
| 단가·금액 조작 | 행 간 금액 CK | 서버 재계산 및 최저금액 검사 |
| 접수/취소 경합 | orders.version 및 조건부 변경 | 결제·종료 의사와 현재 상태 검사, 이력 동일 TX |
| 결제 중복 | 주문 UQ, 승인 참조 UQ, 요청 UQ | 기존 시도 상태 선점, 확인 전 재시도 금지 |
| 리뷰 중복 | order_id UQ | 본인 완료 주문 확인 |
| 삭제·숨김 리뷰 | 상태 및 UQ | 공개 목록/수/평균 같은 조건 |
| 원본 삭제 | FK/논리 상태 | 신규 사용 차단, 스냅샷 이력 보존 |

## 8. 인덱스와 조회 패턴

| 테이블 | PK/UQ 외 후보 | 용도 |
|---|---|---|
| users | (role,is_active,id) | 회원 관리 |
| refresh_sessions | (user_id,revoked_at), expires_at | 세션 및 만료 |
| refresh_tokens | (session_id,issued_at DESC) | 회전 이력 |
| categories | (is_active,display_order,id) | 공개 분류 |
| restaurants | (is_active,category_id,name,id) | 검색·분류·목록 |
| restaurant_owners | PK/UQ 사용 | 배정 확인 |
| addresses | (user_id,deleted_at,id) | 본인 주소 |
| menus | (restaurant_id,is_active,is_sold_out,id) | 공개/관리 메뉴 |
| carts | user_id UQ 및 복합 참조 | 본인 카트 |
| cart_items | (menu_id,restaurant_id) | 메뉴 참조 |
| orders | (customer_id,created_at DESC,id), (restaurant_id,status,created_at DESC,id), (status,created_at DESC) | 고객/OWNER/ADMIN 주문 |
| order_items | (menu_id,restaurant_id) | 원본 메뉴 참조 |
| order_status_history | (order_id,changed_at,id) | 주문 이력 |
| payments | (status,updated_at,id) | 미처리 결제 |
| payment_attempts | (payment_id,operation,started_at DESC,id), (result,started_at) | 조회/보정 |
| reviews | order_id UQ, 조인 측정 후 필요 시 공개 부분 인덱스 | 리뷰·평점 |
| management_audit_logs | (target_type,target_id,created_at DESC), (actor_id,created_at DESC) | 대상·행위자 이력 |

일반 B-tree에 선두 와일드카드 부분 검색 최적화를 기대하지 않는다. 초기 규모에서 검색/조인/집계 비용을 측정한 뒤 필요 시 pg_trgm, 검색엔진 등의 추가 기술을 검토한다. PostgreSQL FK 참조 컬럼의 커버리지와 인덱스 쓰기 비용을 확인하고 중복 생성하지 않는다. 기준선 측정 전 성능 SLA를 보장하지 않는다.

## 9. 데이터 보존·시드·Flyway

| 영역 | 정책 |
|---|---|
| 회원/음식점/메뉴 | 비활성 우선, 진행 주문·불명확 결제와 충돌하는 회원/음식점 비활성화 금지 |
| 주소 | 논리 삭제 제안, 신규 선택 제외, 주문 스냅샷 보존 |
| 카트 | 일시적 항목만 삭제; 거래 참조 카트 행 및 추적값 보존 |
| 주문·항목·상태 이력 | 보존; 관리자 임의 수정 금지 |
| 결제·시도 | 가상 거래/TEST 추적 및 복구, 민감 원문 금지 |
| 리뷰 | 삭제되어도 order_id UQ 보존 |
| 토큰/감사 이력 | 최소한의 검증/감사 기록, 보존 기간과 만료 처리 후속 확정 |

기존 조정 가능 시드 규모: 가상 고객 30, 음식점 20, 메뉴 약 200, 주문 약 300, 리뷰 약 150. OWNER/ADMIN 가상 계정은 기능 검증에 필요한 수로 구성하며 OWNER 양방향 1:1 및 대표 카테고리 1개를 준수. 음식점별 배달비/최소금액은 다양한 가상 값으로 구성, 주문 스냅샷/상태/결제/리뷰 제약 충족. 시드 주문 생성은 SIMULATED이며 실제 외부 PG를 대량 호출하지 않는다.

마이그레이션 구현 순서(제안):
1. users, refresh_sessions, refresh_tokens
2. categories, restaurants, restaurant_owners, addresses, menus
3. carts, cart_items, orders, order_items, order_status_history
4. payments, idempotency_requests, payment_attempts
5. reviews, management_audit_logs, 추가 제약/인덱스
6. 환경별 Seed 및 Fixture

V1__create_auth_tables.sql 작성 및 격리 PostgreSQL 18.7 Testcontainers 적용·검증 완료(테스트 5/5 통과, 2026-12-24): users, refresh_sessions, refresh_tokens. 개발 및 통합 DB에는 미적용. V2__create_restaurant_tables.sql 작성 및 격리 PostgreSQL 18.7 Testcontainers 적용·검증 완료(테스트 7/7, 전체 회귀 15/15 통과, 2026-12-24): categories, restaurants, restaurant_owners, addresses, menus. V1 체크섬 유지. 개발 및 통합 DB에는 미적용. V3__create_cart_and_order_tables.sql 작성 및 격리 PostgreSQL 18.7 Testcontainers 적용·검증 완료(테스트 10/10, 전체 회귀 25/25 통과, 2026-12-24): carts, cart_items, orders, order_items, order_status_history. V1/V2 체크섬 유지. 개발 및 통합 DB에는 미적용. V4__create_payment_tables.sql 작성 및 격리 PostgreSQL 18.7 Testcontainers 적용·검증 완료(테스트 10/10, 전체 회귀 35/35 통과, 2026-12-24): payments, idempotency_requests, payment_attempts. V1~V3 체크섬 유지. 개발 및 통합 DB에는 미적용. V5__create_review_and_audit_tables.sql 작성 및 격리 PostgreSQL 18.7 Testcontainers 적용·검증 완료(테스트 8/8, 전체 회귀 43/43 통과, 2026-12-24): reviews, management_audit_logs. V1~V4 체크섬 유지. 전체 18개 테이블·189개 컬럼의 이름과 SQL 타입이 ERD와 일치. 개발 및 통합 DB에는 미적용. 후속 번호 및 PostgreSQL/JPA 타입 호환성은 구현 및 테스트에서 확인한다. 2026-12-24 후속 적용: 사용자 Mac 일반 터미널에서 foodorder-local(127.0.0.1:5433)에 V1~V5 적용 및 검증 성공(5개 성공 이력, 도메인 테이블 18개, 컬럼 189개). 위 미적용 문구는 단계별 격리 테스트 시점의 기록이다. 통합 DB는 미적용 유지. 이미 적용된 migration 수정, Local DB 자동 삭제/초기화 금지. 시드 idempotency 및 Test/Local 데이터 분리.

## 10. 요구사항 연결 및 검증 기준

| 요구사항 | 주요 테이블 | 목표 |
|---|---|---|
| AUTH-01~03,USER-01 | users,refresh_sessions,refresh_tokens,restaurant_owners | 가입·권한·세션 갱신/폐기 |
| ADDR-01 | addresses,orders | 소유권/주소 스냅샷 |
| REST-01~02,MENU-01 | categories,restaurants,menus,reviews | 카테고리·활성 공개 |
| CART-01 | carts,cart_items,menus,restaurants | 한 음식점·수량·교체 |
| ORD-01~02,ADR-06/09 | orders,order_items,order_status_history,idempotency_requests | 계산·최소금액·배달비·전이·스냅샷 |
| PAY-01~02 | payments,payment_attempts,orders,idempotency_requests | 테스트 승인·실패·취소·조회 |
| OWN-01~03 | restaurant_owners,menus,restaurants,orders,management_audit_logs | 1:1 배정·주문·설정 |
| REV-01~02 | reviews,orders,management_audit_logs | 완료 주문 리뷰 평생 하나/공개·삭제 |
| ADM-01~02 | users,restaurants,orders,payments,reviews,audit | 관리 및 기본 통계 |
| DATA-01,UI-01 | 전체 | 재현 가능한 시드 및 상태 반영 |
| OPT-01,EXP-01 | 후속 설계 | 채택 전 선반영 금지 |

| ID | 테스트 사례 | 기대 결과 |
|---|---|---|
| DBT-01 | 동일 이메일 동시 등록 | 한 계정 |
| DBT-02 | 토큰 동시 갱신·폐기 세션 | 확정 회전/보안 정책, 폐기 세션 거절 |
| DBT-03 | OWNER에 음식점 두 곳/음식점에 OWNER 두 명 | DB 유일성 위반/권한 제한 |
| DBT-04 | 타 음식점 메뉴 카트 추가, 잘못된 카테고리 | FK·복합 FK/서비스 차단 |
| DBT-05 | 0·음수·범위 초과 수량, 음수 배달비/최소금액 | 검증/CK 거절 |
| DBT-06 | 상품 합계 최소금액 미달, 배달비 변경 | 신규 주문 차단 또는 최신 조건 재확인 |
| DBT-07 | 타인 카트/주소 | 복합 FK·소유권 거절 |
| DBT-08 | 중복 제출 키/동일 카트 버전 미종료 | 한 주문/충돌 |
| DBT-09 | 메뉴·주소·배달비·최소금액 변경 | 과거 스냅샷 보존 |
| DBT-10 | 접수/취소 동시 요청 | 한 상태 전이, 이력 일치 |
| DBT-11 | 중복 승인·취소·응답 유실·DB 저장 실패 | 재조회/보정, 중복 처리 방지 |
| DBT-12 | 타인/미완료 주문 및 동시 리뷰 생성 | 거절 또는 하나만 생성 |
| DBT-13 | 삭제 후 재작성, 숨김 후 수정 | 재작성 불가, 숨김/평점 일치 |
| DBT-14 | DB 재시작 및 시드 재실행 | 데이터 보존, 중복 없음 |
| DBT-15 | DB/로그 민감 데이터 검사 | 카드·키·비밀번호/토큰 원문 없음 |

DBT는 예정 테스트 ID이며 실행·통과 증빙은 아니다. TEST_PLAN에서 실행 방식 및 결과를 연결한다.

## 11. 남은 사용자/구현 결정 및 다음 작업

| 항목 | 결정 필요 |
|---|---|
| 인증 | Refresh 구체 형식·쿠키 속성/동시 탭·재사용 대응; TTL/회전/CSRF/폐기 세션 Access 차단 확정 |
| 가격/입력 | ADR-11 금액/수량 상한 확정; 비밀번호 바이트 제한 및 PG 상한 검증 |
| 계정·배정·비활성 | 미배정 OWNER·음식점 준비 상태, 재배정/비활성 권한 및 진행 중 거래 충돌 |
| 외부 API | 주소/PG 제공업체·식별자 길이·조회/멱등/취소·만료/웹훅 |
| 결제 복구 | 미확정 주문 종료 시점, 안전한 재시도, 보정 실행 주체 및 이중 외부 거래 예외 기록 |
| 리뷰 | 본문 선택/최대 1000자, 사유/버전 필수 및 재작성 금지 확정; 사유 노출 범위 검토 |
| 기술 | 실제 PostgreSQL/JPA 타입·버전, Flyway DDL, 인덱스/경합 테스트 |

API.md에서는 HTTP 엔드포인트·요청/응답·인증·역할·검증·오류·동시성 계약을 설계한다. 음식점별 배달비/최소 주문금액 조회·설정 및 주문 최소금액 검증을 명시하고, 2026-12-24 정합성 검토에서 기존 문서 및 ADR-08~11을 반영했다. 이 파일은 설계 기준이며 첫 인증 SQL은 격리 Testcontainers에서 적용·테스트 5/5 통과했다. 개발/통합 DB에는 아직 적용하지 않았다. V2 음식점 관련 SQL도 격리 Testcontainers 적용·테스트 7/7 및 전체 회귀 15/15 통과했다. 나머지 도메인 DB·테이블 및 외부 PG 연결은 미구현이다. Mermaid 도식과 실제 DDL 호환성은 구현 환경에서 검증한다.
