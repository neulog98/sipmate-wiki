# 서버 및 인프라 아키텍처

[위키 홈](../README.md) · [API 및 DB](api-database.md) · [배포·운영](deployment-operations.md)

## 1. 아키텍처 개요

Supabase는 PostgreSQL 기반 관리형 BaaS(Backend as a Service)다. 데이터베이스, REST Data API, Edge Functions, 인증, 파일 저장, Realtime과 운영 대시보드를 제공한다. 한모금은 모든 서비스를 무조건 사용하지 않고, PostgreSQL과 Edge Functions를 중심으로 서버를 구성한다. 서버 인스턴스, TLS 종료 및 Edge 실행 환경 등의 기반 인프라는 Supabase가 관리하지만, API·데이터 모델·접근 제어·보안 설정·배포와 서비스 장애 대응은 개발자가 책임진다.

```mermaid
flowchart TD
  subgraph Clients["모바일 클라이언트"]
    IOS["iOS · SwiftUI / URLSession"]
    AOS["Android · Kotlin"]
    W["iOS Widget / Live Activity"]
    W --> IOS
  end
  subgraph SB["Supabase 프로젝트 (환경별 분리)"]
    GW["HTTPS API Gateway"]
    EF["Edge Function: sipmate<br/>TypeScript / Deno"]
    DA["Data API · PostgREST"]
    RPC["Service-role 전용 SQL 함수 (RPC)"]
    PG[("PostgreSQL<br/>Private schema")]
    LOG["Logs / Metrics"]
    GW --> EF --> DA --> RPC --> PG
    EF -.-> LOG
    PG -.-> LOG
  end
  IOS -->|HTTPS · 세션 Bearer 토큰| GW
  AOS -->|HTTPS · 세션 Bearer 토큰| GW
  EF -.->|"신규 기능: 서버에서 APNs 요청<br/>배포 및 인증 설정 후"| APNS["Apple Push Notification service"]
  APNS -.-> IOS
```

### 구성 요소

| 구성 | 역할 | 한모금에서 담당하는 일 |
|---|---|---|
| HTTPS | HTTP + TLS 암호화 전송 | 앱이 API에 요청하고 JSON 응답 수신. 전송 중 기밀성과 무결성 보호 |
| API Gateway | 관리형 API 진입점 및 라우팅 | 프로젝트의 함수 경로로 요청 전달 |
| Edge Function | 요청 단위의 서버리스 TypeScript 함수 | URI·HTTP method 분기, JSON 검증, 토큰 해시 계산, 호출 제한용 키 생성, RPC 실행과 응답 정규화 |
| PostgREST | PostgreSQL 스키마 및 함수의 REST 인터페이스 | Edge Function이 서버 전용 키로 SQL 함수를 RPC 방식으로 호출 |
| PostgreSQL | 관계형 DB 및 트랜잭션 | 방·사용자·음주 기록 저장, 권한 확인, 일관성 보장, 만료 검사 |
| Auth | Supabase 기본 회원 인증 | 사용하지 않음. 이 앱은 자체 모임 단위 세션을 사용 |
| Realtime | 데이터 변경 구독, Broadcast 등 | 사용하지 않음. 현재는 3초 주기의 조회 |
| Storage | 파일·이미지 저장 | 사용하지 않음 |
| Logs | 요청 상태 및 실행 기록 | Edge Function, DB 오류 분석. 앱 자체 상세 오류 분류 개선 필요 |

## 2. 왜 Supabase를 선택했는가

- 방 : 참여자 : 음주 기록 = 1:N:N 관계로 관계형 DB의 외래 키 및 제약 조건이 유용하다.
- 멤버 수·햄스터 중복·동의·기록 중복에 대한 검증은 반드시 서버에서 원자적으로 수행해야 한다.
- 직접 VM, 컨테이너 오케스트레이션, 리버스 프록시, TLS 갱신을 설계하지 않고 빠르게 개인 서비스 API를 구축할 수 있다.
- 제약: 함수 실행·DB·로그 보존 등 사용량과 제공 플랜에 의존하며, 서버리스 실행과 DB 지연·오류를 모니터링해야 한다. 자동 복구나 무제한 확장은 전제하지 않는다.

## 3. 요청 흐름: 방 생성 및 참여

```mermaid
sequenceDiagram
  participant A as 방장 앱
  participant B as 친구 앱
  participant E as Edge Function
  participant D as PostgreSQL RPC
  A->>E: POST /v2/rooms
  E->>E: 닉네임·한도·햄스터 검증, 난수 초대코드와 세션 토큰 생성
  E->>D: create (세션 토큰 해시와 방 정보)
  D->>D: 방 만료시각 설정, 방장 자리 생성
  D-->>E: room
  E-->>A: token + room
  B->>E: POST /v2/lobby (초대코드)
  E->>D: lobby (사용 중인 햄스터만 조회)
  D-->>E: taken
  E-->>B: taken
  B->>E: POST /v2/rooms/join
  E->>D: join (독립 세션 토큰 해시)
  D->>D: 방 잠금, 만료·정원·햄스터 중복 검사
  D-->>E: room
  E-->>B: token + room
  A->>E: GET /v2/room
  E->>D: read (인증된 멤버)
  D-->>E: 방의 최신 멤버 목록
  E-->>A: room
```

초대코드는 방을 찾기 위한 6자리 값이다. 초대코드만으로 기존 사용자를 대신할 수 없다. 방장 및 각 참여자는 독립적인 32바이트 난수 세션 토큰을 발급받는다.

## 4. 화면 데이터 동기화

- 각 클라이언트는 활성 상태에서 GET /v2/room을 약 3초 간격으로 요청한다. 서버가 푸시하는 WebSocket 구조는 아니다.
- 기록/취소가 성공하면 서버 응답의 최신 방을 화면에 적용한다. 다른 참여자의 앱은 다음 조회에서 변경 데이터를 수신한다.
- iOS는 읽기와 쓰기 작업을 분리하여 polling에 따른 버튼 깜빡임을 줄이고, 오래된 읽기 응답이 최신 변경을 덮지 않게 방지한다. 코드 검증은 완료되었으나 실제 기기 검증은 별개다.
- Widget/Live Activity는 앱이 저장한 본인 요약을 표시한다. 조작은 앱 프로세스에서 처리하고 본인 서버 세션·기록을 재검증한다. ActivityKit 원격 업데이트를 제공하는 것은 아니다.
- 3초 polling은 단말이 지속 활성인 경우 이론상 1인당 분당 약 20회, 9인 기준 약 180회 요청이다. 실제 횟수는 응답 지연, 화면 활성 여부, 쓰기 등에 따라 감소할 수 있다. 동시 방이 늘면 호출량·비용·응답 시간 측정 후 주기 조정 또는 Realtime 도입을 검토한다.

### 모임 기록 수명 연장 설계 (main 병합 완료, 미배포)

조회 스냅샷에 서버 생성/종료/연장 가능 시각 및 최초 방장 ID, 연장 여부를 추가한다. 클라이언트는 이 응답으로 종료까지 남은 시간을 표시하고, 최초 방장만 10시간 경과 시 기기 로컬 알림을 예약한다. iOS UserNotifications 및 Android AlarmManager는 APNs/FCM 원격 푸시가 아니다. OS 전달 지연 또는 알림 거부 시 앱에서 연장 가능 시간을 안내한다. 연장은 DB가 잠금·최초 방장 세션·10~12시간 범위·1회 조건을 검증하여 원래 종료에서 6시간만 연장한다. 구버전 및 기존 방 호환과 미배포 상태는 [API 및 DB](api-database.md#신규-모임-기록-수명-연장-main-병합-완료-미배포)를 참고한다.

## 5. 인증과 신뢰 경계

1. HTTPS는 전송을 암호화한다. 인증·인가 자체를 대신하지 않는다.
2. 클라이언트는 방 세션 Bearer 토큰만 보내며 Supabase service-role 키나 DB 비밀번호를 보유하지 않는다. iOS는 Keychain, Android는 Keystore 기반 암호화 저장소를 사용한다.
3. 함수 인입의 기본 Supabase JWT 검증은 `sipmate` 함수에 한해 비활성화되어 있다. 자체 무작위 토큰을 해시하여 SQL 함수에서 멤버를 조회하고 권한을 검사하기 위한 의도적인 구성이다.
4. PostgreSQL private schema 및 RLS 활성화, 테이블/스키마 권한 철회, 제한된 service-role 전용 RPC. 서버 키는 클라이언트에 노출하지 않는다.
5. DB의 권한 있는 함수는 동일 방 여부, 만료, 멤버 존재, 기록 소유자 등을 재확인한다. 사용자가 전달한 대상 ID만으로 신뢰하지 않는다.
6. 방 생성/참여 요청 속도 제한과 UUID 단위 음주 이벤트 멱등성을 적용한다. 개인정보·원문 토큰·푸시 토큰을 로그로 남기지 않는다.

## 참고

- [Supabase Architecture](https://supabase.com/docs/guides/getting-started/architecture)
- [Edge Functions](https://supabase.com/docs/guides/functions)
- [Data API](https://supabase.com/docs/guides/api)
- [Database](https://supabase.com/docs/guides/database/overview)
- [서버 handler.ts (기준 커밋)](https://github.com/neulog98/sipmate-ios/blob/977c13c9527962fc227773b7d5786719ce7c6bbd/supabase-backend/supabase/functions/sipmate/handler.ts)
