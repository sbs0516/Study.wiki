# Java의 Collections
## Ⅰ. Java Collection Framework 의 상속 기본 구조
![image](https://user-images.githubusercontent.com/78402243/159115129-4c3f4ba8-5611-433f-a737-f698bf059fdd.png)

## Ⅱ. List, Map, Set 의 기본 이해

인터페이스 | 구현 클래스 | 특징
---|:---:|---:
List | LinkedList, Stack, Vector, ArrayList | 순서가 있고 중복을 허용하며, Index 로 원소에 접근이 가능. 크기가 가변적임
Set | HashSet, TreeSet | 순서가 없고 중복을 허용하지 않음(중복되지 않는 데이터를 찾을 때 자주 활용). 검색 속도가 빠르고 Index 대신 iterlator 를 사용
Map | HashMap, TreeMap, HashTable, Properties| key 와 Value 의 한쌍으로 이루어지는 데이터의 집합. Key 값의 중복을 허용하지 않고 순서가 없음. 검색 속도가 빠르고 Index 대신 iterlator 를 사용

### 1. List

  - LinkedList : 양방향 포인터 구조로 데이터의 삽입/삭제가 빠르지만 ArrayList 보다 검색 속도는 느림
    - 단일 연결리스트 : 각 노드에 자료 공간과 하나의 포인터 공간이 있고, 각 노드의 포인터는 다음 노드를 가리킴
    - 이중 연결리스트 : 단일 연결리스트와 비슷하나, 포인터 공간이 두 개가 있고 각각의 포인터는 앞과 뒤의 노드를 가리킴
    - 원형 연결리스트 : 마지막 노드와 첫 노드를 연결시켜 원형으로 만든 구조
    - 이중 원형 연결리스트 : 이중 연결리스트의 마지막 노드와 첫 노드를 연결시켜 원형으로 만든 구조
~~~
※ 배열 : 각 Data 마다 고유한 index 가 있어서 탐색에는 매우 유리하지만 삽입/삭제 시에 상당히 불리함  
LinkedList 는 이러한 배열의 단점을 해결하기 위해 나옴. 삽입은 삽입할 노드의 위치의 이전노드, 다음노드와 연결만 해주면 되고,  
삭제도 마찬가지로 삭제하고 싶은 노드에 연결되어 있는 앞 뒤의 노드를 서로 이어주면 되지만,  
탐색을 할 경우엔 첫 번째 노드부터 순서대로 비교해야 하는 단점이 있음.  
따라서, 상황에 따라서 배열과 LinkedList 를 알맞게 사용하는 것이 중요
~~~

~~~
ArrayList 는 원래 Doubling 이었으나, 내부 코드 확인해보니 1.5배로 바뀌었다.
코틀린에서는 List 를 많이 씀
~~~

  - Stack : Data 의 삽입/추출이 후입선출(LIFO) 구조로 되어 있음

    - push() : Data 삽입
    - pop() : Data 추출
    - peek() : Data 값 반환(추출 X)
    - search() : Data 검색

  - Vector : 자동으로 동기화를 보장해주며, ArrayList 에 동기화가 보장되도록 최적화한 클래스

    - addElement() : Data 삽입 
    - elementAt() : Data 추출
    - size() : Vector 내 Data 수 반환
    - insertElementAt() : Vector 의 중간에 삽입
    - setElementAt() : Vector 내 Data 수정
    - indexOf() : Vector 내 Data 검색 -> index 반환
    - contains() : Data 존재 유무 확인

`※ ArrayList 와 Vector 의 차이`

![image](https://user-images.githubusercontent.com/78402243/159121122-f3a8b6f0-82d1-4870-886b-39f5e0a87225.png)


  - ArrayList : 동기화를 보장하지 않으며, 배열에 동적 메모리 증가 기능을 구현한 클래스

    - add() : Data 삽입
    - get() : Data 추출
    - toArray() : ArrayList 로부터 배열을 얻어낼 때 사용
    - contains() : Data 의 존재 유무 확인
    - size() : ArrayList 의 요소 개수를 얻어낼 때 사용

### 2. Set

  - HashSet : 인스턴스의 hash 값을 기준으로 저장하기 때문에 순서를 보장하지 못 함. Null 을 허용하며 TreeSet 보다 삽입/삭제가 빠름

    - add() : Data 삽입
    - next() : Data 추출(iterator 사용)
    - remove() : Data 삭제
    - contains() : Data 존재 유무 확인
    - size() : HashSet 의 요소 개수 반환

  - LinkedHashSet : hashSet 과 기본적으로 같으나 입력된 순서를 보장함

  - TreeSet : 이진 탐색 트리 기반. 데이터가 오름차순으로 정렬되며, 삽입/삭제는 느리지만 검색/정렬이 빠름

### 3. Map : List, Set 은 순서나 집합의 개념이라면 Map 은 검색의 개념이 추가된 인터페이스

  - HashMap : key 값에 중복이 없고 순서를 보장하지 않음. Null 을 허용하며 검색이 가장 뛰어남

    - put() : Data 삽입
    - get() : Data 추출, argument 값은 key 사용

  - LinkedHashMap : HashMap 과 기본적으로 같으나 입력된 순서를 보장함

  - TreeMap : 이진 탐색 트리 기반으로 key 와 value 값을 저장. key 기준으로 오름차순으로 정렬하고 빠른 검색이 가능하나, 저장 시 정렬 기능으로 시간이 걸림

  - HashTable : 동기화가 보장되어 병렬 프로그래밍이 가능하나 HashMap 보다 처리 속도가 느림

    - put() : Data 삽입
    - get() : Data 추출, argument 값은 key 사용

## Ⅲ. 주요 클래스 비교

### 1. ArrayList VS LinkedList
  
  - ArrayList : 단방향 포인터 구조로 순차 접근에 유리하며 배열을 기반으로 데이터를 저장함 -> Data 의 삽입/삭제가 느리고 검색이 빠름
  - LinkedList : 양방향 포인터 구조로 삽입할 노드의 이전과 다음 노드의 포인터를 연결하여 데이터를 저장 -> Data 의 삽입/삭제가 빠르고 검색이 느림

### 2. HashSet VS HashMap

  - HashSet : Set Interface 를 구현. 객체 형식으로 Data 를 저장하며 중복 Data 를 허용하지 않음. equal(), hashCode() 메소드를 구현하여 중복 검사
  - HashMap : Map Interface 를 구현. key-value 형식으로 Data 를 저장하며 중복 key 값을 허용하지 않음. 동기화가 보장되지 않음

### 3. LinkedHashSet VS LinkedHashMap

  - LinkedHashSet : 내부적으로 LinkedHashMap 을 사용함. LinkedHashSet -> HashSet -> LinkedHashMap -> HashMap
  - LinkedHashMap : key-value 값을 Data 로 한다는 점이 LinkedHashSet 과 다름. 마찬가지로 순서를 보장함

### 4. TreeSet VS TreeMap

  - TreeSet : 하나의 노드에 value 와 두 개의 자식 노드를 참조하기 위한 두 개의 변수로 구성되어 있음. Data 입력 시 부모값과 비교해서 낮은 건 왼쪽, 높은 건 오른쪽으로 자동 정렬됨
![image](https://user-images.githubusercontent.com/78402243/159119927-62a6c236-2e6d-4a26-9011-f3b7316e62cc.png)

  - TreeMap : key 와 value 가 저장된 Map.Entry 를 사용. key 값을 비교하여 순서 정렬
![image](https://user-images.githubusercontent.com/78402243/159119933-93dead83-edd4-4e6f-8a7b-fafee50d2c83.png)


## Ⅳ. Collection의 공간 할당 방식

  - ArrayList : 최초 10 사이즈의 배열 생성 후, Data 갯수가 더 많아지면 1.5배의 배열을 새로 생성하여 Data 를 옮긴 후 기존 배열 삭제

![image](https://user-images.githubusercontent.com/78402243/159121789-dde46771-79f3-4658-886b-3f3b68f59022.png)

  - Set, Map : put() -> putVal() -> resize() 로 넘어가면서 Capacity 확장

![image](https://user-images.githubusercontent.com/78402243/159122920-2f29f02d-72dc-469f-ad8e-68bca35bae45.png)

![image](https://user-images.githubusercontent.com/78402243/159122928-3fbf0416-a4d0-4e1d-8e01-4d4963084929.png)


- HashSet과 LinkedHashSet의 차이. 각각 언제 쓰면 좋을까
- HashMap과 LinkedHashMap의 차이. 각각 언제 쓰면 좋을까