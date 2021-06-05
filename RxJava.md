# RxJava

<B>데이터 흐름을 정의한다?</B><br>
Observable.just(1,2,3,4,5,6)에서 1 - 6까지의 데이터 흐름을 정하는 것을 말한다.<br>
메서드 체이닝이 데이터 흐름이 아닌듯<br>
<br>
<B>RxJava에 대해 설명</B><br>
RxJava는 리액티브 프로그래밍을 자바에서 할 수 있도록 도와주는 라이브러리입니다.<br>
<br>
<B>Reactive 프로그래밍이 무엇인지 설명</B><br>
리액티브 프로그래밍은 데이터 흐름과 전달에 관한 프로그래밍 패러다임입니다.<br>
데이터의 흐름을 먼저 정의하고 데이터가 변경되었을 때 연관되는 함수나 수식이 업데이트되는 방식입니다.<br>
<br>
<B>옵저버 패턴(Observer Pattern)에 대해서 설명</B><br>
옵저버 패턴은 객체의 상태 변화를 관찰하는 옵저버들을 객체에 등록하고,<br>
상태 변화가 발생할 때마다 메서드 등을 통해서 객체가 직접 옵저버들에게 통지하는 디자인 패턴입니다.<br>
<br>
<B>RxJava는 어떤 식으로 동작하나요</B><br>
먼저 데이터를 발행하는 Observable 객체를 정의합니다.<br>
Observable이 연산될 스레드와 옵저버가 관찰할 스레드를 지정합니다.<br>
구독을 하게 되면 데이터가 발행되고 이를 관찰하고 있는 옵저버가 콜백을 받아 데이터를 처리하는 방식으로 동작하게 됩니다.<br>
<br>
<B>subsribeOn()과 observeOn()의 차이점에 대해서 설명</B><br>
subscribeOn() 함수는 Observable에서 구독자가 subscribe()함수를 호출했을 때 데이터 흐름을 발행하는 스레드를 지정하는 함수입니다.<br>
observeOn() 함수는 처리된 결과를 구독자에게 전달하는 스레드를 지정하는 함수입니다.<br>
observeOn()함수를 호출하면 이후 동작하는 스레드가 바뀌게 됩니다.<br>
<br>
<B>Computation 스케줄러와 IO 스케줄러의 차이점에 대해 설명</B><br>
Computation 스케줄러는 CPU 갯수만큼 스레드를 생성하고, IO 스케줄러는 매번 스레드를 새로 생성합니다.<br>
Computation 스케줄러는 일반적인 계산 작업에 사용되고, IO 스케줄러는 네트워크 통신, DB 쿼리 등에 사용됩니다.<br>
<br>
<B>트렘펄린 스케줄러에 대해 설명</B><br>
트렌펄린 스케줄러는 새로운 스레드를 생성하지 않고 현재 스레드에 무한한 크기의 대기 Queue를 생성하는 스케줄러입니다.<br>
모든 작업을 메인 스레드에서 작업하고 큐에 작업을 넣고 하나씩 실행하는 방식입니다.<br>
<br>
<B>RxJava의 subscribe()함수에 대해 설명</B><br>
Observable은 subscribe()함수를 호출해야 비로소 변화한 데이터를 구독자에게 발행합니다.<br>
(just()함수만 호출하면 데이터를 발행하지 않음)<br>
<br>
<B>RxJava를 사용한 이유</B><br>
RxJava를 쓰지 않아도 Retrofit의 call 인터페이스의 enqueue메서드를 통해서 비동기 통신이 가능합니다.<br>
하지만 RxJava를 사용하면 callback형식이 아니라 체이닝 형식으로 비동기 처리를 쉽게 구현할 수 있고 코드를 단순화할 수 있기 때문에 사용했습니다.<br>
<br>
<B>Observable, Single, Completable, Maybe, Flowable에 대해 설명</B><br>
<table border="1">
    <th>이름</th>
    <th>데이터 발행 가능 수</th>
    <th>이벤트</th>
      <tr>
        <td>Observable</td>
        <td>여러 개(무한)</td>
        <td>3개 (onNext, onComplete, onError)</td>
      </tr>
      <tr>
        <td>Single</td>
        <td>1개</td>
        <td>2개 (onSuccess, onError)</td>
      </tr>
      <tr>
        <td>Maybe</td>
        <td>0 ~ 1개</td>
        <td>3개 (onSuccess, onError, onComplete)</td>
      </tr>
      <tr>
        <td>Completable</td>
        <td>X</td>
        <td>2개 (onComplete, onError)</td>
      </tr>
</table>
<br>
- Observable은 데이터의 변화가 발생하는 데이터 소스입니다.<br>
- Single은 Observable의 특수한 형태로 데이터가 발행됨과 동시에 종료되는 객체입니다.<br>
- Maybe는 Observable의 특수한 형태로 최대 1개의 데이터를 발행할 수 있으며 데이터 없이도 완료될 수 있습니다.<br>
- Completable은 DB에 insert하거나 update하는 경우에 사용됩니다.<br>
<br>
<B>Flowable에 대해 설명</B><br>
Flowable은 RxJava2에서 새로 도입된 클래스로 배압 이슈를 위해 별도 분리한 클래스입니다.<br>
Flowable에는 기본적으로 128개의 버퍼가 있으며 배압 이슈가 발생했을 때 데이터를 버퍼에 저장합니다.<br>
(Flowable을 사용하는 경우: 10,000개 이상의 처리 작업, 네트워크 통신, DB 작업)<br>
<br>
<B>배압(BackPressure)에 대해 설명</B><br>
배압은 소비자가 데이터를 소비하는 속도보다 생산자가 데이터를 생성하는 속도가 빠를때를 말합니다.<br>
<br>
<B>Hot observable과 Cold observable의 차이점에 대해 설명</B><br>
Hot Observable은 구독자의 존재 여부와 상관없이 데이터를 발행하는 Observable입니다.<br>
구독자는 Hot Observable이 발행하는 데이터를 처음부터 모두 수신할 것을 보장할 수 없습니다. (Hot Observable의 예: 키보드 이벤트, 마우스 이벤트...)<br>
Cold Observable은 구독을 할때 아이템이 발행되는 Observable입니다. (Observable, Single, Maybe등은 다 차가운 Observable)<br>
<br>
<B>Subject클래스에 대해 설명</B><br>
Subject클래스는 차가운 Observable을 뜨거운 Observable로 바꿔줍니다.<br>
Subject의 특성은 Observable과 구독자의 특성을 모두 가지고 있어서 데이터를 발행할 수도 있고 데이터를 바로 처리할 수도 있습니다.<br>
<br>
<B>RxJava의 map()과 flatMap()의 차이점</B><br>
map()과 flatMap()함수 모두 Observable로부터 받아온 데이터를 새로운 형태로 가공하는데 사용되는 함수입니다.<br>
차이점은 map()함수는 일대일로 입력값을 다른값으로 변환하지만, flatMap()함수는 일대일 혹은 일대다의 Observable을 반환합니다.<br>
<br>
<B>구독자(Subscriber), 옵저버(Observer), 소비자(Consumer)</B><br>
다 데이터 수신자라고 생각하면 될듯(RxJava 문서에도 명확하게 구분하고 있진 않다고 함)<br>
<br>
<B>Flowable의 버퍼 전략에 대해 설명</B><br>
public final Flowable<T> onBackpressureBuffer()<br>
public final Flowable<T> onBackpressureBuffer(boolean delayError)<br>
public final Flowable<T> onBackpressureBuffer(int capacity, Action onOverflow)<br>
public final Flowable<T> onBackpressureBuffer(long capacity, Action onOverflow, BackpressureOverflowStrategy overflowStrategy)<br>
<br>
첫번째 오버로딩은 기본 값(128개)의 버퍼 개수가 있다
두번째 오버로딩은 delayError 여부를 지정할 수 있습니다. true면 예외가 발생했을 때 버퍼에 쌓인 데이터를 모두 처리할 때까지 예외를 던지지 않고, false면 예외가 발생했을 때 바로 다운스트림에 예외를 던집니다. delayError의 기본값은 false입니다.
세번째 오버로딩은 capacity 인자로 버퍼의 개수를 지정하고 onOverflow 인자에 버퍼가 넘쳤을 때 실행할 동작을 지정합니다.
마지막 오버로딩은 버퍼가 가득 찼을 때 추가로 실행하는 전략을 지정할 수 있습니다. RxJava에서 지정할 수 있는 전략은 다음과 같습니다. 
- ERROR: MissingBackpressureException 예외를 던지고 데이터 흐름을 중단합니다.
- DROP_LATEST: 버퍼에 쌓여 있는 최근 값을 제거합니다.
- DROP_OLDEST: 버퍼에 쌓여 있는 가장 오래된 값을 제거합니다.

<br>