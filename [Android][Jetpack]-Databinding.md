### 데이터 바인딩을 사용하면 데이터가 바인딩되는 원리에 대해 설명
데이터 바인딩 설정을 하고 xml 최상위 레이아웃을 layout 태그로 감싸면 xml에 대한 바인딩 클래스가 생성이 됩니다.<br>
xml파일 이름이 main_activity면 MainActivityBinding의 이름으로 바인딩 클래스가 생성되고 실제 데이터와 뷰의 결합은<br>
MainActivityBindingImpl클래스에서 이루어지게 됩니다.<br>
<br>
제가 확인해봤던 것은 TextView에 데이터를 바인딩한다고 했을때<br>
BindingImpl 클래스의 executeBindings 함수 내부에서 setText함수를 사용해서 바인딩하는 것으로 확인했습니다.<br>
 
### Databinding과 ViewBinding의 차이는?
