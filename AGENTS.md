## 한눈·해요 공통 개발 기준 (작업 전 필수 참조)

- 모든 신규 개발·수정·검토 작업을 시작하기 전에 [중앙 AGENTS.md](https://github.com/softm/hannun-development-standards/blob/main/AGENTS.md), [COMMON-LIBRARIES.md](https://github.com/softm/hannun-development-standards/blob/main/COMMON-LIBRARIES.md), [library-inventory.json](https://github.com/softm/hannun-development-standards/blob/main/library-inventory.json), [WEB-MAP.md](https://github.com/softm/hannun-development-standards/blob/main/WEB-MAP.md) 및 해당 분야의 세부 지침을 우선 확인한다.
- 대상 서비스 최신 main과 현재 적용된 공통 라이브러리의 실제 버전/commit, 공개 API, 호환성 및 중복 구현을 먼저 확인한다. 재사용 기능은 독립 공통 모듈을 우선 사용하며 전체 앱 템플릿이나 공통 소스를 복제하지 않는다.
- 중앙 기준을 접근할 수 없으면 해당 사실을 기록하고 기존 pin과 서비스 동작을 유지한다. 사용자 최신 지시 및 서비스별 승인된 예외를 우선하며 고유 기능·데이터·테마·운영 설정은 보존한다.
- 공통 라이브러리 변경은 호환성, 고정 버전, 검증 및 롤백을 기록한다. main 병합·운영 배포·릴리스·앱 게시·광고/인증 변경은 별도 요청 범위에서만 수행한다.

# 상속한눈 개발 기준

- 사용자 입력의 재산·채무·가족관계·백업을 저장소, 로그, 분석 도구, 외부 API로 전송하지 않는다.
- 최초 상태는 빈 자료이며 메모리에서 동작한다. 기기 저장은 사용자가 비밀번호를 설정한 경우에만 암호화한다.
- 미확인 금액은 null이며 0원과 구분한다. 누락된 입력으로 세금 0원을 확정하지 않는다.
- 계산은 적용 조건, 제외 항목, 기준일과 공식 출처를 함께 표시한다. 법정 기한의 휴일·개별 예외를 미반영한 날짜는 참고 날짜로 표시한다.
- 계산 로직·암호화·가져오기 검증 변경 시 관련 경계 사례 테스트를 수행한다.
- 기능 수정 후 npm test, npm run check, npm run build를 실행한다.
- 법령이나 공식 안내를 바꾸면 src/domain.js와 data/sources.json의 근거·확인일을 함께 검토한다.
- 자동 수집하지 않는 기능에 수집 완료·실시간 연동 같은 표시를 만들지 않는다.
- GitHub Actions artifact 보관은 1일, 불필요한 캐시 업로드는 사용하지 않는다.
- Android 앱 전체를 복제하지 않는다. 반복 기능은 독립 공통 라이브러리로 관리한다.
- 인앱 업데이트는 hannun-in-app-update-android를 사용한다.
- 공통 AdMob은 하단 컴팩트 네이티브(실패 시 같은 지면 적응형 배너), 시간 기반 전면, 종료 확인창 300×250 광고를 사용한다.
- UMP, 개인정보 설정, 생명주기, 실패 시 빈 공간 제거와 Debug 테스트 광고를 지킨다. 앱·지면별 운영 ID를 다른 앱에서 복사하지 않는다.
- Android 네이티브 AdMob은 User-Agent에 AdMobNative/1을 사용하고 웹 AdFit 요청·빈 컨테이너를 차단한다.
- AdFit을 공통 필수 지면으로 넣지 않는다. 본 웹 버전에는 웹 광고·추적 스크립트가 없다.
- 금전·비밀번호 입력이나 백업 복원 중 전면광고가 끼어들지 않도록 Android에 최소 상태만 전달한다.
