### 데이터바인딩(DataBinding)에 대해서 설명
데이터 바인딩은 레이아웃 파일에서 View에 데이터를 결합할 수 있도록 도와주는 라이브러리입니다.<br>
레이아웃 파일에서 최상위 레이아웃을 layout태그로 감싸면, 파스칼 표기법에 의해서 Binding클래스가 생성되고<br>
이를 이용해서 findViewById없이 View에 접근할 수 있습니다.<br>
그리고 xml파일에서 variable태그로 데이터를 선언하고 Kotlin파일에서 연결하면<br>
이 variable을 사용해서 xml 안에서 직접 View에 데이터를 할당할 수도 있습니다.<br>

### 데이터 바인딩을 사용하면 데이터가 바인딩되는 원리에 대해 설명
데이터 바인딩 설정을 하고 xml 최상위 레이아웃을 layout 태그로 감싸면 xml에 대한 바인딩 클래스가 생성이 됩니다.<br>
xml파일 이름이 main_activity면 MainActivityBinding의 이름으로 바인딩 클래스가 생성되고 실제 데이터와 뷰의 결합은<br>
MainActivityBindingImpl클래스에서 이루어지게 됩니다.<br>
<br>
제가 확인해봤던 것은 TextView에 데이터를 바인딩한다고 했을때<br>
BindingImpl 클래스의 executeBindings 함수 내부에서 setText함수를 사용해서 바인딩하는 것으로 확인했습니다.<br>
 
### BindingAdapter가 무엇인지 설명
BindingAdapter는 View의 attribute를 정의하고 로직을 작성하는데 사용됩니다.<br>
BindingAdapter어노테이션을 붙여서 정의하며 안드로이드의 기본적인 View들은 이미 BindingAdapter가 정의되어 있습니다.<br>
만약 View의 기본 attribute와 BindingAdapter로 새롭게 정의한 attribute가 서로 겹치는 경우<br>
새롭게 정의한 attribute가 우선 적용되는 특징이 있습니다.<br>

### Two-way-databinding에 대해 설명
Two-way-databinding은 @={} 으로 사용합니다.<br>
Two-way-databinding을 사용하면 ViewModel이 있는 경우에 View에서 ViewModel로 데이터 전달이 가능합니다.<br>

