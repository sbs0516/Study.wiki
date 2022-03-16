# Room - Local Database

Ⅰ. 기본 구성요소

  - 데이터베이스 클래스 : 데이터베이스를 보유하고 앱의 영구 데이터와의 기본 연결을 위한 기본 액세스 포인트 역할
  - 데이터 항목 : 앱 데이터베이스의 테이블
  - 데이터 액세스 객체(DAO) : 앱이 데이터베이스의 데이터를 쿼리, 업데이트, 삽입, 삭제하는 데 사용할 수 있는 메서드를 제공

![image](https://user-images.githubusercontent.com/78402243/158613650-e98d280e-c468-42fa-9d22-40f221d42848.png)

Ⅱ. 샘플 코드 구현

  - 데이터 항목 : `Work` 데이터 항목을 정의. 각 `Work` 인스턴스는 앱 테이터베이스의 `work` 테이블에 있는 행 하나를 나타냄
![image](https://user-images.githubusercontent.com/78402243/158621103-6b5559ae-dfbd-4167-86ae-bfca6d421ac3.png)

  - 데이터 액세스 객체(DAO) : `WorkDao`는 앱의 나머지 부분이 `work` 테이블의 데이터와 상호작용하는데 사용하는 메서드를 제공

  - 데이터베이스 : 데이터베이스를 보유할 `WorkDataBase` 클래스를 정의. `WorkDataBase`는 데이터베이스 구성을 정의하고 영구 데이터에 대한 앱의 기본 액세스 포인트 역할을 맡음
    - 클래스에는 데이터베이스와 연결된 데이터 항목을 모두 나열하는 `entities` 배열이 포함된 `@Database` 주석이 필요
    - 클래스는 `RoomDatabase` 를 확장하는 추상 클래스
    - 데이터베이스와 연결된 각 DAO 클래스에서 데이터베이트 클래스는 인수가 0개이고 DAO 클래스의 인스턴스를 반환하는 추상 메서드를 정의해야 함
![image](https://user-images.githubusercontent.com/78402243/158621948-79b9c0c0-14e6-4a5c-be45-6f965e448a18.png)

  - 사용 : databaseBuilder 를 이용하여 데이터베이스 인스턴스 생성(Fragment 에서는 as activity 로 context 불러올 필요가 있음?)
![image](https://user-images.githubusercontent.com/78402243/158622293-894b4e20-6de8-47bf-acbf-eba96558a89d.png)

Ⅲ. Room 항목을 사용하여 데이터 정의

  - 항목 분석 : Room 항목에는 기본 키를 구성하는 하나 이상의 열을 비롯하여 데이터베이스의 상응하는 테이블에 있는 각 열의 필드가 포함되어 있음

  - 기본 키 정의 : 각 Room 항목은 상응하는 데이터베이스 테이블의 각 행을 고유하게 식별하는 기본 키를 정의해야 함
    `※ Room에서 항목 인스턴스에 자동 ID를 할당하게 하려면 @PrimaryKey의 autoGenerate 속성을 true로 설정`
![image](https://user-images.githubusercontent.com/78402243/158630918-0cf140d6-1034-43f9-bdda-33a8c7c531cf.png)

  `※ 더 자세한 기능은 필요 시 다시 한번 공부할 수 있도록 대비`

Ⅳ. Room DAO 를 사용하여 데이터 액세스
