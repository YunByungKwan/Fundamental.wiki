### Coroutine에 대해 설명
코루틴을 이름 그대로 해석해 보자면 co + routine으로 나눌 수 있구요.<br>
co는 협력하다라는 의미이고, routine은 태스크, 그래서 함수라고 볼 수 있습니다.<br>
그래서 협력하는 함수라고 할 수 있는데요.<br>
일반적인 함수는 함수에 처음 진입해서 리턴문을 만나면 빠져 나오게 됩니다.<br>
코루틴의 가장 큰 특징은 함수에 처음 진입해서 리턴문을 만나기 전에 중간에<br>
잠깐 중지됐다가 다시 함수를 재개할 수 있는 특징이 있습니다.<br>
잠깐 중지됐다가 재개되기 위해서 필요한 것은 재개될 위치와 이전까지 수행된 상태일 것입니다.<br>
그래서 코루틴은 Continuation Passing Style과 상태 머신이 이 역할을 수행합니다.<br>
그래서 이렇게 동작하는 코루틴을 사용했을 때의 장점은 비동기적인 코드를<br>
동기적으로 짤 수 있기 때문에 가독성이 좋은 특징이 있습니다.<br>

### suspend 함수가 동작하는 원리?
suspend 키워드가 붙은 코루틴 함수는 컴파일되면 suspend 키워드가 사라지게 됩니다.<br>
그리고 Continuation Passing Style과 상태 머신이 사용되구요.<br>
그래서 예를 들면 suspend함수 안에 2개의 비동기적으로 동작하는 또 다른 suspend 함수가<br>
있다고 가정해 보겠습니다.<br>
컴파일되면 when구문으로 비동기 함수가 호출된 부분들을 기준으로 나뉘게 됩니다.<br>
이게 중단점 위치들을 레이블링한 것이구요. 이 레이블링값이 재개될 위치로 사용됩니다.<br>
그리고 상태 머신은 현재까지 수행된 값들을 저장하는 다시 말해서 지금까지의 상태들을<br>
저장하고 이를 suspend 함수의 파라미터로 넘겨서 동작하게 됩니다.<br>

### Job에 대해 설명
- 아무것도 반환하지 않는 백그라운드 작업에 사용된다
- Job은 이전 상태로 돌아가지 않는다

### Deferred에 대해 설명
- 

### launch vs async (둘다 비동기)
- `launch`
- `async`
  - async블록에서 예외가 발생할 경우 예외는 결과에 첨부된다.
  - await()을 호출하면 예외가 있을 경우 예외가 전파된다
### suspend 함수의 원리
suspend 키워드를 붙이면 함수가 실행되다가 중간에 멈췄다가 다시 이 멈춘 시점부터 재개될 수 있는 함수가 됩니다.<br>
이러한 일이 가능하기 위해서는 멈춤 시점의 상태를 저장할 수 있어야 하고 재개될 위치 역시 저장할 수 있어야 됩니다.<br>
그래서 suspend 함수가 컴파일되면 CPS변환과 상태 머신을 활용해서 위의 기능을 수행하게 됩니다.<br>  
예를 들어서 functionA라는 suspend 함수 안에 간단히 0, 1, 2라는 suspend 함수가 있다고 가정해 보겠습니다.<br>
functionA는 컴파일되면 switch문이 생기고 각 suspend 함수가 switch문에 0, 1, 2 순으로 라벨링이 됩니다.<br>
이 라벨이 위치를 나타냅니다.<br>
그리고 상태 머신 객체가 생겨서 현재 상태를 저장하고, 파라미터에는 continuation이 추가되서 여기에 값을 넘깁니다.<br>

### viewModelScope
viewModelScope 안에 정의된 코루틴들은 ViewModel이 제거되었을 때 자동으로 취소되기 때문에 편리하다.
ViewModel의 onCleard()가 호출될 때 이 스코프는 취소된다.

### SupervisorJob
- supervisorJob의 children들은 독립적으로 실패할 수 있다.
- child 중 하나가 실패하면 supervisorJob도 실패하나 다른 child들은 영향이 없다

- 코루틴 잡은 exception이 일어나면 부모와 자식 모두에게 전파된다
- supervisorjob은 독립적으로 일어나게 됩니다

### `동시성` vs `병렬성`
`동시성`은 <U><B>단일 코어</B></U>에서 예를 들어 <U>2개 쓰레드(Thread A, Thread B)</U>가 번갈아가면서 작업을 수행하는 것을 말함<br>
동시에 처리되는 것처럼 보이지만 사실 단일 코어이기 때문에 Task #1, Task #2를 번갈아 가면서 수행하는 것임.<br>
- Thread X [Core 1]: ---Task #1---&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Task #1---&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Task #1--->
- Thread Y [Core 1]: &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Task #2---             &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;---Task #2--->
<br>

`병렬성`은 <U><B>2개 이상의 코어</B></U>에서 2개의 Task(#1, #2)를 수행해야 한다면 각각의 코어의 Thread 1개가 Task #1과 #2를 수행하는 것을 말함<br>
- Thread X [Core 1]: ---------Task #1--------->
- Thread Y [Core 2]: ---------Task #2--------->

### CoroutineContext(인터페이스임)
- 코루틴 컨텍스트(CoroutineContext)에는 코루틴 컨텍스트를 상속한 요소(Element) 들이 등록될 수 있고, 각 요소들이 등록 될때는 요소의 고유한 키를 기반으로 등록된다.
- 코루틴 이름, 실행 스레드, 예외 핸들러 등이 정의된 코루틴의 실행 환경 정보라고 생각해도 좋음
- CoroutineContext의 구현체는 3가지 종류가 있다.
  - EmptyCoroutineContext: 특별히 컨텍스트가 명시되지 않을 경우 이 singleton 객체가 사용됩니다.
  - CombinedContext: 두개 이상의 컨텍스트가 명시되면 컨텍스트 간 연결을 위한 컨테이너 역할을 하는 컨텍스트 입니다.
  - Element: 컨텍스트의 각 요소들도 CoroutineContext 를 구현합니다.

### CoroutineScope
- 기본적으로 CoroutineContext 하나만 멤버 속성으로 정의하고 있는 인터페이스

  ```kotlin
  public interface CoroutineScope {
      public val coroutineContext: CoroutineContext
  }
  ```
- GlobalScope

  ```kotlin
  object GlobalScope : CoroutineScope {
      override val coroutineContext: CoroutineContext get() = EmptyCoroutineContext
  }
  ```

### Coroutine Dispatcher
- 코루틴을 시작하거나 재개할 스레드를 결정하기 위해 코루틴 디스패처가 사용된다
- 모든 코루틴 디스패처는 CoroutineDispatcher 인터페이스를 구현해야 한다.
- 코루틴 스코프에 디스패처가 설정되어 있지 않으면 기본적으로 Dispatchers.Default를 사용
- 혹은 사전에 미리 정의된 Dispatcher를 사용 (Default, IO, Main, Unconfined)
  - Main: 애플리케이션 메인 스레드(single thread)에서 EventLoop를 이용해 코루틴의 실행을 스케쥴링함
  - Default: CPU사용이 주를 이루는 작업에 사용
  - IO: Network, Disk I/O가 주를 이루는 작업에 사용
  - Unconfined: 코루틴(Continuation)이 재개(suspend->resume) 되는 스레드에서 바로 실행
- 혹은 dispatcher를 직접 구현해서 코루틴 빌더의 CoroutineContext 파라미터로 전달

### Coroutine Builder
- 일시 중단 람다를 받아 그것을 실행시키는 코루틴을 생성하는 함수
  - async()
  - launch()
  - runBlocking()
    - 주어진 블록이 완료될 때까지 현재 스레드를 멈추는 새로운 코루틴을 생성하여 실행하는 코루틴 빌더
    - IO스케줄러로 들어오는 데이터를 Flow를 활용해 데이터를 처리하고 싶을때 or Unit test 코드를 작성할 때 빼고는 안쓰는게 좋다고 한다.
  - withContext
  - produce

### 채널(Channel)
- 서로 다른 코루틴 간에 데이터를 공유할 수 있도록 도와줌
### launch vs async(CoroutineScope의 확장함수)
- launch는 Job을 반환한다.
- async는 Deferred<T> 객체를 반환한다.

- async 코루틴 빌더는 항상 모든 예외들을 잡아 결과 객체인 Deferred객체를 통해 노출합니다. 그러므로 이러한 코루틴 빌더의 CoroutineExceptionHandler 역시 아무런 효과가 없다.

### 액터
- 상태 액세스를 단일 스레드로 한정하고 다른 스레드가 채널로 상태 수정을 요청하게 할 수 있다.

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