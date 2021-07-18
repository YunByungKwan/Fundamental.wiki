<details>
<summary>ViewModel</summary>
<div markdown="1">
<br>
<B>MVVM 패턴에 대해 설명</B><br>
MVVM패턴은 View와 ViewModel Model로 이루어진 디자인 패턴입니다.<br>
View는 화면에 보이는 레이아웃 구조를 담당하며 UI와 관련된 로직을 수행합니다.<br>
ViewModel은 View와 연결된 데이터와 명령을 구현하고 변경 알림 이벤트를 통해서 상태 변경을 View에게 알립니다.<br>
Model은 데이터를 가진 클래스입니다. 일반적으로 데이터를 액세스하거나 캐싱이 필요한 서비스 또는 레포지토리와 함께 사용됩니다.<br>
<br>
<B>MVVM패턴의 장/단점에 대해 설명</B><br>
MVVM패턴은 View와 ViewModel Model별로 모듈화하기 때문에<br>
UI관련 코드와 데이터 관련 코드를 분리할 수 있고 테스트가 수월한 장점이 있습니다.<br>
또한 안드로이드에서는 보통 AAC의 ViewModel과 LiveData 그리고 Databinding을 결합해서 MVVM패턴을 구현합니다.<br>
그래서 AAC의 ViewModel을 사용할 경우, ViewModel이 Activity나 Fragment의 라이프 사이클을 인지하고 있기 때문에<br>
화면 회전 같은 구성 변화에도 데이터를 유지할 수 있는 장점이 있습니다.<br>
<br>
<B>AAC의 ViewModel에 대해서 설명</B><br>
AAC의 ViewModel은 컴포넌트의 생명 주기에 따라서 상태 정보나 데이터를 관리하기 쉽게 도와주는 클래스입니다.<br>
그래서 예를 들면 화면 회전 같은 구성 변화에도 UI와 관련된 데이터를 보존할 수 있습니다.<br>
<br>
<B>AAC의 ViewModel과 MVVM의 ViewModel의 차이점에 대해 설명</B><br>
먼저 AAC의 ViewModel은 컴포넌트의 생명 주기에 따른 데이터의 관리를 도와주는 클래스입니다.<br>
그리고 MVVM의 ViewModel은 View와 연결된 데이터와 명령을 구현하고 변경 알림 이벤트를 통해서 상태 변경을 View에게 알리는 역할을 합니다.<br>
따라서 두 ViewModel은 역할이 다르지만, AAC의 ViewModel과 LiveData 그리고 DataBinding을 이용해서 MVVM의 ViewModel을 구현할 수 있습니다.<br>
<br>
<B>MVP패턴에 대해서 설명</B><br>
MVP패턴은 View와 Presenter, Model의 구조로 이루어진 패턴입니다.<br>
MVP패턴은 View를 통해 사용자 액션이 들어오면 View는 Presenter에게 데이터를 요청하고<br>
Presenter는 Model에게 데이터를 요청합니다.<br>
Model이 Presenter에게 데이터를 응답하면 Presenter는 View에게 데이터를 응답하고 View는 사용자에게 이를 보여줍니다.<br>
MVP패턴의 단점은 View와 Presenter 사이의 결합도가 매우 높다는 점입니다.<br>
<br>
<B>MVP와 MVVM 패턴의 차이점에 대해서 설명</B><br>
MVP패턴은 View와 Presenter의 의존성이 높습니다.<br>
반면에 MVVM패턴은 View와 ViewModel의 의존성을 없앴기 때문에 각 계층을 독립적으로 모듈화해서 개발할 수 있습니다.<br>
<br>
<B>ViewModel의 onCleared() 함수는 Activity/Fragment 라이프 사이클 중 언제 호출될까요</B><br>
onCleared() 함수는 Activity의 onStop() ~ onDestroy() 사이, Fragment의 onDestroyView() ~ onDestroy() 사이에 호출됩니다.<br>
<br>
</div>
</details>

<br>
