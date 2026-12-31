# 공개 출시 전 개인정보·심사 체크리스트 (초안, 미게시)

현재 멤버 알림은 스테이징 QA를 위한 기능이며, 정식 배포/스토어 심사 재제출과 독립이다. 실제 배포할 빌드를 확정한 후 아래 내용을 검증하고 정책 문구를 업데이트한다.

## 공개 정책에 추가할 내용

- 모임 접근 기간: 새 방은 최초 개설 후 12시간, 최초 방장은 10시간 경과 후 종료 전 한 번만 6시간 연장할 수 있어 최대 18시간. 연장은 자동으로 적용되지 않음. 기존 방은 종전 만료 시각 유지.
- 접근 종료와 실제 데이터 삭제를 구분한다. 만료 데이터는 서버의 실제 삭제/백업 정책과 로그 보관 기간을 확인하여 명시한다. 즉시 복구 불가능한 물리 삭제를 약속하지 않는다.
- 대리 기록은 본인이 허용한 모임에서만 동작하며 기록자 식별자·닉네임을 함께 보관하고 본인이 취소할 수 있다.
- 절주 알림은 별도로 동의한 같은 모임 참여자에게만, 서버가 60초 간격 제한을 검증한다. iOS는 APNs, Android는 FCM으로 전송한다. 서버의 비공개 DB에 등록 토큰 저장, 수신 해제/탈퇴/만료에 따른 등록 및 접근 해제, 외부 사업자 처리 및 서비스 제공 목적을 명시한다.
- 알림에 표시되는 발신자 닉네임 및 Android 수신자별 임시 멤버 UUID는 해당 알림을 전달하는 데 사용한다. 초대 코드, 실제 잔 수, 한도, 세션 토큰 등은 푸시 전달자에게 보내지 않는다. [서버 PR #14](https://github.com/neulog98/sipmate-ios/pull/14)·[Android PR #6](https://github.com/neulog98/sipmate-aos/pull/6) CI 성공 및 main 병합 확인, 스테이징 Edge 재배포 13:20 KST 예상 시간대 및 health 200 확인. 실제 기기 수신과 프로덕션은 미검증.
- Firebase Analytics는 매니페스트에서 비활성화되어 있다. 메시징 SDK가 처리하는 설치/등록 식별자 및 기술 데이터를 Firebase 공식 SDK 공개 가이드에 따라 확인한다.
- 스테이징 Supabase는 Ireland 리전 확인. 운영 리전 및 실제 배포된 벤더/보존 설정 확인 후 공개 문구 작성. 기존 정책에서 리전·삭제 기간을 무조건 추정하지 않는다.

## 검증 및 심사 제출 전

1. 실제 iOS/Android 내부 테스트 빌드, APNs/FCM 서버 소스 및 환경 확인.
2. 합성 모임에서 각 방향 푸시 수신·동의 거부·음소거·탈퇴·재입장·만료 테스트. TestFlight 업로드 성공 또는 provider 수락을 기기 수신 성공과 혼동하지 않는다.
3. 스토어 공개 전 Apple App Privacy / Google Play Data Safety 항목을 실제 배포 데이터 흐름 기준으로 확인하고 개인정보처리방침과 약관의 내용 일치 검증. App Review 2.1 회신에는 앱 목적·대상, 새 방/참여/기록/연장/선택 알림의 실제 영상 및 외부 서비스 포함. 아직 별도 승인 없이 정식 심사 재제출하지 않는다.
4. 사용자 제공 이름은 원격 알림 발신자 닉네임 표시에 필요하다. 향후 발신자 이름 대신 일반 알림을 쓸지 별도 제품 결정 필요.

참고: [Apple App Privacy](https://developer.apple.com/app-store/app-privacy-details/), [Google Play Data safety](https://support.google.com/googleplay/android-developer/answer/10787469?hl=ko), [Firebase SDK data disclosure](https://firebase.google.com/docs/android/play-data-disclosure), [FCM data messages](https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type).
