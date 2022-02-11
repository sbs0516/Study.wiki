## **MVVM / MVP 패턴에 대한 이해**

1. MVP
    - Model + View + Presenter 를 합친 용어
    - ![MVP Image](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FCiXz0%2FbtqBQ1iMiVT%2FstaXr7UO95opKgXEU01EY0%2Fimg.png)
    - MVP 패턴의 동작 순서

      1. View 를 통해 Action 입력
      2. View 는 Presenter 에 데이터 요청
      3. Presenter 는 Model 에게 데이터를 요청
      4. Model 은 Presenter 에서 요청 받은 데이터를 응답
      5. Presenter 는 View 에게 데이터를 응답
      6. View 는 Presenter 가 응답한 데이터를 이용하여 화면을 나타냅니다.

    - MVP 패턴의 장점 : View와 Model의 의존성이 없음
    - MVP 패턴의 단점 : View와 Model 사이의 의존성은 해결되었지만, View와 Presenter 사이의 의존성이 높아짐


2. MVVM
    - Model + View + View Model 을 합친 용어
    - ![MVVM](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FCiXz0%2FbtqBQ1iMiVT%2FstaXr7UO95opKgXEU01EY0%2Fimg.png)

    - MVVM 패턴의 동작 순서

      1. View 를 통해 Action 입력
      2. View에 Action 이 들어오면 Command 패턴으로 View Model에 Action 을 전달
      3. View Model은 Model 에게 데이터를 요청
      4. Model 은 View Model 에게 요청 받은 데이터를 응답
      5. View Model 은 응답 받은 데이터를 가공하여 저장
      6. View는 View Model 과 Data Binding 하여 화면에 표시

    - MVVM 패턴의 장점 : View 와 Model 사이의 의존성이 없음. 또한 Command 패턴과 Data Binding 을 사용하여 View 와 View Model 사이의 의존성 또한 제거
    - MVVM 패턴의 단점 : View Model 의  설계가 어려움 