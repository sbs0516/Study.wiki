## Ⅰ. Handler 란?
  - Main Thread 와 Worker Thread 가 동시에 UI 작업을 진행하지 못 하기 때문에, Worker Thread 에서 Main Thread 로 Message(Runnable)을 보내주는 역할을 함
    - UI 작업은 모두 Main Thread 에서만 진행되어야 함

※ Main Thread 와 Worker Thread

    - 앱은 하나의 Process 위에서 여러 개의 (Multi) Thread 가 움직이는 구조
    - 그러나 Multi Thread 로 UI 를 업데이트할 경우 교착/경합 등 여러 이상현상이 발생할 수 있으므로, UI 는 Main Thread 에서만 작업할 수 있도록 허용함
    - Activity, Service, Broadcast Receiver, Application 등 컴포넌트의 생명주기 메소드와 그 안의 메소드 호출은 Main Thread 에서 실행
    - ex) onCreate 에서 동작하는 메소드는 Main Thread 에서 동작함
    - Main Thread 는 UI 를 업데이트하는 작업이 진행되는 Thread 이기 때문에 에서는 동작이 오래 걸리면 안 됨
    - 시간이 걸리는 작업은 Worker Thread 에서 처리 후 Handler 를 통해 Main Thread 로 전달

## Ⅱ. Handler 의 구조
  - Message Queue : Handler 가 전달한 Message 를 보관하는 Queue
  - Looper : Message Queue 에 저장된 Message 나 Runnable 객체를 Handler 로 전달
  - Handler

주요 기능 | 역할
---|:---:
`post()` | Runnable 객체를 Message Queue 로 전달
`sendMessage()` | Message 를 Message Queue 로 전달
`run()` | Message Queue 에서 Looper 가 꺼낸 Runnable 객체를 실행
`handleMessage()` | Message Queue 에서 Looper 가 꺼낸 Message 를 UI 에 전달


![Handler](https://user-images.githubusercontent.com/78402243/155556708-791ac746-afc0-4246-8246-494207d863fb.png)



