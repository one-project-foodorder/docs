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
