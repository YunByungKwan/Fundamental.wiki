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