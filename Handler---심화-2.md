# Handler - 심화 2

## Ⅰ. Handler Delayed 실제 코드가 동작하는 방식

<img width="185" alt="sendDelayed" src="https://user-images.githubusercontent.com/78402243/158057888-aecceb9c-a95b-4472-8301-83f191c92973.png">

  - sendDelayed() -> sendMessageDelayed()
<img width="529" alt="sendMessageDelayed" src="https://user-images.githubusercontent.com/78402243/158057928-5e64079f-7a32-41f8-9db9-16face5a5a00.png">

  - sendMessageDelayed() -> sendMessageAtTime()
<img width="464" alt="sendAtTime" src="https://user-images.githubusercontent.com/78402243/158057962-d6050482-761a-47cf-a70c-a06e3ec1c250.png">

  - sendMessageAtTime() -> Handler.enqueMessage()
<img width="502" alt="enqueueMessage" src="https://user-images.githubusercontent.com/78402243/158058046-7f928590-30c3-4ef9-924f-fb8b20f2dfce.png">

  - Handler.enqueMessage() -> MessageQueue.enqueMessage()
<img width="374" alt="MessageQueue_enqueueMessage" src="https://user-images.githubusercontent.com/78402243/158058081-9118b3c3-8eb9-48b4-82c8-d16056d7d5ac.png">

    - 새로 받아온 Messgae(msg) 의 handler(this) 가 있는지 검토 -> 없으면 Exception
    - msg 가 사용된 적이 있는지(isInUse()) 검토 -> 있으면 Exception
    - Thread 가 종료 되었는지(mQuitting) 검토 -> 종료 됐으면 Exception -> Message 변수 초기화(recycle() -> recycleUnchecked())
    - msg.when 으로 새로 받아온 msg 의 when(delayed) 입력
    - Message p = mMessages -> p 변수에 기존 Message 입력
    - p 가 없거나, when 이 0 이거나, when 이 p 의 when 보다 짧으면 -> p 는 msg 의 다음 Message 로, msg 는 기존 message 위치로 이동 
    - p 가 있고, when 이 0 이 아니고, when 이 p 의 when 보다 길거나 같으면 -> Message 들의 순서 교환 작업 실시 (for 문)
    - Message 들을 순서대로 검토하면서, 새로 받아온 msg 의 when 보다 짧거나 다음 message 가 없을 경우 msg 의 위치 설정


## Ⅱ. Theard 동기화 방법

  - Thread 동기화가 필요한 이유

    - 공유 데이터를 여러 프로세스가 동시에 액세스하면 시간적인 차이 등으로 인하여 잘못된 결과를 만들어 낼 수 있음. 한 프로세스가 위험 부분을 수행하고 있을 때, 즉 공유 데이터를 액세스하고 있을 때는 다른 프로세스들은 절대로 그 데이터를 액세스하지 못 하도록 처리해야 함

###  1. Mutex (Mutual Extension, 상호 배제)

  - 각 Thread 가 동시에 동일한 주소에 접근하는 현상을 예방하기 위해, 한 Thread 가 주소에 접근했을 때 다른 Thread 의 접근을 막는 방법  
  - **<u>공유된 자원의 데이터 혹은 임계영역(Critical Section) 등에 하나의 Process 혹은 Thread가 접근하는 것을 막아줌(즉, 동기화 대상이 하나)</u>**
  - Mutex 관련 주요 함수

    - lock() : 잠금을 획득
    - lockInterruptibly() : 현재 Thread 가 중단되지 않는 한 잠금을 획득
    - unlock() : 잠금을 해제
`※ Lock 과 Unlock 함수가 호출되는 사이가 해당 Thread 의 임계영역(Critical Section)`  
`※ 임계영역(Critical Section) : 다중 프로그래밍 운영체제에서 여러 프로세스가 데이타를 공유하면서 수행될 때 각 프로세스에서 공유 데이터를 접근(Access)하는 프로그램 코드 부분`

###  2. Semaphore

  - 리소스의 상태를 나타내는 간단한 카운터와 같은 개념
  - 일반적으로 비교적 긴 시간을 확보하는 리소스에 대해 사용하며, 운영체제의 리소스를 경쟁적으로 사용하는 다중 프로세스에서 행동을 조정하거나 또는 동기화 시키는 기술
  - **<u>공유된 자원의 데이터 혹은 임계영역(Critical Section) 등에 여러 Process 혹은 Thread가 접근하는 것을 막아줌(즉, 동기화 대상이 하나 이상)</u>**
~~~
※ 세마포어는 운영체제 또는 커널의 지정된 저장장치 내의 값으로서, 각 프로세스는 이를 확인하고 변경할 수 있음.  
확인된 세마포어의 값에 따라 그 프로세스가 즉시 자원을 사용할 수 있거나,  
이미 다른 프로세스에 의해 사용 중이라는 사실을 알게 되면 재시도 전에 일정 시간을 기다려야 함.  
세마포어는 이진수(0 또는 1)를 사용하거나 또는 추가적인 값을 가질 수 있음. 세마포어를 사용하는 프로세스는 그 값을 확인하고,  
자원을 사용하는 동안에는 그 값을 변경함으로써 다른 세마포어 사용자들이 기다리도록 해야 함.
~~~

  - Semaphore 관련 주요 함수

    - acquire() : 퍼밋을 획득하여 하나가 사용 가능하거나 스레드가 중단될 때까지 차단(parameter 로 Int 값을 받을 수도 있음 -> 주어진 Int 수의 허가를 획득)
    - acquireUninterruptibly() : 허가를 얻어 사용할 수 있을 때까지 차단
    - availablePermits() : 사용 가능한 현재 허가 수 반환
    - release() : 허가를 해제하여 세마포어로 반환(parameter 로 Int 값을 받을 수도 있음 -> 주어진 Int 수의 허가를 해제)

###  3. Mutex 와 Semaphore 의 차이점

  - **<u>가장 큰 차이점은 관리하는 동기화 대상의 갯수 -> Mutex는 동기화 대상이 오직 하나뿐일 때, Semaphore는 동기화 대상이 하나 이상일 때 사용</u>**

  - Semaphore는 Mutex가 될 수 있지만 Mutex는 Semaphore가 될 수 없음  
`(Mutex 는 상태가 0, 1 두 개 뿐인 binary Semaphore)`

  - Semaphore는 소유할 수 없는 반면, Mutex는 소유가 가능하며 소유주가 이에 대한 책임을 가짐  
`(Mutex 의 경우 상태가 두개 뿐인 lock 이므로 lock 을 가질 수 있음)`

  - Mutex의 경우 Mutex를 소유하고 있는 Thread 가 이 Mutex 를 해제할 수 있음. 하지만 Semaphore의 경우 이러한 Semaphore 를 소유하지 않는 Thread 가 Semaphore를 해제할 수 있음

  - Semaphore는 시스템 범위에 걸쳐있고 파일시스템 상의 파일 형태로 존재하나, Mutex는 프로세스 범위를 가지며 프로세스가 종료될 때 자동으로 Clean up 됨


## Ⅲ. 실제 업무에서 활용하는 동기화

  - Java - synchronized 샘플코드
    - Not-Synchronized : 각 스레드가 따로 동작하여 최종 결과가 20을 넘음
![image](https://user-images.githubusercontent.com/78402243/158015522-aad1dd2b-268d-45f8-9b2a-97a0c3a6aa08.png)
    - Synchoronized : 동기화 하여 공유 데이터에 접근을 안전하게 함(Thread-safe)
![image](https://user-images.githubusercontent.com/78402243/158015557-67d51827-0a00-4690-9932-b8a229b386e2.png)

  - Java - Object.wait(), Object.notify(), Object.notifyAll()

    - **<u>공통사항 : 호출하는 스레드가 반드시 고유 락을 갖고 있어야 함 -> synchronized 블록 내에서 호출되어야 함</u>**

    - Object.wait() : 갖고 있던 고유 락을 해제하고, 스레드를 잠들게 함
    - Object.notify() : 잠들어 있던 스레드 중 임의로 하나를 골라 깨움
    - Object.notifyAll() : 호출로 잠들어 있던 스레드 모두 깨움

    - 연습 샘플코드 (http://happinessoncode.com/2017/10/05/java-object-wait-and-notify/ -> 해당 블로그 참고한 BlockingQueue 연습)

![화면 캡처 2022-03-12 215038](https://user-images.githubusercontent.com/78402243/158018653-62a1f536-4313-4117-9858-2630aa831418.png)

![화면 캡처 2022-03-12 215100](https://user-images.githubusercontent.com/78402243/158018648-071ca1c6-5926-4ac3-8a50-17f7afe13597.png)



   
  - HandlerThread 를 활용한 동기화 샘플 코드
<img width="635" alt="handlerThreadSample" src="https://user-images.githubusercontent.com/78402243/158060051-94d7aef2-4835-41d6-84c0-ced7a445b92f.png">


※ 참고 자료
  - https://jwprogramming.tistory.com/13 : 세마포어와 뮤텍스
  - https://developer.android.com/reference/java/util/concurrent/locks/Lock : Lock
  - https://developer.android.com/reference/kotlin/androidx/compose/foundation/MutatorMutex : MutatorMutex (?)
  - https://developer.android.com/reference/java/util/concurrent/Semaphore : 세마포어