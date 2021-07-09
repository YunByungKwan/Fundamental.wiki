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

### launch vs async
- launch는 리턴값이 없다
- async는 Deferred<T> 객체를 리턴한다

코루틴 안에서 일반적인 함수는 호출할 수 없다. suspend를 붙여줘야 한다