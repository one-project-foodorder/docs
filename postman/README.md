# FoodOrder Auth Postman 검증

- 대상: 127.0.0.1:8081 FoodOrder 통합 Compose만. A01~A07 정상/실패 경로.
- 실제 검증된 호환 JSON: `auth-postman-local.postman_collection.json` (v2.1). Git-native v3 원본은 `collections/foodorder-auth/`이며 동일 요청과 assertion으로 준비했다. v3 전용 CLI lint는 NOT_RUN.
- 실행: Postman Desktop Local View에서 JSON Import → Collection Run → Functional / Local, Iterations 1. Cookie Jar는 켠다. Keep variable values를 끄고 Turn off logs during run을 켠다. 가능하면 Save cookies after collection run / Persist responses for a session도 끈다. 12.39.6 Local View에서는 두 옵션이 비활성화되어 세션 내 응답/쿠키 저장 기본값을 변경하지 못했다. 실제 계정/서비스 데이터는 사용하지 않으며 결과/쿠키/토큰을 공유하거나 내보내지 않는다. 다른 서비스 쿠키는 삭제하지 않는다.
- 2026-12-26 Mac mini Postman Desktop 12.39.6 Local Runner: 요청 16개, assertion 33/33 PASS, 실패/오류/건너뜀 0, 1회 실행 1.293초. 마지막 로그아웃에서 Refresh 삭제와 이후 인증 차단 확인. Python HTTP smoke 64개와 별도 증빙.
- 런타임 난수 이메일/비밀번호 및 토큰은 pm.variables에만 저장하고 종료 시 제거한다. 매 실행은 example.invalid 가상 CUSTOMER 한 명을 만들고 로그아웃한다. 테스트 계정 및 세션 이력을 삭제하지 않는다.
- Postman Local View가 생성한 `.postman/` 및 `postman/` 하위 파일은 로컬 실행용으로 Git 제외한다. Cloud Push/Pull은 실행하지 않는다.
