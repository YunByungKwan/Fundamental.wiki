### onSaveInstanceState()와 onRestoreInstanceState에 대해 설명
- onSaveInstanceState()는 <U>onPause() ~ onStop()</U> 사이에 호출되며, Bundle(key, value형태로 저장)을 통해서 데이터를 저장할 수 있음
- onRestoreInstanceState()는 <U>onStart() ~ onResume()</U> 사이에 호출되며, 저장했던 Bundle로부터 데이터를 복구할 수 있음
<br>
<B>안드로이드의 쓰레드에 대해 설명</B><br>
안드로이드는 싱글 쓰레드 모델이 적용되고 이 쓰레드를 메인 쓰레드 또는 UI 쓰레드라고 부릅니다.<br>
안드로이드의 UI 변경은 메인쓰레드에서만 할 수 있으며 그 이유는 멀티스레드 환경에서 UI 변경을 할 경우<br>
교착 상태나 경합 상태 등의 문제가 발생할 수 있기 때문입니다.<br>
(쓰레드는 1개의 Looper를 가지며, Looper는 1개의 MessageQueue를 가짐)<br>
<br>
<B>루퍼(Looper)와 메시지 큐, 핸들러(Handler)에 대해 설명</B><br>
루퍼(Looper)는 자신이 속한 스레드의 MessageQueue에 추가되는 Message를 꺼내서 Handler에게 전달하는 역할을 합니다.<br>
루퍼는 TLS(Thread Local Storage)에 저장되고 꺼내집니다.<br>
Looper별로 메시지큐를 가집니다.<br>
메시지큐는 Message를 담는 자료 구조입니다. 메시지큐는 LinkedBlockingQueue 구조에 가깝습니다.변수에 다음 노드에 대한 링크를 가지는 방식<br>
핸들러(Handler)는 Message를 MessageQueue에 보내는 일(sendMessage 메서드)과<br>
루퍼로부터 전달받은 Message를 처리하는 일(handleMessage 메서드)을 담당합니다.<br>
핸들러는 Looper와 연결되어 있다.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           
<br>
<B>백그라운드 스레드와 메인 스레드간의 핸들러를 통한 통신 방법은</B><br>
백그라운드 스레드에서 핸들러의 sendMessage()를 통해 메인 루퍼와 연결된 메시지큐로 메시지를 전달합니다. 메인루퍼는 메시지큐에서 메시지를 꺼내서 핸들러에 전달하면 핸들러는 이를 처리합니다. (handleMessage메서드)<br>
<br>

### 핸들러 쓰레드(Handler Thread)에 대해 설명

HandlerThread는 Thread를 상속하고, 내부적으로 Looper를 가지고 있는 클래스입니다.<br>
HandlerThread는 UI와 관련없지만 단일 스레드에서 순차적인 작업이 필요할 경우 사용될 수 있습니다.<br>
예를 들면 좋아요 버튼이나 체크박스가 있을 때 사용자가 이를 눌렀다 취소했다하는 상태값을 별도 DB에 저장하는 경우에 사용될 수 있습니다.<br>

<br>
### Activity <-> Fragment 간 통신 방법에 대해 설명
- Activity -> Fragment로 값 전달
  - Bundle을 사용한다.
  - 인터페이스를 사용한다. (아래 방법과 비슷)
- Activity <- Fragment로 값 전달
  - Fragment에서 Activity의 메서드를 호출한다.

### Fragment <-> Fragment 간 통신 방법에 대해 설명
- AAC ViewModel을 공유해서 통신한다. (Fragment A, Fragment B가 같은 ShareViewModel을 사용하는 형태)
- Bundle을 사용한다.
- 인터페이스를 사용한다. (FragmentB -> FragmentA로 데이터를 보내야 할 때)
  - 인터페이스를 하나 만든다.
  - FragmentB에서 인터페이스의 메서드를 호출한다. (인터페이스 인스턴스 생성도 여기서 해야 함)
  - 호스트 액티비티에서 인터페이스를 구현한다
  - 호스트 액티비티의 인터페이스 구현 내부에서 FragmentA의 메서드를 호출한다

```kotlin
interface FragmentListener {
    fun onTextChange(text: String)
}

FragmentA: Fragment() {
    fun setText(text: String) {
        textView.text = text
    }
}

FragmentB: Fragment() {
    listener.onTextChange("abcd")
}

MainActivity: AppCompatActivity(), FragmentListener {
    override fun onTextChange(text: String) {
        fragmentA.setText(text)
    }
} 
```

### 서피스뷰(SurfaceView)에 대해 설명
- Android의 일반 View들은 Main Thread에서 GDI Thread를 통해 Surface에 그려지게 된다.
- SurfaceView는 GDI Thread가 아닌 다른 Thread에서 그린다.
일반 View들은 시스템에서 onDraw() 메서드를 호출함으로써 메인 쓰레드에서 화면을 그립니다.<br>
이에 반해서 서피스뷰는 백그라운드 쓰레드에서 강제로 화면에 그리는 뷰를 말합니다.<br>
- SurfaceHolder(interface)가 있다. Surface를 가지고 있으며 surface를 관리한다.
- 더블 버퍼링 기법을 사용. SurfaceHolder가 Surface에 미리 그리고, 이 Surface가 SurfaceView에 반영되는 방식.

### 화면 회전시 사라지는 것
- 액티비티 내 변수는 값이 초기화된다.
- TextView, Button은 초기화되는데 EditText에 쓴 글자는 유지되고 있음

### 화면 회전시 초기화를 막는 방법
- onSaveInstanceState()와 onRestoreInstanceState를 사용
- ViewModel을 사용 (ViewModel의 일반 변수도 유지가 된다. ViewModel은 화면 회전해도 init이 계속 불리지 않음)

### 안드로이드에서 크기를 표현하는 단위에 대해 설명
px : 화면상의 한 점을 의미합니다.<br>
<br>
`dp`는 밀도 독립적 픽셀이라고 합니다. `dp`를 사용하면 동일한 디바이스에서 화면 밀도가 바뀌어도 뷰의 크기가 일정하게 유지됩니다.
dp: 화면의 해상도값에 따라서 크기가 조정되는 단위입니다. 160dpi 스크린 해상도에서는 1px, 320dpi 해상도이면 2px만큼 가지는 원리입니다. (크기가 일정)<br>
sp: 텍스트에 적용하기 위해 만들어진 단위입니다. sp는 안드로이드 OS의 글자 크기 설정에서 변경하면 그대로 변경 사항이 적용됩니다.<br>

#### Android의 화면 밀도
|단위|밀도|수치|
|:---:|:---:|:---:|
||ldpi|~120dpi|
|1dp=1px|mdpi|~160dpi|
||hdpi|~240dpi|
|1dp=2px|xhdpi|~320dpi|
|1dp=3px|xxhdpi|~480dpi|
||xxxhdpi|~640dpi|
<br>