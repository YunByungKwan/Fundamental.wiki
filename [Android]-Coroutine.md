### `동시성` vs `병렬성`
`동시성`은 <U><B>단일 코어</B></U>에서 예를 들어 <U>2개 쓰레드(Thread A, Thread B)</U>가 번갈아가면서 작업을 수행하는 것을 말함<br>
동시에 처리되는 것처럼 보이지만 사실 단일 코어이기 때문에 Task #1, Task #2를 번갈아 가면서 수행하는 것임.<br>
- Thread X [Core 1]: ---Task #1---&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Task #1---&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Task #1--->
- Thread Y [Core 1]: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Task #2---             &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Task #2--->
<br>

`병렬성`은 <U><B>2개 이상의 코어</B></U>에서 2개의 Task(#1, #2)를 수행해야 한다면 각각의 코어의 Thread 1개가 Task #1과 #2를 수행하는 것을 말함<br>
- Thread X [Core 1]: ---------Task #1--------->
- Thread Y [Core 2]: ---------Task #2--------->


### runBlocking
- 현재 스레드를 blocking하고 동작한다. 그래서 안드로이드에서 UI스레드에서 호출할 경우 ANR이 발생할 수 있다.
- IO스케줄러로 들어오는 데이터를 Flow를 활용해 데이터를 처리하고 싶을때 or Unit test 코드를 작성할 때 빼고는 안쓰는게 좋다고 한다.

### GlobalScope
- GlobalScope는 앱 동작 중 하나만 생성되는 싱글톤(CoroutineScope를 상속받는)

### launch vs async(CoroutineScope의 확장함수)
- launch는 Job을 반환한다.
- async는 Deferred<T> 객체를 반환한다.

### Job vs Deferred
- Job은 아무 타입 파라미터가 없다.
- Deferred는 타입 파라미터가 있는 제네릭 타입
- Deferred 안에는 await() 함수가 정의되어 있다.

코루틴 안에서 일반적인 함수는 호출할 수 없다. suspend를 붙여줘야 한다

코루틴빌더: 코루틴을 만들어주는 함수(launch, async, runBlocking, produce, actor)

일시 중단(suspending) 함수
- delay(), yield(), withContext,withTimeout, withTimeoutOrNull, awaitAll, joinAll

스레드 로컬 스토리지(Thread Local Storage. TLS)
- 쓰레드의 자체 저장소. 쓰레드가 독립적으로 갖는 저장소.

- 스레드 하나에 많은 코루틴이 있을 수 있다
- 하지만 주어진 시간에 하나의 스레드에서 하나의 명령만이 실행될 수 있다
- 같은 스레드에 10개의 코루틴이 있다면 해당 시점에는 하나의 코루틴만 실행된다
- 코루틴이 특정 스레드 안에서 실행되더라도 스레드와 묶이지 않는다
- 코루틴의 일부를 특정 스레드에서 실행하고, 실행을 중지한 다음 나중에 다른 스레드에서 계속 실행하는 것이 가능하다
- 코틀린은 채널(channel), 액터(actor), 상호 배제(mutual exclusions)와 같은 훌륭한 기본형도 제공해 스레드를 블록하지 않고 동시성 코드를 효과적으로 통신하고 동기화하는 메커니즘을 제공
- 비동기 함수를 작성하는 것보다는 <u>suspend함수를 작성하고 async{} or launch{}안에서 호출하는 것이 더 좋다</u>

코틀린에서 동시성 프로그래밍을 수행하는 방법
- 채널(Channels): 코루틴 간에 데이터를 안전하게 보내고 받는데 사용할 수 있는 파이프
- 작업자 풀(Worker pools): 많은 스레드에서 연산 집합의 처리를 나눌 수 있는 코루틴의 풀
- 액터(Actors): 채널과 코루틴을 사용하는 상태를 감싼 래퍼로 여러 스레드에서 상태를 안전하게 수정하는 메커니즘을 제공
- 뮤텍스(Mutexes): 크리티컬 존 영역을 정의해 한 번에 하나의 스레드만 실행할 수 있도록 하는 동기화 메커니즘. 크리티컬 존에 액세스하려는 코루틴은 이전 코루틴이 크리티컬 존을 빠져나올 때까지 일시 정지된다.
- 스레드 한정(Thread confinement): 코루틴의 실행을 제한해서 지정된 스레드에서만 실행하도록 하는 기능
- 생성자: 필요에 따라 정보를 생성할 수 있고 새로운 정보가 필요하지 않을 때 일시 중단될 수 있는 데이터 소스

코루틴 디스패처: 코루틴을 시작하거나 재개할 스레드를 결정하기 위해 코루틴 디스패처가 사용된다. 모든 코루틴 디스패처는 CoroutineDispatcher 인터페이스를 구현해야 한다.
- DefaultDispatcher
- Unconfined

코루틴 빌더: 일시 중단 람다를 받아 그것을 실행시키는 코루틴을 생성하는 함수
- async()
- launch()
- runBlocking()