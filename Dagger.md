# Dagger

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