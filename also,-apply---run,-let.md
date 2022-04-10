## also, apply / run, let

![image](https://user-images.githubusercontent.com/78402243/162611319-12d354e5-94ac-463f-b958-7a0130a8f3ad.png)

1. also

- 수신 객체 람다가 전달된 수신 객체를 전혀 사용 하지 않거나 수신 객체의 속성을 변경하지 않고 사용하는 경우 also 를 사용

```kotlin
inline fun <T> T.also(block: (T) -> Unit): T {
    block(this)
    return this
}
```
ex)
```kotlin
class Book(author: Person) {
    val author = author.also {
      requireNotNull(it.age)
      print(it.name)
    }
}
```
```kotlin
class Book(val author: Person) {
    init {
      requireNotNull(author.age)
      print(author.name)
    }
}
```

2. apply

- 수신 객체 람다 내부에서 수신 객체의 함수를 사용하지 않고 수신 객체 자신을 다시 반환 하려는 경우에 apply 를 사용

```kotlin
inline fun <T> T.apply(block: T.() -> Unit): T {
    block()
    return this
}
```

```kotlin
inline fun <T> T.also(block: (T) -> Unit): T {
    block(this)
    return this
}
```
ex)
```kotlin
val peter = Person().apply {
    name = "Peter"
    age = 18
}
```
```kotlin
val clark = Person()
clark.name = "Clark"
clark.age = 18
```

3. run

- 어떤 값을 계산할 필요가 있거나 여러 개의 지역 변수의 범위를 제한하려면 run 을 사용
- 매개 변수로 전달된 명시적 수신객체 를 암시적 수신 객체로 변환할 때 run()을 사용

```kotlin
inline fun <T, R> T.run(block: T.() -> R): R {
    return block()
}
```

ex)
```kotlin
val inserted: Boolean = run {
    // person 과 personDao 의 범위를 제한 합니다.
    val person: Person = getPerson()
    val personDao: PersonDao = getPersonDao()
    // 수행 결과를 반환 합니다.
    personDao.insert(person)
}
fun printAge(person: Person) = person.run {
    // person 을 수신객체로 변환하여 age 값을 사용합니다.
    print(age)
}
```
```kotlin
val person: Person = getPerson()
val personDao: PersonDao = getPersonDao()
val inserted: Boolean = personDao.insert(person)
fun printAge(person: Person) = {
    print(person.age)
}
```

4. let

- 지정된 값이 null 이 아닌 경우에 코드를 실행해야 하는 경우
- Nullable 객체를 다른 Nullable 객체로 변환하는 경우
- 단일 지역 변수의 범위를 제한 하는 경우

```kotlin
inline fun <T, R> T.let(block: (T) -> R): R {
    return block(this)
}
```

ex)
```kotlin
getNullablePerson()?.let {
    promote(it)
}
val driversLicence: Licence? = getNullablePerson()?.let {
    licenceService.getDriversLicence(it) 
}
val person: Person = getPerson()
getPersonDao().let { dao -> 
    dao.insert(person)
}
```
```kotlin
val person: Person? = getPromotablePerson()
if (person != null) {
  promote(person)
}
val driver: Person? = getDriver()
val driversLicence: Licence? = if (driver == null) null else
    licenceService.getDriversLicence(it)
val person: Person = getPerson()
val personDao: PersonDao = getPersonDao()
personDao.insert(person)
```

※ 참고 자료
- https://medium.com/@limgyumin/%EC%BD%94%ED%8B%80%EB%A6%B0-%EC%9D%98-apply-with-let-also-run-%EC%9D%80-%EC%96%B8%EC%A0%9C-%EC%82%AC%EC%9A%A9%ED%95%98%EB%8A%94%EA%B0%80-4a517292df29
