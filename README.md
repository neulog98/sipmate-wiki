# 한모금 (SipMate) — 기술 위키

모임 참여자끼리 스스로 정한 음주량과 입력한 기록을 공유하는 모바일 서비스의 기술 문서입니다. 실제 혈중알코올농도, 안전 음주량이나 운전 가능 여부는 판단하지 않습니다.

## 서버·인프라 문서

| 문서 | 내용 |
|---|---|
| [서버 및 인프라 아키텍처](docs/server-architecture.md) | Supabase 구성, 컴포넌트별 역할, 네트워크·인증·데이터 흐름 |
| [API 및 데이터베이스 설계](docs/api-database.md) | REST API, ERD, 트랜잭션, 세션 정책, 대리 기록·알림 |
| [배포 및 운영 가이드](docs/deployment-operations.md) | 환경 분리, CI/CD, 시크릿 관리, 모니터링, 장애 대응 |

## 검증 기준 (2026-12-31)

- 서버·iOS 소스: [sipmate-ios](https://github.com/neulog98/sipmate-ios), 기준 커밋 `ba57b6b80f49bb52bac305af4d518cdd4cb4ac89`
- Android 소스: [sipmate-aos](https://github.com/neulog98/sipmate-aos), 기준 커밋 `1cfeb90b8dc0f85d5c2a36f9e75a588a670216ef`
- 서버는 iOS 저장소의 `supabase-backend/`에서 관리한다. 별도 API 서버 저장소 또는 별도 EC2 운영은 현재 구성에 없다.
- 스테이징 v2 모임 API는 기존 배포·테스트 이력이 있다. 새 멤버 상세/대리 기록/APNs 기능은 main 병합 및 CI 검증 완료, 스테이징 DB·Edge 배포 및 API smoke 통과, 실기기와 실제 APNs 검증 전이다. 이번 운영 배포는 하지 않았다.

- 신규 모임 기록 연장: [iOS·서버 PR #12](https://github.com/neulog98/sipmate-ios/pull/12), [Android PR #4](https://github.com/neulog98/sipmate-aos/pull/4). 원래 12시간 종료, 최초 방장에게 10시간 이후 1회 6시간 연장 선택. 코드 PR CI 성공 ([iOS 및 서버](https://github.com/neulog98/sipmate-ios/actions/runs/52886108901), [Android](https://github.com/neulog98/sipmate-aos/actions/runs/52886338148)); main 병합 및 스테이징 DB·Edge 배포 완료, 실기기 QA 대기. 운영 배포 없음.

> 설계, 코드 반영, CI 통과, 실제 서버 배포·운영이라는 단계를 구분한다. 문서에는 계정 정보, 프로젝트 주소 원문, API 키, 토큰, 비밀번호, 사용자 데이터 또는 실제 로그를 넣지 않는다.
