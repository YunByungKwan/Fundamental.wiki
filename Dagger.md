- Activity/Fragment는 Dagger가 자동으로 생성할 수 없다.<br>
  따라서 Activity/Fragment에서는 필드 삽입만 가능하다.<br>
  참고로, 필드 삽입은 생성자 삽입을 할 수 없는 Android프레임워크 클래스에서만 사용해야 한다.<br>
- DaggerActivity 혹은 DaggerFragment를 사용하지 않았을 경우, AppComponet.inject()를 호출할때<br>
  Activity는 super.onCreate() 전에 호출<br>
  Fragment는 
- @Inject: Dagger그래프에서 인스턴스를 가져오고 싶을때 붙인다.
- @Provides는 프로젝트가 소유하지 않은 클래스(Retrofit 인스턴스)를 제공하는 방법을 Dagger에게 알릴 수 있다.
- @Binds는 인터페이스를 구현할 때 사용하기를 권장한다.(Android Developer사이트에 나와 있음)
- 모듈은 객체를 제공하는 방식에 관한 정보를 의미론적으로 캡슐화하는 방법이다.
- @Inject와 함께 생성자 삽입을 사용할 때는 클래스에 범위 주석을 추가하고<br>
  Dagger 모듈을 사용할 때는 @Provides 메서드에 범위 주석을 추가한다.<br>
- @ContributesAndroidInjector: 이 어노테이션을 붙인 메서드의 return타입에 대한 AndroidInjector를 생성한다.<br>
  SubComponent가 없을때 사용하는 어노테이션인 것 같다.<br>

Android에서 Dagger를 사용하기 위한 3가지 방법이 있다.
- Component Module Scope를 모두 직접 기술해서 사용하는 방법<br>
  보일러플레이트 코드가 너무 많아져서 이렇게 잘 안쓴다.
  ```kotlin
  override fun onCreate(savedInstanceState: Bundle?) {
      ...
      val mainComponent: MainComponent = (application as MyApplication).appComponent.mainComponent().create()
      // Member-Injection
      mainComponent.inject(this@MainActivity)
      // Provision
      var coffee2: Coffee = mainComponent.coffee()
  }
  ...
  interface MainComponent {
      fun inject(activity: MainActivity)
  }
  ```
- DispatchingAndroidInjector를 제공하는 방법
  - AndroidInjectionModule 추가
  - ActivityBindingModule 추가
  - AndroidInjector <Activity 또는 Fragment> 상속(SubComponent interface에 상속)
  - AndroidInjector.Factory<Activity 또는 Fragment> 상속
  - Application 단위 클래스에서 HasAndroidInjector를 상속하고 androidInjector()메서드를 구현하기
  - 각 Activity/Fragment에서 AndroidInjection.inject()로 의존성 주입을 완료
- 안드로이드 기반클래스(DaggerApplication, DaggerActivity, DaggerFragment)로 제공하는 방법
  - Component에 AndroidSupportInjectionModule 추가
  - AppComponent에서 AndroidInjector<MyApplication> 상속
  - Member-Injection Method inject() 제거

### Dagger에 대해 설명
Dagger는 의존성주입 프레임워크입니다.<br>
Dagger는 어노테이션을 통해서 컴파일 타임에 의존성을 주입합니다.<br>
<br>

### @Provides와 @Binds의 차이점에 대해 설명
@provides는 ~~~입니다.<br>
@Binds는 ~~~입니다.<br>
<br>