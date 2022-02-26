## Ⅰ. Handler 란?
  - Main Thread 와 Worker Thread 가 동시에 UI 작업을 진행하지 못 하기 때문에, Worker Thread 에서 Main Thread 로 Message(Runnable)을 보내주는 역할을 함
    - UI 작업은 모두 Main Thread 에서만 진행되어야 함

※ Main Thread 와 Worker Thread

    - 앱은 하나의 Process 위에서 여러 개의 (Multi) Thread 가 움직이는 구조
    - 그러나 Multi Thread 로 UI 를 업데이트할 경우 교착/경합 등 여러 이상현상이 발생할 수 있으므로, UI 는 Main Thread 에서만 작업할 수 있도록 허용함
    - Activity, Service, Broadcast Receiver, Application 같은 컴포넌트의 생명주기 메소드와 그 안의 메소드 호출은 Main Thread 에서 실행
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

<br>
<br>

![Handler](https://user-images.githubusercontent.com/78402243/155556708-791ac746-afc0-4246-8246-494207d863fb.png)

## Ⅲ. Handler 의 생성자

  - Handler() `@Deprecated`
  - Handler(Handler.Callback callback) `@Deprecated`
  - Handler(Looper looper)
  - Handler(Looper looper, Handler.Callback callback)
  
  - Handler 는 Looper 와 연결되어 있고, 결국 기본 생성자는 생성자를 호출하는 Thread 의 Looper 를 사용하겠다는 것을 의미함
    - Main Thread 의 Looper 는 앱 프로세스가 시작할 때 ActivityThread 에서 생성됨

※ Background Thread 에서 Handler 기본 생성자를 사용하려면? Looper 가 필요
~~~
val handler = Handler()
handler.postDelayed({
    //TO DO
})
~~~
  - 위 코드는 Looper 가 준비되어 있지 않음
~~~
val handler = Handler()
Looper.prepare()
handler.postDelayed({
    //TO DO
})
Looper.loop()
~~~
  - 위 코드처럼 Looper 를 준비해줘야 오류가 나지 않음(?) -> <u>확인 필요</u>

## Ⅳ. Message 와 Message Queue
  - Message Queue 는 ArrayBlockingQueue보다는 LinkedBlockingQueue에 가까움
    - ArrayBlockingQueue : 배열에 노드를 추가하는 방식
    - LinkedBlockingQueue : 변수에 다음 노드에 대한 링크를 가지는 방식

  - Message 클래스는 다섯 개의 변수를 갖고, Message 를 만들 때 이 변수에 값을 넣음(private 변수도 여러 개 있음)
    - public int what;
    - public int arg1;
    - public int arg2;
    - public Object obj;
    - public Messenger replyTo;
  - post(), sendXxx() 메소드에서 실행 시간(what)이 전달되고, 나중에 호출한 것이라도 타임 스탬프가 앞서면 큐 중간에 삽입됨
  - obtain() 메소드
    - Message 를 생성할 때는 Object Pool 에서 가져오는 Message.obtain() 메소드나 Handler의 obtainMessage() 메소드 사용을 권장
    - Handler 의 obtainMessage() 는 Message.obtain() 을 다시 호출함

~~~
public final Message obtainMessage(int what, int arg1, int arg2, @Nullable Object obj) {
        return Message.obtain(this, what, arg1, arg2, obj);
    }
~~~
~~~
오브젝트 풀은 Message에 정적 변수로 있고(여기서도 링크로 연결됨) Message를 최대 50개까지 저장  
그리고 Looper.loop() 메소드에서 Message를 처리하고 나서 recycleUnChecked() 메소드를 통해 Message를 다시 초기화해서 재사용  
오브젝트 풀이 최대 개수에 도달하지 않았다면 오브젝트 풀에 Message를 추가한다.  
new Message()와 같이 기본 생성자로 생성해서 값을 채워도 동작에는 문제가 없어 보이지만 Message 처리가 끝나면 불필요하게 풀에 Message를 추가하면서 금방 풀의 최대 개수에 이름
Message를 풀에서 가져와서(여분이 없으면 새로 생성) 풀에 돌려줘야지 따로 생성해서 풀에 돌려주면 자원이 낭비됨  
Handler 에서 Message를 처리하는 게 아니라, 값을 전달하기 위한 용도로 Message를 대신 사용해서 주고받는 경우에만 Message 기본 생성자를 사용할 것
~~~

  - `obtain() 은 아직 이해가 부족함. 조금 더 자세한 공부가 필요. 위 박스 안의 내용이 이해가 어려움`


※ 참고 자료
  - https://brunch.co.kr/@mystoryg/84
  - https://junghun0.github.io/2019/09/07/android-thread-handler/
