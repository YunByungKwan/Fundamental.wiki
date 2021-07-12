### onSaveInstanceState()와 onRestoreInstanceState에 대해 설명
- onSaveInstanceState()는 <U>onPause() ~ onStop()</U> 사이에 호출되며, Bundle(key, value형태로 저장)을 통해서 데이터를 저장할 수 있음
- onRestoreInstanceState()는 <U>onStart() ~ onResume()</U> 사이에 호출되며, 저장했던 Bundle로부터 데이터를 복구할 수 있음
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
일반 View들은 시스템에서 onDraw() 메서드를 호출함으로써 메인 쓰레드에서 화면을 그립니다.<br>
이에 반해서 서피스뷰는 백그라운드 쓰레드에서 강제로 화면에 그리는 뷰를 말합니다.<br>

### 화면 회전시 사라지는 것
- 액티비티 내 변수는 값이 초기화된다.
- TextView, Button은 초기화되는데 EditText에 쓴 글자는 유지되고 있음

### 화면 회전시 초기화를 막는 방법
- onSaveInstanceState()와 onRestoreInstanceState를 사용
- ViewModel을 사용 (ViewModel의 일반 변수도 유지가 된다. ViewModel은 화면 회전해도 init이 계속 불리지 않음)