# API 및 데이터베이스 설계

[위키 홈](../README.md) · [서버 아키텍처](server-architecture.md) · [배포·운영](deployment-operations.md)

## 1. REST API (v2)

API Base URL 형식: `https://<project-ref>.supabase.co/functions/v1/sipmate`. 하단의 경로를 붙인다. 실제 환경 주소는 지정된 환경 변수에서 관리한다.

| Method | Path | Request body / parameter | 역할 |
|---|---|---|---|
| GET | /health | 없음 | 함수 접근 가능 여부. DB 상태는 검증하지 않음 |
| POST | /v2/rooms | name, limit, hamster, shareLimits | 방 생성 및 개인 세션 발급 |
| POST | /v2/lobby | code | 선택 불가 햄스터 번호 조회 |
| POST | /v2/rooms/join | code, name, limit, hamster, shareLimits | 방 참여 및 개인 세션 발급 |
| GET | /v2/room | Bearer token | 방 전체 참여자 및 기록 조회 |
| POST | /v2/drinks | id, kind | 본인 음주 기록 추가 |
| DELETE | /v2/drinks/{id} | Bearer token | 본인 해당 음주 기록 취소 |
| DELETE | /v2/room | Bearer token | 본인 참여 정보 삭제 및 탈퇴 |

v2는 방장 포함 최대 9인, 햄스터 번호 0~8, 닉네임 1~8자, 자기 설정 한도 0~30잔의 입력 범위를 사용한다. 종류는 `soju`, `beer`, `somaek`이다. 방 생성/참여 외의 인증 대상 API에는 `Authorization: Bearer <session-token>` 헤더를 보낸다(health·lobby 제외). v1은 이전 독립 스키마와 세션에 대한 호환 경로다. 이 문서는 v2 중심이다.

### 신규 멤버 API (코드 병합 완료, 신규 서버 배포 대기)

| Method | Path | body | 역할 |
|---|---|---|---|
| POST | /v2/member/preferences | allowDelegate?, stopMuted?, apnsToken? | 본인 대리 기록 허용 여부/푸시 수신 설정 |
| POST | /v2/member/drinks | targetId, id, kind | 허용한 동일 방 멤버에게 기록 추가 |
| POST | /v2/member/stop | targetId | 동일 방에서 수신 허용한 멤버에게 절주 알림 전송 |

기존 클라이언트는 추가 JSON 필드를 무시하며, 새 클라이언트는 서버 응답 `memberActions=true`일 때 신규 기능을 활성화한다. 신규 마이그레이션 적용 이후 함수 배포가 선행되어야 한다. Android의 절주 알림 **발송**은 구현되었으나 Android **수신**을 위한 FCM 연동은 별도 개발 사항이다.

## 2. ERD

기준: v2 private schema `sipmate_party_private`. 신규 마이그레이션에서 추가된 필드는 별도로 표기했다. 원문 토큰은 DB에 저장하지 않는다.

```mermaid
erDiagram
  ROOMS ||--o{ MEMBERS : "room_code"
  MEMBERS ||--o{ DRINKS : "member_id"
  ROOMS {
    text code PK
    timestamptz expires_at
    timestamptz created_at
    uuid host_member_id
    timestamptz extended_at
  }
  MEMBERS {
    uuid id PK
    text room_code FK
    text token_hash UK
    int seat
    int hamster
    text name
    int drink_limit
    boolean allow_delegate
    boolean stop_muted
    text apns_token UK
    timestamptz last_stop_sent
    timestamptz last_stop_received
  }
  DRINKS {
    uuid member_id PK, FK
    uuid id PK
    bigint added_id
    text kind
    boolean removed
    uuid recorded_by
    text recorder_name
  }
  RATES {
    text action PK
    text client_key PK
    bigint bucket PK
    int hits
  }
```

| 테이블 | 주요 제약과 목적 |
|---|---|
| rooms | code PK, 만료 시각을 timezone-aware timestamp로 저장 |
| members | room_code FK(cascade), token_hash unique, 같은 방에서 seat과 hamster 각각 unique |
| drinks | (member_id, id) 복합 PK, 종류 check constraint, 표준 순서 added_id, removed 논리 취소 |
| rates | (action, client_key, bucket) 복합 PK. 생성·참여 요청 횟수 제한 |

`allow_delegate`, `stop_muted`, `apns_token`, `last_stop_sent`, `last_stop_received`, `recorded_by`, `recorder_name`은 **신규 배포 대기** 마이그레이션에 포함된다. 방 생명주기 필드(`created_at`, `host_member_id`, `extended_at`)도 신규 배포 대기 마이그레이션에 추가된다. 오래된 방은 null로 남긴다. 기록자 ID는 기록의 출처 표시를 위해 보관하는 값으로 별도 FK 제약은 없다. 푸시 토큰은 제한된 DB 테이블에서 관리하고 방 응답에 포함하지 않는다.

## 3. 세션 생명주기와 12시간 만료

```mermaid
stateDiagram-v2
  [*] --> Lobby
  Lobby --> Active: 방 생성 / 초대코드 참여
  Active --> Active: 조회 / 입력 / 기록 취소
  Active --> Expired: 방 생성 후 12시간 경과
  Active --> Left: 사용자가 탈퇴 요청 성공
  Expired --> [*]
  Left --> [*]
```

- 공식 만료 시각: 방을 만든 DB statement 시각 + 12시간. 조회나 음주 기록이 만료 시간을 자동 연장하지 않는다.
- 멤버 본인 탈퇴 시 본인 레코드 및 연관 음주 기록만 삭제한다. 다른 참여자가 모두 자동 탈퇴하는 구조가 아니다.
- API에서 이미 만료된 방·세션에 대한 접근을 차단한다. 실제 DB 물리 삭제는 생성/참여/lobby 요청 중 제한된 배치로 청소된다. 즉시 영구 삭제와는 구분한다.
- 앱의 세션 저장소가 초기화되더라도 서버 멤버 자체 삭제와는 다르다. 재입장은 새 멤버/토큰을 생성하므로 기존 세션 복구 기능을 제공하는 것이 아니다.

### 신규: 모임 기록 수명 연장 (main 병합 완료, 미배포)

- 생명주기 인식 Edge/RPC로 새로 생성한 모임은 `created_at`, 최초 `host_member_id`를 DB에서 확정하고 `expires_at=created_at+12h`로 저장한다. `extended_at`은 최초 연장 전 null이다. 기존 방은 필드가 null이며 만료/권한을 보존한다.
- `POST /v2/room/extend`는 기존 Bearer 세션 및 빈 JSON 객체를 요구한다. 서버 DB 시간 기준 생성 후 10시간 이상, 원래 12시간 종료 전이며 최초 방장 본인일 때만 연장할 수 있다. 연장 후 종료 시각 = 최초 생성 + 18시간. 재요청과 동시 요청은 잠금으로 하나의 연장 결과만 반환한다. 이미 연장한 동일 방장 세션의 재요청은 최종 만료 전에 같은 결과를 반환한다.
- 최초 방장이 탈퇴하면 연장 권한은 사라지며 1번 좌석을 재사용한 참여자가 방장을 승계하지 않는다. 기존 방·타 방·멤버의 무단 요청·조기 요청·원래 마감 후 미연장 요청은 거절한다.
- v2 응답의 선택 필드 `roomClock`: `createdAt`, `extensionAvailableAt`, `originalExpiresAt`, `expiresAt`, `serverNow` (UTC epoch seconds), `hostId`, `extended`. 구버전 앱은 값을 무시한다. 새 Edge에서 구버전 앱으로 만든 방도 서버는 최초 방장을 확정하지만 호환 클라이언트가 실제 연장하지 않으면 기존 12시간 종료를 유지한다. 생명주기 RPC 이전의 방에는 필드 자체가 없어 연장 기능이 활성화되지 않는다.
- 연장하지 않음 선택은 앱 내 안내를 접는 로컬 선택이며 서버 만료를 변경하지 않는다. 원래 마감 전 방장은 다시 연장을 선택할 수 있다. 기기 알림 권한과 무관하게 앱 내에서 선택한다.
- 연장용 API 오류는 앱 세션 초기화로 연결하지 않는다. 기존 polling의 포괄적인 401/404/410 초기화 로직은 별도 개선 과제다.

```mermaid
stateDiagram-v2
  [*] --> Active12h: 신규 호환 방 생성
  Active12h --> ExtendWindow: 10시간 경과
  ExtendWindow --> Extended18h: 최초 방장 승인
  ExtendWindow --> Expired: 12시간 경과
  Extended18h --> Extended18h: 동일 연장 요청 재시도
  Extended18h --> Expired: 18시간 경과
  Active12h --> NoHost: 최초 방장 탈퇴
  ExtendWindow --> NoHost: 최초 방장 탈퇴
  NoHost --> Expired: 기존 12시간 종료
  Expired --> [*]
```

[서버+iOS PR #12](https://github.com/neulog98/sipmate-ios/pull/12) · [Android PR #4](https://github.com/neulog98/sipmate-aos/pull/4)

## 4. 음주 기록 처리

```mermaid
sequenceDiagram
  participant U as 사용자 앱
  participant E as Edge Function
  participant D as PostgreSQL
  participant V as 다른 사용자 앱
  U->>E: POST /v2/drinks (UUID, kind)
  E->>E: 토큰 해시, 이벤트 형식 검증
  E->>D: RPC add
  D->>D: 방 및 멤버 잠금, 중복 UUID 확인
  D->>D: 기록 추가 또는 안전한 재시도 처리
  D-->>E: room
  E-->>U: 최신 room
  V->>E: GET /v2/room (polling)
  E->>D: RPC read
  D-->>E: room
  E-->>V: 최신 room
```

이벤트 ID는 클라이언트에서 생성한 UUID. 네트워크 타임아웃으로 동일 기록을 재전송하더라도 멱등하게 처리하고 취소된 이벤트를 복구하지 않는다. 취소는 해당 멤버 소유 이벤트에 대해서만 수행한다.

신규 대리 기록은 본인 허용이 기본 false이며 동일 방의 다른 멤버만 가능하다. 대상 멤버가 허용을 철회하면 새로운 기록은 거절된다. 기록자 ID/닉네임을 추가하며 대상 본인은 삭제 API로 취소할 수 있다.

## 5. 절주 푸시 기술 구조 (신규 코드만 반영)

```mermaid
sequenceDiagram
  participant S as 발신자 앱
  participant E as Edge Function
  participant DB as PostgreSQL
  participant P as APNs
  participant R as 수신자 iOS 앱
  R->>E: 본인 수신 허용 및 APNs 토큰 등록
  E->>DB: member_preferences
  S->>E: POST /v2/member/stop (targetId)
  E->>DB: stop 권한/수신 설정/쿨다운 확인
  DB-->>E: 서버 내부 전송 대상 정보
  E->>P: 고정 문구 (닉네임 : 그만 마셔!)
  P-->>E: 요청 수락 또는 오류
  E-->>S: accepted 또는 실패 상태
  P-->>R: OS 푸시 알림 (조건/권한에 따라)
```

발신자 전체·수신자 각각 60초 간격 제한, 기본 수신 거부, 동일 방 검증. 잠금 화면에는 음주량·세션 정보 대신 절주 메시지와 닉네임만 노출하며 OS 표시 설정을 따른다. APNs 수락은 실제 기기 표시/전달 보장이 아니다. 인증 키 및 실제 수신 여부 검증이 대기 중이다.

## 6. 응답과 오류

| HTTP | 예시 | 해석 |
|---|---|---|
| 200/201 | 조회·기록 성공/방 생성 | 정상 |
| 401 | 유효하지 않거나 만료된 세션 | 인증 실패. 기존 서버는 세부 원인 구분이 부족함 |
| 403 | 동의/알림 설정 미허용 | 신규 멤버 액션 거부 |
| 404 | 존재하지 않는 초대/경로 | URL 및 라우팅, 초대코드 상태를 구분해 확인 필요 |
| 409 | 정원 초과, 햄스터 중복, 멤버 상태 충돌 | 상태 충돌 |
| 413 / 415 / 422 | 본문 크기, 콘텐츠 타입, 값 오류 | 잘못된 입력 |
| 429 | 속도 제한 | Retry-After 참고 |
| 503 | PostgREST/DB/함수 또는 푸시 연동 처리 불가 | 일시 오류 또는 구성 장애 |

현재 v2 핸들러는 일반 DB RPC 실패를 503으로 변환한다. 앱의 기존 polling은 401/404/410을 연결 종료로 취급하는 취약점이 있다. 실제 그룹 끊김 원인은 로그 확인 전 확정하지 않는다. [장애 대응 가이드](deployment-operations.md#4-장애-대응-가이드).

## 근거 코드

- [v2 기본 DB 마이그레이션](https://github.com/neulog98/sipmate-ios/blob/977c13c9527962fc227773b7d5786719ce7c6bbd/supabase-backend/supabase/migrations/20261229010000_sipmate_hamster_party.sql)
- [멤버 신규 마이그레이션](https://github.com/neulog98/sipmate-ios/blob/977c13c9527962fc227773b7d5786719ce7c6bbd/supabase-backend/supabase/migrations/20261231090000_sipmate_member_actions.sql)
- [iOS API 모델](https://github.com/neulog98/sipmate-ios/blob/977c13c9527962fc227773b7d5786719ce7c6bbd/App/API.swift)
