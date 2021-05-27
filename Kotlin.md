## Kotlin

<details>
<summary>코틀린 특징</summary>
<div markdown="1">
<br>
<B>코틀린의 data class와 자바의 class의 차이점에 대해 설명</B><br>
코틀린의 data class는 내부적으로 equals(), hashCode(), toString(), component(), copy() 5가지 함수를 포함합니다.<br>
또한 data class는 내부적으로 getter/setter가 구현되어 있기 때문에 보일러 플레이트 코드를 줄일 수 있습니다.<br>
<br>
<B>코틀린의 특성에 대해 설명</B><br>
1. 정적 타입 지정 언어입니다.<br>
2. 타입 추론의 기능이 있습니다.<br>
3. nullable 타입이 존재합니다.<br>
<br>
<B>코틀린의 장점에 대해 설명</B><br>
1. 자바와 100% 상호 호환되며 JVM에서 동작합니다.<br>
2. 객체 지향 프로그래밍과 함수형 프로그래밍이 모두 가능합니다.<br>
3. null값에 대해 안정적입니다.<br>
- 코틀린은 기본적으로 null을 허용하지 않고, null을 허용하는 nullable타입이 따로 존재합니다.<br>
- safe call 등을 사용해서 null에 대해 안전하게 코드를 작성할 수 있습니다.<br>
<br>
<B>정적 타입 언어와 동적 타입 언어에 대해 설명</B><br>
1. 정적 타입 언어란 데이터 타입을 컴파일 시점에 결정하는 언어입니다.(ex. c++, java)<br>
2. 동적 타입 언어란 데이터 타입을 런타임에 결정하는 언어입니다.(ex. python, javascript)<br>
<br>
<B>타입 추론에 대해 설명</B><br>
타입 추론이란 문맥으로부터 타입을 자동 유추하는 것으로 꼭 명시적으로 타입을 지정하지 않아도 되는 것을 말합니다.<br>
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
코틀린에서는 lateinit과 by lazy 키워드를 통해서 지연 초기화가 가능합니다.<br>
<br>
<B>지연 초기화가 필요한 이유</B><br>
지연 초기화가 필요한 이유는 코틀린에서 기본적으로 클래스에 선언하는 프로퍼티 자료형들이 null을 가질 수 없습니다.<br>
그래서 만약 객체의 초기화를 선언 시점에 할 수 없는 경우에 지연 초기화가 필요합니다.<br>
<br>
<B>lateinit과 lazy의 차이점에 대해 설명</B><br>
lateinit은 var로 선언된 프로퍼티만 가능하며 프로퍼티에 대한 게터와 세터를 사용할 수 없습니다.<br>
lazy는 val에서만 사용 가능하며 호출 시점에 by lazy{…} 정의에 의해 블록 부분의 초기화를 진행합니다.<br>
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
함수형 프로그래밍이란<br>
1. 변경 가능한 상태를 불변 상태로 만들어서 SideEffect를 없애고,<br>
2. 모든 것은 객체이며,<br>
3. 코드를 간결하게 해서 가독성을 높이자라는 컨셉을 가진 프로그래밍입니다.<br>
그래서 순수 함수, 일급 객체, 고차 함수 등의 개념이 사용되는 프로그래밍입니다.<br>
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
위임은 "class CLASSNAME: 자료형 by 위임자"로 사용하며, 위임된 클래스의 멤버를 참조 없이 호출할 수 있습니다.<br>
(자료형은 인터페이스만 가능함)<br>
<br>
<B>위임(Delegation)을 사용하는 이유</B><br>
코틀린은 무분별한 상속을 막기 위해 기본적으로 final 클래스입니다.<br>
여기에 위임을 사용하면 상속과 비슷하게 최종 클래스의 모든 기능을 사용하면서 동시에 기능을 추가 확장 구현할 수 있습니다.<br>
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
차이점은 flatMap 함수는 iterable한 대상의 원소를 다시 펼쳐서 반환을 합니다.<br>
<br>
</div>
</details>

<br>

코틀린 인터페이스>
메서드 안에 구현을 할 수 있다.(자바는 자바8부터 default키워드 사용하면 가능)

코틀린의 클래스와 메서드는 기본적으로 final이다.
클래스에 상속을 허용하려면 open을 붙여야 한다.
오버라이드하고 싶은 메서드나 프로퍼티도 open을 붙여야 한다.
abstract로 선언한 추상클래스는 인스턴스화할 수 없다.

코틀린의 가시성 변경자>
변경자	클래스 멤버	최상위 선언
public	모든 곳에서 볼 수 있다.	모든 곳에서 볼 수 있다.
internal	같은 모듈 안에서만 볼 수 있다.	같은 모듈 안에서만 볼 수 있다.
protected	하위 클래스 안에서만 볼 수 있다.	(최상위 선언에 적용할 수 없음)
private	같은 클래스 안에서만 볼 수 있다.	같은 파일 안에서만 볼 수 있다.

sealed
자바의 equals()
자바에서는 ==를 원시 타입과 참조 타입을 비교할 때 사용한다.
원시타입의 ==는 두 피연산자의 값이 같은지 비교한다(동등성 비교)
참조타입의 ==는 두 피연산자의 주소가 같은지를 비교한다(참조 비교)
코틀린의 equals()
코틀린의 ==는 내부적으로 equals() 메서드를 호출해서 객체를 비교한다
참조 비교는 ===를 사용한다.