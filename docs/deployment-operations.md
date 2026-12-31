# 배포 및 운영 가이드

[위키 홈](../README.md) · [서버 아키텍처](server-architecture.md) · [API 및 DB](api-database.md)

## 1. 환경 구성과 배포 상태

```mermaid
flowchart LR
  SRC["GitHub: sipmate-ios<br/>supabase-backend"] --> CHECK["PR 검증<br/>SQL/RPC + 앱 unsigned build"]
  CHECK --> MAIN["main"]
  MAIN -->|"승인 후 별도 DB / Edge 배포"| STG["Supabase Staging<br/>West EU (Ireland) · 별도 DB / 키"]
  MAIN -.->|"실기기 QA 및 운영 승인 이후"| PROD["Supabase Production<br/>리전 미확인 · 별도 DB / 키"]
  IOS["TestFlight IPA"] --> STG
  AOS["Play Internal AAB"] --> STG
  STORE["운영 스토어 앱 (별도 승인)"] -.-> PROD
```

| 항목 | Staging | Production |
|---|---|---|
| Supabase | 별도 테스트 프로젝트 | 별도 운영 프로젝트 |
| DB·인증 토큰·시크릿 | 운영과 독립 | 테스트 값과 독립 |
| 앱 API 주소 | Actions Variable을 빌드에 삽입 | 운영 릴리즈 승인 후 설정 |
| 배포 대상 | TestFlight, Play 내부 테스트 | App Store / Google Play 운영 |
| 현재 | 멤버 기능·방 수명 DB 및 Edge 배포, API smoke 통과 | 변경하지 않음 |

프로젝트 주소 자체는 클라이언트 빌드에 들어가는 네트워크 주소이지 인증 비밀키가 아니다. 이 문서에는 환경별 실제 주소와 프로젝트 식별자를 쓰지 않는다. 값은 승인된 별도 저장소·환경 변수에서 확인한다.

**2026-12-31 12시대 KST:** 스테이징에 멤버 기능 및 방 수명 SQL 두 건을 순서대로 Dashboard에서 적용하고 `sipmate` Edge Function을 최신 main 소스로 업데이트했다. 두 RPC의 service_role 전용 권한, JWT legacy 검증 OFF 유지, `/health` 200, synthetic room 두 참여자 간 동의·대리 기록·중복 방지·기록자 식별·취소 동기화, 10시간 전 연장 거절 및 비방장 거절을 확인했다. 실제 10시간 경과 후 연장 및 기기 알림은 실기기 검증 전이다. [iOS TestFlight #10](https://github.com/neulog98/sipmate-ios/actions/runs/52891338975) 서명 IPA 생성 및 App Store Connect 업로드 단계 성공(Apple 처리 및 실기기 설치 미확인), [Android main debug APK](https://github.com/neulog98/sipmate-aos/actions/runs/52886945820) 성공. Android Play 서명 시크릿 미등록 및 최초 AAB 업로드 미확인. Android FCM 수신 구현 완료, 실기기 수신 및 APNs/FCM 실제 전송 검증 전. 운영 환경은 변경하지 않았다.

### 2026-12-31 추가 절주 알림 연동

- [서버 PR #13](https://github.com/neulog98/sipmate-ios/pull/13) 및 [Android PR #5](https://github.com/neulog98/sipmate-aos/pull/5) main 병합, [SQL/OAuth·APNs/FCM 회귀 CI](https://github.com/neulog98/sipmate-ios/actions/runs/52896277573) 및 [Android CI](https://github.com/neulog98/sipmate-aos/actions/runs/52896186287) 통과.
- 스테이징 DB에 `20261231123000_sipmate_fcm.sql` 적용, Edge Function 재배포. 합성 방에서 FCM 수신 동의·해제와 토큰 미노출을 실제 API로 확인. APNs 등록은 환경 설정 누락으로 503(발송하지 않음), 실기기 양방향 전달은 미검증.
- iOS [TestFlight #11](https://github.com/neulog98/sipmate-ios/actions/runs/52896669158) 업로드 성공. 빌드 로그에서 `aps-environment=production` entitlement 확인. Apple 처리/실기기 수신 여부 별도 검증.
- Android 서명 Secret 4개 존재 확인. `SIPMATE_GOOGLE_SERVICES_JSON_B64` 미등록으로 [main CI](https://github.com/neulog98/sipmate-aos/actions/runs/52896741288) 실패. 등록 후 재실행 및 Play 최초 실제 서명 AAB 수동 업로드 필요. PR에서 임시 설정 및 테스트 키를 사용한 빌드는 배포용이 아니다.
- FCM 발송: 별도 테스트 Firebase 프로젝트, 서비스 계정 JSON은 Supabase 서버 Secret `SIPMATE_FCM_SERVICE_ACCOUNT_JSON`으로만 보관, 단기 OAuth scope `firebase.messaging`, FCM HTTP v1. 수신 앱 구성 파일은 Android Actions Secret `SIPMATE_GOOGLE_SERVICES_JSON_B64`에서 빌드 때 주입하며 서버 키는 앱에 넣지 않는다. 기기 수신 설정은 명시적 opt-in, 기본 OFF이며 탈퇴/변경 시 기기 로컬 수신도 제한한다.
- 운영은 변경하지 않았다. 원격 알림 사용 시 수신 토큰·표시 닉네임 및 모임 식별자 처리에 맞춰 정책 업데이트 및 실기기 QA 필요.

## 2. CI/CD 및 서버 마이그레이션

### 신규 모임 기록 연장 기능 (스테이징 배포 완료)

- [iOS·서버 PR #12](https://github.com/neulog98/sipmate-ios/pull/12), [Android PR #4](https://github.com/neulog98/sipmate-aos/pull/4). [iOS 및 서버 CI](https://github.com/neulog98/sipmate-ios/actions/runs/52886108901) 8/8 DB/RPC 테스트 및 앱/위젯 빌드·수명 계산 회귀 검증, [Android CI](https://github.com/neulog98/sipmate-aos/actions/runs/52886338148) JVM 수명 계산 테스트·debug APK·mock Play 업로드 및 임시 키 서명 AAB 성공. 두 앱 및 서버 PR은 main에 병합되었다. 코드 병합·스테이징 배포·실제 기기 검증은 각각 독립 단계이다. 신규 스테이징 마이그레이션은 수동 SQL Editor로 적용 완료했으며 운영 변경은 하지 않았다.
- 일회성 연장 로컬 알림은 호환 방 최초 방장만 서버 제공 10시간 시점 기준으로 예약. iOS UserNotifications, Android AlarmManager의 inexact alarm. 알림 권한 미허용, OS 절전/지연, Android 강제 종료·재부팅의 경우 정확한 전달 시각을 보장하지 않으며 앱 내 카운트다운 및 연장 선택을 사용한다. 호환 클라이언트는 서버 응답 시간을 monotonic 기기 시계에 맞춰 종료 시각을 표시하되 실제 연장 권한·시각은 서버가 판단한다.
- 앱에서 연장하지 않음을 선택하면 현재 안내를 접고 기존 종료 시각을 유지한다. 최초 종료 전 재선택 가능. 연장/탈퇴/최종 만료 확인 시 기기 예약 및 관련 알림을 취소한다. 서버에서 원격 푸시를 예약하는 cron 및 FCM은 도입하지 않았다.
- 신규 라이프사이클 마이그레이션을 **스테이징**에 먼저 적용한 뒤 Edge를 배포한다. 이전 멤버 기능 마이그레이션도 선행되어야 한다. 실제 주소/키는 문서에 기록하지 않는다.
- 실기기 QA: 10시간 전후, 12시간 종료, 한 번 연장 후 18시간 종료, 동시·중복 요청, 최초 방장 탈퇴 및 좌석 재사용, 구버전·기존 방 호환, 알림 허용/거절/절전/재부팅, 연결 실패 후 기존 세션 보존. 시간 가속은 로컬 테스트 DB에서만 수행한다.

### 앱 배포 자동화 (구현 완료)

```mermaid
flowchart TD
  PR["Pull request"] --> IOSCI["iOS: 작업 순서·위젯 회귀 + DB/RPC + unsigned build"]
  PR --> AOSCI["Android: Debug APK + 내부 업로드 mock + 임시 키 AAB 검증"]
  IOSCI -->|성공| MAIN["main 병합"]
  AOSCI -->|성공| MAIN
  MAIN --> MANUAL["수동 workflow_dispatch"]
  MANUAL --> SIGN["환경 설정 확인 및 서명 빌드"]
  SIGN --> ART["IPA / AAB Artifact"]
  ART -->|upload 승인| T["TestFlight / Play Internal"]
```

- iOS: XcodeGen, Xcode 빌드 및 배포 서명, IPA artifact, 선택적 App Store Connect 업로드.
- Android: Gradle release AAB, upload key 서명 검증, 선택적 Google Play Internal 업로드. 최초 Play Console 업로드 및 등록 키 확인이 선행되어야 한다.
- 실제 기능 테스트 전 스테이징 API에 연결된 빌드를 사용한다. CI 성공과 배포/실기기 정상 수신은 별개다.
- [iOS 신규 검증](https://github.com/neulog98/sipmate-ios/actions/runs/52876899687): SQL/RPC 및 mock APNs 포함 7개 서버 테스트와 앱·위젯 unsigned compile 성공.
- [Android 신규 검증](https://github.com/neulog98/sipmate-aos/actions/runs/52876666451): debug APK, mock Play 업로드, 임시 키 서명 AAB 검증 성공.

### 서버 배포 절차 (수동, 별도 승인 후 수행)

1. 현재 대상 프로젝트 및 배포된 Edge Function revision, DB migration history와 원본 SQL 스키마의 일치 여부 확인. 초기 SQL을 이미 적용한 환경에 그대로 재실행하지 않는다.
2. `sipmate-ios/supabase-backend` 디렉터리에서 해당 **스테이징** 프로젝트 링크를 검증한 후 dry-run.
3. 새로운 DB migration을 먼저 적용하고 RPC와 권한 검증. 이후 Edge Function 배포 (순서가 뒤바뀌면 새 RPC를 찾지 못하는 장애 위험).
4. `GET /health`로 Edge 접근 확인. 실제 DB 연동은 신규 synthetic room 및 테스트 기기의 생성/참여/조회/기록/취소 및 동의 검증으로 확인한다.
5. 앱 구버전과 신버전 호환(추가 JSON 필드, 신규 기능 플래그)을 확인한다.
6. 스테이징 실기기 QA, 로그/오류율 검증 완료 후 운영 승인 여부 판단. DB 마이그레이션은 데이터 보존 및 복구 계획 먼저 마련. 운영 데이터 강제 삭제, 초기화 또는 단순 rollback을 실행하지 않는다.

CLI 예시 (값은 예시이며 실제 환경에서 이 문서를 그대로 실행하지 않는다):

```bash
cd supabase-backend
supabase link --project-ref <staging-project-ref>
supabase db push --dry-run
# 검토 및 승인 후에만
supabase db push
supabase functions deploy sipmate --project-ref <staging-project-ref>
```

Supabase CLI로 전환할 때 기존 Dashboard 수동 반영 이력과 마이그레이션 이력을 먼저 정합화한다. 서버 자동화는 현재 구축되지 않았으며, 향후 환경 승인·자격 분리·dry-run 검증을 포함한 CI/CD를 별도로 설계한다.

## 3. Secret 및 접근 제어

| 위치 | 관리 대상 |
|---|---|
| GitHub Actions Variables | 스테이징 API Base URL, 빌드 환경 설정 |
| GitHub Actions Secrets | iOS 배포 인증서/프로파일/ASC 업로드 인증 정보, Android 서명 및 Play 업로드 서비스 계정 |
| Supabase Project Secrets | 서버 전용 APNs 제공자 인증 정보(신규, 실제 값은 미설정/검증 전), 필요한 환경별 서버 시크릿 |
| OS secure storage | 앱별 세션 인증 토큰 (iOS Keychain, Android Keystore 기반 저장소) |
| PostgreSQL | 세션 토큰 해시, 권한 제한된 참여 정보, 신규 푸시 토큰 |

환경별 키 분리, 최소 권한, 로그·Git·앱 binary 내 서버 시크릿 금지가 원칙이다. API Base URL과 APNs의 production/sandbox 구분은 서로 다른 의미다. TestFlight는 스테이징 DB 연결이더라도 배포 서명의 APNs 환경은 production이다.

### 신규 iOS 푸시 준비

- Apple Developer에서 앱 App ID의 Push Notifications capability 설정 후 App Store 앱 provisioning profile 재발급. 위젯용 프로파일은 별개.
- APNs 제공자 인증 키는 App Store Connect 업로드 인증 키와 다른 용도다. 별도 승인된 환경에 등록하고 원문을 Git·위키에 넣지 않는다.
- 새로운 스테이징 Edge Function과 데이터베이스 검증 후 실제 TestFlight 두 기기에서 수신 허용/거부, 수신, 재입장, 자동 만료, 연속 요청 제한을 테스트한다.
- Android FCM 수신 및 FCM HTTP v1 서버 발송과 환경별 토큰 관리 구조는 위 추가 연동에 반영했다. 실제 기기 전달은 검증 전이다.
- 새 기능에 따른 기록자 식별과 푸시 토큰/동의 정책을 개인정보처리방침에 반영하고 공개 출시 전 검증한다.

## 4. 장애 대응 가이드

### 그룹에서 갑자기 나가는 현상 (분석 중)

2026-12-30 실사용에서 정상적인 자발적 탈퇴 없이 여러 참여자의 모임 연결이 종료되었다는 제보가 있었다.

**12/31 스테이징 로그 조회 결과 (KST)**

| 시간 (12/30) | 경로 | 응답 |
|---|---|---|
| 21:31:21 | GET /v2/room | 200 |
| 22:05:31 | GET /v2/room | 200 |
| 22:46:25 | GET /v2/room | 401 |
| 22:47:10 | GET /v2/room | 401 |

두 401 직전의 DB RPC 호출은 HTTP 200이었다. 조회한 24시간의 API Gateway 및 Edge Function 로그에서 5xx는 0건이었고, 해당 그룹 조회의 401은 2건이었다. 사용자가 기억한 오전 10:45 방 생성 시각에 12시간을 더하면 22:45이므로 **고정 만료에 따른 자동 세션 초기화가 가장 유력하다.** 다만 조회한 로그에서 그 특정 방의 생성 요청과 401 응답 본문을 연결해 확인하지 못했다. 방별 만료 시각을 대조해야 확정할 수 있다. 다른 모임/참여자 정보는 수집하지 않았다.

| 확인 항목 | 판단할 내용 |
|---|---|
| 방 생성/만료 시각 | UTC와 KST 차이를 반영해 expires_at와 실제 끊긴 시각 비교 |
| Edge Function 조회 요청 | GET /v2/room의 2xx, 401, 404, 429, 503 분포와 최초 오류 발생 시각 |
| 요청 경로/실행 여부 | Gateway에서 차단됐는지, 함수 및 RPC가 실제 호출됐는지 |
| 배포·설정 이력 | 오류 시간대 배포, JWT 검증 설정, 환경/함수 경로 변경 여부 |
| 클라이언트 | 구버전/신버전, Foreground/Background, 네트워크, session clear 트리거 |

로그 확인 시 필요한 범위 내 시간, 경로, 상태코드, 가능한 실행/요청 식별자, 배포 revision만 수집한다. 원문 토큰·헤더·닉네임·음주 기록을 함께 저장하지 않는다. 로그 보관 기간은 플랜마다 달라 과거 로그 미조회가 정상 여부를 증명하지는 않는다.

**재발 방지 설계 (제안, 아직 구현하지 않음)**

- 정상 만료 / 실제 탈퇴 / 일시적 게이트웨이 오류를 명확한 앱 전용 응답 코드로 분리.
- 일시 오류는 제한된 재시도 후 재연결 안내. 즉시 세션 삭제하지 말고 최신 상태 재확인 전 기록 버튼을 제한한다.
- 서버가 정상적으로 확인한 모임 만료 또는 명시적인 탈퇴 성공만 최종 초기화 처리. 확인 불가능한 세션은 안전한 범위에서 복구 안내.
- 서버 만료 시각 전달 및 10시간에 최초 방장 1회 연장 기능은 스테이징에 배포되었고 API의 조기 연장 거절을 확인했다. 실제 10시간 경과 후 연장 및 기기 알림은 실기기 검증 전이다. 일반 polling 오류 분류 및 재연결 개선은 별도 제안이다.
- 네트워크 timeout, 401/404 이후 정상 응답, 실제 만료, 재입장, 백그라운드 및 동시 요청을 회귀 테스트한다.

## 5. 관측성 및 운영 지표

| 지표 | 확인 목적 |
|---|---|
| API 2xx / 4xx / 5xx 비율 | 정상 사용과 인가·입력 문제, 서버 장애 구분 |
| p50 / p95 latency | polling 및 기록 응답 시간 |
| 조회·쓰기 호출량 | 3초 polling 동시 사용자 증가 비용 판단 |
| DB 용량 및 RPC 오류 | 쿼리·잠금·저장 용량 등 리소스 확인 |
| 앱 세션 초기화 / 재연결 상태 | 갑작스러운 그룹 해제 재현 없이 분석 |
| 푸시 요청 수락 / 실패 | 실제 수신과 구분, 제공자 오류 관측 |

현재 Supabase 대시보드 로그 및 테스트 결과를 활용한다. 사용자 민원에 필요한 구조화 로그·알림과 비용 기준의 자동 모니터링은 향후 운영 설계다. 무료 플랜/요금과 로그 보존 기간은 [공식 플랜](https://supabase.com/pricing), [Logs](https://supabase.com/docs/guides/observability/logs)에서 배포 시점마다 확인한다.

## 참고

- [서버 배포 README](https://github.com/neulog98/sipmate-ios/blob/977c13c9527962fc227773b7d5786719ce7c6bbd/supabase-backend/README.md)
- [iOS TestFlight workflow](https://github.com/neulog98/sipmate-ios/actions/workflows/testflight.yml)
- [Android Play internal workflow](https://github.com/neulog98/sipmate-aos/actions/workflows/play-internal.yml)
- [Supabase API key 가이드](https://supabase.com/docs/guides/getting-started/api-keys)
