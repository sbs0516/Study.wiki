## Handler - 심화

### 1. Handler에서 sendDelayed 가 처리되는 방식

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
    - Race Condition 이란, 장치 또는 시스템이 동시에 두 가지 이상의 작업을 수행하려고 하지만 올바른 순서로 작업이 수행되지 않아서 발생하는 상황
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
      - Race Condition 을 방지하는 방법
      ~~~
      - 최대한 공유하지 말 것
      - 스레드 동기화 사용
      ~~~
      

  - Race Condition, Deadlock 을 회피하는 방법

### 3. HandlerThread
  - 어떨때 쓰는가?

### 4. Handler를 활용한 Race Condition 회피 방법은?


※ 참고 자료

  - https://developer.android.com/guide/components/processes-and-threads : 프로세스 및 스레드