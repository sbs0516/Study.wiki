## Handler - 심화

### 1. Handler에서 sendDelayed 가 처리되는 방식

  - delayed 된 Message 나 Runnable 객체는 단일 스레드의 특성 때문에 정확한 delayTime 을 보장 받지 못 함
    - MessageQueue 에서 먼저 꺼낸 Message(Runnable) 처리가 오래 걸리면 당연히 그만큼 실행이 늦어짐
    - 먼저 들어간 Message 의 처리가 500ms 걸린다면, delayed 된 Message 는 적어도 500ms 이후로 로그가 남게 됨

![postDelayed](https://user-images.githubusercontent.com/78402243/156883665-e79b67ca-bdd3-4a29-b0ab-ac5e4177faf7.png)


### 2. Thread
  - Thread ?
    - 애플리케이션이 시작됐을 때 시스템이 생성하며, 이를 기본 Thread 라고 함
    ~~~
    - 기본 Thread 는 Drawable 이벤트를 포함하여 적절한 사용자 인터페이스 위젯에 이벤트를 발송하는 역할을 맡음
    - Android UI 도구 키트의 구성 요소(android.widget과 android.view 패키지의 구성 요소)와 개발자의 애플리케이션이 상호작용하기 때문에 
      기본 스레드는 UI 스레드라고 불리기도 함. 그러나 특수한 상황에서 앱의 기본 스레드가 UI 스레드가 아닐 수도 있음
    - 앱이 리소스를 많이 소모하는 작업을 수행할 경우, 단일 Thread 모델은 낮은 성능을 보이거나 애플리케이션이 중단된 것처럼 보일 수 있음(ANR 메시지)
    ~~~
    - 수행은 해야하지만 즉각적인 조치가 필요하지 않은 작업의 경우엔 백그라운드(작업자) Thread 에서 수행해야 함
    ~~~
    - 작업자 Thread 에서 작업을 수행할 수는 있으나 UI 업데이트는 불가능
    - post(Runnable), postDelayed(Runnable, long) 등의 메소드 활용
    ~~~
    
  - Race Condition, Deadlock
    - Race Condition(경합 상태)란, 장치 또는 시스템이 동시에 두 가지 이상의 작업을 수행하려고 하지만 올바른 순서로 작업이 수행되지 않아서 발생하는 상황
      - 두 개 이상의 프로세스 또는 스레드가 동일한 리소스에 동시에 액세스를 시도하여 시스템에 문제를 일으킬 때 발생
      ~~~
      - 하나의 전등에 두 개의 스위치가 달려 있을 경우, 두 개의 스위치를 동시 조작할 때 전구가 어떻게 동작하는가
      ~~~
      - 치명적인 Race Condition
      ~~~
      - 하나의 전등에 연결된 두 개의 스위치가 동시에 켜지면 회로가 끊어지는 경우 -> 예측할 수 없는 동작으로 버그가 발생
      ~~~
      - 덜 치명적인 Race Condition
      ~~~
      - 하나의 전등에 연결된 두 개의 스위치가 동시에 켜져도 전등이 켜짐(하나의 스위치를 동작할 때와 같은 결과) -> 버그로 이어지지는 않음
      ~~~
      
      - Deadlock(교착 상태) 란, 하나 또는 여러 개의 프로세스(스레드) 가 동시에 공통 메모리 리소스에 접근할 때 발생(요청 처리의 우선순위를 판단할 수 없어 발생하는 문제)
      ~~~
      - Bob은 빨간색 마커를 잡고 데이터베이스에 쓰기 시작합니다.
      - Alice는 검은색 마커를 잡고 몇 가지 로그를 쓰기 시작합니다.
      - 여전히 빨간색 마커를 잡고 있는 동안 Bob은 검은색 마커를 가져와 데이터베이스 활동에 대한 로그를 작성하려고 합니다.
      - 검은색 마커를 사용할 수 없기 때문에 Bob은 멈추고 Alice가 작업을 마칠 때까지 기다립니다.
      - Alice는 여전히 검은색 마커를 잡고 있는 동안 일부 데이터베이스 활동을 확인하기 위해 빨간색 마커도 가져오려고 합니다.
      - 빨간색 마커를 사용할 수 없기 때문에 Alice는 멈추고 Bob이 작업을 마칠 때까지 기다립니다.
      ※ Alice Bob은 이제 마커 중 하나를 잡고 다른 사람이 마커를 놓을 때까지 진행이 불가능하고 활동이 영구적으로 차단, 교착 상태가 발생
      ~~~
      - Deadlock 의 발생 조건 (아래의 네 가지가 동시에 성립할 때 발생)
      ~~~
      1) 상호 배제(Mutual Exclusion) : 자원은 한 번에 한 프로세스만이 사용해야 함
      2) 점유 대기(Hold and Wait) : 최소한 하나의 자원을 점유하고, 다른 프로세스에 할당된 자원을 추가 점유하기 위해 대기하는 프로세스가 있어야 함
      3) 비선점(No Preemption) : 다른 프로세스에 할당된 자원은 사용이 끝날 때까지 강제로 뺏을 수 없어야 함
      4) 순환 대기(Circular wait) : 각 프로세스는 다음 프로세스가 필요로 하는 자원을 하나 이상 갖고 있어야 함
      ~~~

  - Race Condition, Deadlock 을 회피하는 방법
    - Race Condition 을 방지하는 방법
    ~~~
    - 최대한 공유 상태를 피할 것
    - 스레드 동기화 사용 : 한 번에 하나의 스레드만 실행할 수 있음
    ~~~
    - Deadlock 예방/회피 방법
    ~~~
    1) 예방법 : Deadlock 발생 조건 네 가지 중 하나를 제거 -> 자원 낭비가 심함
    2) 회피법 1(뱅크 알고리즘)
      - 프로세스가 자원을 요구할 때 시스템은 자원을 할당한 후에도 안정 상태로 남아있게 되는지를 사전에 검사하여 교착 상태를 회피하는 기법
      - 안정 상태에 있으면 자원을 할당하고, 그렇지 않으면 다른 프로세스들이 자원을 해지할 때까지 대기
      - 최대 몇 개의 자원을 사용하는 지에 대한 사전 정보가 필요함
      - 프로세스는 모든 필요한 자원을 얻은 후에 실행할 수 있으며, 사용 후에는 모든 자원을 반환해야함
    3) 회피법 2(재귀 잠금 방지)
    ~~~
   

### 3. HandlerThread
  - HandlerThread 란, Thread class를 상속하고 내부에서 Looper.preapare()과 Looper.loop()를 실행하는 Looper 스레드. 작업스레드도 Looper와 MessageQueue 를 갖게 함
  - 애플리케이션은 기본적으로 싱글 스레드(기본 스레드)를 지원하지만, 기본 스레드로만 작업을 하다보면 성능의 문제가 발생함
  - 그렇기 때문에, UI 작업 외에 시간이 걸리는 작업은 백그라운드 스레드에서 수행한 후 Handler 를 사용하여 기본 스레드로 보내서 처리
  - 그러나 백그라운드에서 Handler 를 설정하려면 여러 가지를 세팅하고 스레드의 동작을 구현해야 함 -> 이 과정을 간편하게 해주는 것이 HandlerThread

### 4. Handler를 활용한 Race Condition 회피 방법은?

  - HandlerThread 를 활용하여 백그라운드에서 작업 후, Handler 를 이용해서 기본 스레드로 post / sendMessage ?


※ 참고 자료

  - https://developer.android.com/guide/components/processes-and-threads : 프로세스 및 스레드
  - https://www.techtarget.com/searchstorage/definition/race-condition : What is Race Condition ?
  - http://zenandroid.io/deadlocks-and-anrs/ : Deadlock and ANR (뮤텍스)
  - https://jwprogramming.tistory.com/12 : Deadlock 개념과 회피/예방법
  - https://developer.android.com/topic/performance/vitals/anr?hl=ko : ANR
  - https://en.wikipedia.org/wiki/Deadlock_prevention_algorithms : 교착 상태 방지 알고리즘
  - https://www.blueswt.com/45 : HandlerThread 의 활용
  - https://medium.com/@logishudson0218/%EB%B0%B1%EA%B7%B8%EB%9D%BC%EC%9A%B4%EB%93%9C-%EC%8A%A4%EB%A0%88%EB%93%9C-21300a8a163b : 백그라운드 스레드