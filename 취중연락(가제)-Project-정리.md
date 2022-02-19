### 취중연락(가제) Project 정리
---
## 0. 취중연락(가제) Proto

  - https://pr.to/NOSOP5/

## 1. 목적 

  - 술 모임에 나가서 과하게 음주를 한 후, 전에 사귀던 사람 등 술에 취한 채로 전화나 문자를 해서는 곤란한 상대에게 연락하는 경우가 많음
  - 또한, 정신을 못 차린 채로 핸드폰을 분실하거나 귀가하는 방법을 헤매는 경우 역시 많음
  - 미리 지정해둔 연락처로 연락할 경우 취중연락(가제) App 이 강제로 연락을 차단하게 하여 흑역사를 미리 방지하기 위함
  


## 2. 사용 흐름

  - 로그인
    - Naver, Kakao, Google 등 Social Login 기능 활용

  - 차단 기능 설정
    - 시계의 알람 등록처럼, 전화 및 문자를 차단하기 위한 정보 설정
      - 차단 기능을 실행할 날짜 및 시간(+지속 시간), 차단할 연락처, 비상 연락처, 분실 방지 기능 활성/비활성, 택시 자동 호출 기능 활성/비활성 등의 정보 입력

    - 차단 설정이 등록되면, 설정된 날짜 및 시간이 되면 차단 기능 자동 실행
      - Ex) 2월 21일 (월) 오후 9:00 시작 설정 -> 해당일 오후 9시에 자동 실행되어 미리 설정해둔 지속 시간만큼 차단 기능 실행

  - 기록 탭에서는 과거에 기능을 사용했던 내역 확인 가능
    - 설정해둔 차단 기능이 종료된 후 기록 탭을 처음 눌렀을 때는 마지막으로 실행했던 때의 기록을 팝업창으로 띄움
    - 과거 내역을 최대 10개까지 저장
    - 각 내역을 터치하면 상세한 정보 확인 가능

  - 설정 탭에서는 App 을 이용할 때 필요한 기본 정보를 설정할 수 있음
    - 최대 차단 횟수 : 차단 기능 설정 시 입력한 차단 연락처로 n 회 연락을 시도했을 때 비상 연락처로 자동 연결되는 등의 기능을 위한 설정
    - 택시 자동 호출 : 지도 기능을 활용하여 도착지를 미리 설정해두면, 귀가 예정 시간에 맞춰 푸시 알림 발송 후 기능을 실행하면 Kakao 택시나 Tmap 택시 App 으로 연결되어 택시를 자동 호출해주는 기능
    - 분실 방지 기능 : 일정 시간 이상 스마트폰 조작이 없을 시에 분실로 간주하여 일정한 행동을 취하도록 하는 기능. 분실 판단 기준에 대한 설정 및 행동 설정
    - 로그아웃 : 로그아웃 기능
    - 회원 탈퇴 및 정보 삭제 : 완전한 탈퇴 및 서버에 저장된 내역 및 회원 가입 정보를 전부 삭제


## 3. 필요 기능

  - 로그인 : Naver, Kakao, Google 의 Social 로그인 API 
    - Naver : https://developers.naver.com/products/login/api/api.md
    - Kakao : https://developers.kakao.com/docs/latest/ko/kakaologin/rest-api
    - Google : https://developers.google.com/identity/sign-in/android/sign-in?hl=ko
    - 로그인 기능은 추후에 추가. 일단 제외

  - 차단 기능
    - 연락처에서 연락처 불러오기
      - https://developer.android.com/training/contacts-provider/retrieve-names?hl=ko

    - CheckBox UI 의 Active 여부로 기능 활성/비활성화 선택
      - https://developer.android.com/guide/topics/ui/controls/checkbox?hl=ko

    - 핸드폰 기본 전화 App 에서 전화를 걸 경우 해당 연락처를 읽어내고, 설정해둔 차단 연락처와 같을 시 전화 연결 강제 종료
      - https://source.android.com/devices/tech/connect/block-numbers?hl=ko -> 전화번호 차단 구현(수신만 차단?)
      - https://stackoverflow.com/questions/24955794/how-to-block-unblock-all-incoming-outgoing-calls-text-messages-in-android -> 전화/메시지의 수/발신 차단/차단해제 방법
      - ~~https://stackoverflow.com/questions/7735287/blocking-outgoing-calls-and-texts-broadcastreceiver-or-service/7736025#7736025~~ -> 거의 같은 컨셉의 질문이었으나 답변 링크가 소멸

    - Message App 을 통해 문자를 발송하려고 할 경우 해당 연락처를 읽어내고, 설정해둔 차단 연락처와 같을 시 문자 발송 중단 후 해당 텍스트를 내역에 저장
      - https://stackoverflow.com/questions/7314823/block-sending-sms-in-android -> 문자 발신 차단은 미지원??
      - https://stackoverflow.com/questions/9579872/call-block-and-send-sms-back -> 전화 수신을 차단하고 발신자에게 문자 발송
      - https://m.blog.naver.com/cosmosjs/221149013995 -> 문자 보내기 간단한 예제(개인 블로그)

    - 설정해둔 시간이 됐을 경우 App 을 백그라운드에서 활성화
      - JobScheduler : https://developer.android.com/reference/android/app/job/JobScheduler
      - https://codechacha.com/ko/android-jobscheduler-and-jobservice/ -> JobScheduler로 백그라운드 작업 실행하는 방법(개인 블로그)
      - WorkManager : https://developer.android.com/topic/libraries/architecture/workmanager -> 이게 최신?? 이전의 모든 Android 백그라운드 작업 예약 API를 대체할 때 권장하는 API

  - 기록 탭
    - 로컬 데이터 저장
      - https://developer.android.com/training/data-storage/room?hl=ko

    - 내역에 저장되어 있는 정보를 불러들여 팝업창 UI 에 전달하는 기능
      - 서버에 저장된 각 유저의 데이터를 parse 해서 이용

  - 설정 탭
    - 특정 데이터를 들고 외부 App 으로 연결하여 해당 데이터를 외부 App 에 전달 후 그 App 의 기능을 활용하는 기능(택시 자동 호출)
      - https://developer.android.com/training/sharing?hl=ko
      - https://milo-dev.tistory.com/3 -> 다른 App 으로 데이터 보내기 간단 예제(개인 블로그)

      - 현실적으로 불가

    - 스마트폰 잠금화면의 배경화면을 강제로 변경하는 기능
      - https://stackoverflow.com/questions/2653954/how-to-set-android-lock-screen-image -> 안드로이드 잠금화면 이미지 설정. API 24 미만에서는 불가능      

    - 스마트폰 푸시 알림
      - https://developer.android.com/guide/topics/ui/notifiers/notifications?hl=ko
      - https://8iggy.tistory.com/65 -> 특정 시간에 푸시알림 보내기 예제(개인 블로그)

    - 미리 설정해둔 연락처로 자동 문자 발송 기능
      - https://developer.android.com/reference/android/telephony/SmsManager
      - https://m.blog.naver.com/cosmosjs/221149013995 -> 문자 보내기 간단 예제(개인 블로그)

    - 서버에 저장된 데이터를 삭제하는 기능

## 4. 예외 상황

  - 외부 App 을 이용한 연락 시 차단 가능 여부(ex : 카카오톡 보이스톡 or 페이스톡, 메시지 전송 등)
  - 분실 방지 기능 실행 시 분실 판단 기준 설정의 모호함
    - ex1) 스마트폰 조작이 n 시간 이상 없을 시 분실로 판단 -> 집에 도착하여 취침을 하고 있거나 여타 다른 이유로 조작을 하고 있지 않을 경우?
    - ex2) 스마트폰이 미리 정해둔 집 좌표 의 일정 반경 내로 들어왔을 때 n 시간 이상 없을 경우엔 분실로 판단하지 않음 -> 이용자의 개인정보 취득 문제
