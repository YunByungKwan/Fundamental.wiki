## Kotlin

### Kotlin의 data class와 Java의 class의 차이점에 대해 설명

Kotlin의 data class는 Java class와 달리 equals(), hashCode(), toString(), copy() 메소드를 자동으로 만들어 줍니다.<br>
또 다른 특징으로는 상속이 불가능하고, getter/setter 메서드를 별도로 정의하지 않아도 되서 편리하다는 장점이 있습니다.<br>


<details>
<summary>코틀린 특징</summary>
<div markdown="1">
<br>
<B>코틀린의 장점에 대해 설명</B><br>
1. 자바와 100% 상호 호환되며 JVM에서 동작합니다.<br>
2. 타입 추론 기능이 있습니다.<br>
3. 객체 지향 프로그래밍과 함수형 프로그래밍이 모두 가능합니다.<br>
4. null값에 대해 안정적입니다.<br>
- 코틀린은 기본적으로 null을 허용하지 않고, null을 허용하는 nullable타입이 따로 존재합니다.<br>
- safe call 등을 사용해서 null에 대해 안전하게 코드를 작성할 수 있습니다.<br>
<br>
<B>정적 타입 언어와 동적 타입 언어에 대해 설명</B><br>
1. 정적 타입 언어란 데이터 타입을 컴파일 시점에 결정하는 언어입니다.(ex. c++, java)<br>
2. 동적 타입 언어란 데이터 타입을 런타임에 결정하는 언어입니다.(ex. python, javascript)<br>
<br>
<B>타입 추론에 대해 설명</B><br>
타입 추론이란 문맥상 타입을 자동으로 유추하는 것을 말하며, 꼭 명시적으로 타입을 지정하지 않아도 됩니다.<br>
<br>
<B>순수 함수(Pure Function)에 대해 설명</B><br>
순수 함수는 동일한 입력에 대해서 항상 같은 결과를 반환하는 함수를 말합니다.<br>
<br>
<B>순수 함수의 장점</B><br>
1. 결과값을 예측할 수 있기 때문에 테스트, 디버깅에 유리합니다.<br>
2. 여러 가지 다른 함수들과 조합해도 부작용이 없습니다.<br>
<br>
<B>일급 객체(First Class Citizen)에 대해 설명</B><br>
일급 객체의 조건은 3가지가 있습니다.<br>
1. 변수에 할당할 수 있어야 합니다.<br>
2. 함수의 인자로 전달이 가능합니다.<br>
3. 함수의 반환값에 사용할 수 있어야 합니다.<br>
<br>
<B>고차 함수(High-Order Function)에 대해 설명</B><br>
고차 함수는 함수를 다른 함수의 매개 변수, 인자, 반환값에 적용한 함수를 말합니다.<br>
<br>
<B>코틀린 컴파일 과정</B><br>
<img src="https://workingdev.net/images/kotlin-compilation-process.png" alt="My Image"><br>
코틀린 파일(.kt) -> 바이트 코드(.class) (코틀린 컴파일러에 의해)<br>
<br>
<B>코틀린 class를 자바 class로 변환할때 앞에 어떤 키워드가 붙나</B><br>
final키워드가 붙습니다.<br>
<br>
<B>코틀린에서 상속하기 위해서 사용하는 키워드는 무엇인지</B><br>
open 키워드를 사용합니다.<br>
오버라이드하고 싶은 메서드나 프로퍼티도 open을 붙여야 합니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>apply, run, with, also, let</summary>
<div markdown="1">
<img src="https://miro.medium.com/max/10840/1*qgUKSwzEicuHwaQBgN5UFw.png" alt="My Image"><br>
1. run – this, 블록 내 마지막값의 타입 반환<br>
2. with – this, 블록 내 마지막값의 타입 반환<br>
3. apply – this, 원래 객체 타입 반환<br>
4. also – it, 원래 객체 타입 반환<br>
5. let – it, 블록 내 마지막값의 타입 반환<br>
</div>
</details>

<br>

<details>
<summary>지연 초기화</summary>
<div markdown="1">
<br>
<B>지연 초기화에 대해 설명</B><br>
지연 초기화는 객체를 나중에 초기화하는 것을 말합니다.<br>
코틀린은 기본적으로 클래스의 프로퍼티가 null값을 가질 수 없기 때문에<br>
객체의 정보를 나중에 얻을 수 있는 경우 즉 바로 초기화할 수 없는 상황에서 지연 초기화를 사용합니다.<br>
지연 초기화는 lateinit과 by lazy 키워드를 통해서 할 수 있습니다.<br>
lateinit은 var로 선언된 프로퍼티만 가능하며 프로퍼티에 대한 게터와 세터를 사용할 수 없습니다.<br>
lazy는 val에서만 사용 가능하며 호출 시점에 by lazy{…} 블록 부분의 초기화를 진행합니다.<br>
그리고 val이므로 값을 다시 변경할 수 없다는 특징이 있습니다.<br>
<br>
<B>by lazy의 모드에 대해 설명</B><br>
by lazy는 3가지 모드가 있습니다.<br>
SYNCHRONIZED는 디폴트 설정이며 락을 사용해서 단일 스레드만이 사용하는 것을 보장합니다.<br>
PUBLICATION은 다중스레드가 접근할 수 있지만, 처음 초기화된 값이 반환 값으로 사용됩니다.<br>
NONE은 락을 사용하지 않기 때문에 다중 스레드가 접근할 수 있고 빠릅니다. 하지만 값의 일관성을 보장할 수 없다는 단점이 있습니다.<br>
</div>
</details>

<br>

<details>
<summary>is와 as</summary>
<div markdown="1">
<br>
<B>is키워드에 대해 설명</B><br>
is키워드는 타입을 체크하는데 사용되고 타입 체크가 끝나면
컴파일러가 자동으로 타입 캐스팅을 해줍니다.(스마트 캐스트)<br>
<br>
<B>as키워드에 대해 설명</B><br>
as키워드는 자료형을 변환하는데 사용됩니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>Null safety</summary>
<div markdown="1">
<br>
<B>엘비스 연산자(?:)</B><br>
엘비스 연산자는 null일때의 값을 지정할 수 있는 연산자입니다.<br>
Ex) val str = s ?: "Empty" (s가 null일때 "Empty"로 초기화)<br>
<br>
<B>Safe call 연산자(?.)</B><br>
Safe call 연산자는 null이 아닐 경우에만 함수를 호출합니다.<br>
<br>
<B>안전한 자료형 반환 연산자(as?)</B><br>
as?연산자는 자료형 변환시 발생하는 오류를 방지할 수 있습니다.<br>
Ex) val str: String? = 128 as String 는 exception이 발생하며, val str: String? = 128 as? String으로 하면 exception이 발생하지 않고 null로 초기화합니다.<br>
<br>
<B>Null값 아님 보증 연산자(!!)</B><br>
!!연산자를 사용하면 null값이 아님을 명시하는 것이며, null일 경우 exception이 발생합니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>함수형 프로그래밍</summary>
<div markdown="1">
<br>
함수형 프로그래밍은 순수 함수(pure function)를 조합하고<br>
공유 상태(shared state), 변경 가능한 데이터(mutable data) 및 부작용(side-effects)을 피해서<br>
프로그래밍하는 것을 말합니다.<br>
함수형 프로그래밍은 명령형(imperative)이 아닌 선언형(declarative)이며<br>
애플리케이션의 상태는 순수 함수를 통해 전달됩니다.<br>
</div>
</details>

<br>

<details>
<summary>Enum 클래스</summary>
<div markdown="1">
<br>
<B>코틀린의 Enum 클래스의 특징에 대해 설명</B><br>
Enum 클래스의 Enum 상수는 익명 클래스를 선언할 수 있습니다.<br>
<br>
<B>Enum 클래스끼리 상속이 가능한지?</B><br>
Enum 클래스는 인터페이스 구현은 가능하지만, 상속은 불가능합니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>위임(Delegation)</summary>
<div markdown="1">
<br>
<B>코틀린의 위임(Delegation)에 대해서 설명</B><br>
위임은 by키워드와 함께 사용합니다.<br>
위임을 사용하면 위임된 클래스가 가진 멤버를 참조 없이 호출할 수 있습니다.<br>
그리고 위임을 사용하는 이유는 코틀린은 무분별한 상속을 막기 위해서 기본적으로 final 클래스이기 때문에<br>
위임을 사용하면 상속 없이 클래스를 상속한 효과를 얻을 수 있어서 사용됩니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>map과 flatMap</summary>
<div markdown="1">
<br>
<B>코틀린의 map과 flatMap의 차이점</B><br>
map과 flatMap 모두 iterable한 대상을 순회하면서 그 원소를 조작할 수 있는 함수들입니다.<br>
차이점은 flatMap 함수는 map과 달리 꼭 iterable한 값을 반환해야 하는 점이 다릅니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>`==` vs `===`</summary>
<div markdown="1">
<br>
<B>`==` 연산자</B><br>
코틀린의 ==는 내부적으로 equals() 메서드를 호출해서 객체의 동등성을 비교합니다.<br>
<br>
<B>`===` 연산자</B><br>
코틀린의 ===연산자는 자바에서 객체의 참조를 비교할 때 사용하는 == 연산자와 같습니다.<br>
<br>
</div>
</details>

# Collection

### List vs MutableList
read-only인지 차이

### ArrayList vs LinkedList
- ArrayList
  - 내부에 배열을 두고 데이터를 추가하면 해당 배열에 set하는 식으로 처리한다.
  - 내부 배열의 size가 커져야 할 때 기존 배열을 copy하고 1.5배 size 늘린 새 배열을 만들어 기존 데이터를 넣는다.
  - 데이터 접근 O(1) (index를 통해 접근하기 때문)
  - 데이터를 중간에 삭제하거나 추가할 경우, 뒤의 데이터를 shift해야 하므로 O(N)
  - 내부에 배열로 되어있기 때문에, 연속된 메모리 공간을 사용한다. 인덱스로 접근하면 인덱스로 접근한 원소만 가져오지 않고, 주변의 블럭도 캐시로 읽어들인다.
- LinkedList