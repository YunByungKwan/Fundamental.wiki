# Android

<details>
<summary>Android 기본</summary>
<div markdown="1">
<br>
<B>안드로이드의 4대 컴포넌트에 대해 설명</B><br>
액티비티(Activity)는 사용자에게 보여지는 화면을 제공하는 컴포넌트입니다.<br>
자체적인 생명 주기를 가지고 있으며, 하나의 액티비티만 화면에 보여줄 수 있는 특징이 있습니다.<br>
<br>
서비스(Service)는 액티비티와 달리 눈에 보이지 않는 컴포넌트입니다.<br>
서비스의 유형은 포그라운드 서비스, 백그라운드 서비스, 바인드 서비스 3가지가 있습니다.<br>
서비스 자체는 UI Thread에서 실행되며 오래 걸리는 작업을 서비스로 해야 하는 경우에는 서비스 내에<br>
별도의 스레드를 만들어서 작업해야 합니다.<br>
<br>
브로드캐스트 리시버(Broadcast Receiver)는 안드로이드에서 발생하는 특정 이벤트를 수신할 수 있는 컴포넌트입니다.<br>
<br>
콘텐트 프로바이더(Content Provider)는 앱의 데이터를 외부 다른 앱에 공유할 때 사용됩니다.<br>
콘텐트 프로바이더를 구현한 앱의 데이터는 다른 앱에서 contentResolver를 통해서 접근이 가능합니다.<br>
<br>
<B>Activity의 라이프 사이클에 대해 설명</B><br>
그려서 외우기.<br>
<br>
<B>Fragment의 라이프 사이클에 대해 설명</B><br>
그려서 외우기.<br>
<br>
<B>Fragment에 대해 설명</B><br>
Fragment는 태블릿의 등장으로 화면 크기가 커지면서 하나의 화면에 여러 개의 화면을 구성하고,<br>
각 화면의 생명 주기를 관리하기 위해서 생겨났습니다.<br>
<br>
<B>Activity와 Fragment의 차이점 설명</B><br>
Activity는 독립적으로 존재할 수 있는 반면에, Fragment는 독립적으로 존재할 수 없습니다.<br>
<br>
<B>Activity와 Fragment의 통신 방법에 대해 설명</B><br>
ㅇㅇ<br>
<br>
<B>서비스(Service)를 사용한 적 있는지</B><br>
서비스는 FCM을 연동할 때 PUSH 메시지를 받기 위해서 Service를 사용했었습니다.<br>
<br>
<B>서비스의 유형에 대해서 설명</B><br>
1) 포그라운드 서비스: startForegroundService()로 시작하고, 알람을 표시해야 합니다.<br>
2) 백그라운드 서비스: 사용자에게 직접 보이지 않는 작업을 수행하는 서비스입니다.<br>
   (Android 8.0부터 백그라운드에 대한 제한이 있음)<br>
3) 바인딩 서비스: 서버-클라이언트로 상호작용할 수 있는 서비스입니다.<br>
   (서비스는 자신의 호스팅 프로세스의 기본 스레드에서 시작함!!!)<br>
<br>   
<B>브로드캐스트리시버(Broadcast Receiver)의 등록 방법에 대해 설명</B><br>
정적인 등록 방법과 동적인 등록 방법이 있습니다.<br>
정적인 등록 방법은 매니페스트 파일에서 등록하고, 동적인 등록 방법은 코드 상에서 등록합니다.<br>
<br>
<B>콘텐트 프로바이더(ContentProvider)를 사용한 적 있는지</B><br>
네, 사용했던 적이 있습니다. 저는 앨범에서 이미지를 불러올 때 사용했었고, Android github에 있는 콘텐트 프로바이더 샘플앱의 내부 디비에 저장된 데이터를 불러오는 것을 구현했습니다.<br>
<br>
<B>다른 액티비티가 일부만 가리면 어떤 LifeCycle 메서드가 호출되는지?</B><br>
onPause()까지 호출됩니다.<br>
<br>
<B>가린 액티비티가 종료되어 원래 액티비티로 돌아오면 어떤 LifeCycle 메서드가 호출되는지?</B><br>
onResume()이 호출됩니다.<br>
<br>
<B>전체를 가리면 어떤 LifeCycle 메서드가 호출되는지?</B><br>
onStop()까지 호출됩니다.<br>
<br>
<B>전체를 가렸다가 다시 돌아오면 어떤 LifeCycle 메서드가 호출되는지?</B><br>
onRestart() -> onStart()가 호출됩니다.<br>
<br>
<B>케이스 별로 생명주기 메서드가 호출되는 순서(암기할 것)</B><br>
- 시작할 때: onCreate -> onStart -> onResume<br>
- 화면 회전할 때: onPause -> onStop -> onDestroy -> onCreate -> onStart -> onResume<br>
- 다른 액티비티가 위에 뜰 때/전원 키로 화면 OFF할 때/홈 키: onPause -> onStop<br>
- 백 키로 액티비티 종료: onPause -> onStop -> onDestroy<br>
- 백 키로 기존 액티비티에 돌아올 때/홈 키로 나갔다가 돌아올 때: onRestart -> onStart -> onResume<br>
- 다이얼로그 테마 액티비틴 투명 액티비티가 위에 뜰 때: onPause<br>
<br>
<B>액티비티 라이프타임(암기할 것)</B><br>
- 전체 라이프타임: onCreate < onStart, onResume, onPause, onStop < onDestory<br>
- 가시 라이프타임: onStart < onResume, onPause < onStop<br>
- 포그라운드 라이프타임: onResume <  < onPause<br>
<br>
<B>onDestory()가 호출되는 경우가 언제인지 설명</B><br>
onDestroy()가 호출되는 경우는 finish() 메서드가 호출되는 경우 또는 시스템에 의해서 종료될 때 호출됩니다.<br> 
시스템에 의해 종료되는 경우는 앱이 여러 개의 태스크를 사용 중일 때<br>
메모리가 부족하면 백그라운드의 태스크에서 액티비티를 종료합니다.<br>
<br>  
<B>태스크가 무엇인지 설명</B><br>
태스크는 액티비티 작업 묶음 단위입니다.<br>
예를 들어 A, B, C 액티비티가 차례대로 실행된다면 액티비티 백스택에 A,B,C액티비티가 차례대로 쌓이고 이것이 하나의 태스크가 됩니다.<br>
<br>
<B>액티비티의 launch mode에 대해 설명</B><br>
Launch mode는 호출자 액티비티(호출하는 액티비티), 피호출자 액티비티(불려지는 액티비티)가 있을 때, 피호출자 액티비티에 적용하는 속성으로 4가지가 있습니다.<br>
- standard: 태스크의 TopActivity에 매번 새로운 액티비티 인스턴스를 생성해서 호출자 액티비티가 Intent를 전달합니다.
- singleTop: 피호출자 액티비티가 태스크의 TopActivity에 이미 있는 경우 onNewIntent() 메서드로 호출자 액티비티가 Intent를 전달합니다. (TopActivity에 없을 때는 standard와 동일.)
   (onNewIntent는 onCreate처럼 override하는 함수이고 onNewIntent -> onResume으로 넘어감)
- singleTask: 들어갈 태스크가 있을 때, 동일 인스턴스가 있으면 onNewIntent(), 없으면 인스턴스를 생성합니다. 그리고 들어갈 태스크가 없다면 새로운 태스크를 생성합니다.
   (태스크에 인스턴스가 이미 있으면 그 위에 쌓인걸 다 날려버림)
- singleInstance: 태스크에 해당 액티비티 인스턴스가 1개뿐이며 태스크의 유일한 액티비티이다.
   (인스턴스가 이미 있으면 새로운 태스크에 들어가고 다른 액티비티는 원래 태스크에 쌓임)
<br>
<B>taskAffinity에 대해서 설명</B><br>
액티비티가 관련된 태스크에 들어갈 때 참고하는 값입니다. 별도로 지정하지 않으면 앱의 패키지명이 들어갑니다.<br>
<br>
<B>Application 클래스에 대해 설명</B><br>
Application클래스는 앱 프로세스에서 가장 먼저 시작되는 클래스입니다.<br>
앱 프로세스가 떠 있지 않은 상태에서 다른 컴포넌트가 요청을 받으면 앱 프로세스가 생성되고<br>
Application이 먼저 시작됩니다.<br>
<br>
<B>onTrimMemory() 메서드에 대해 설명</B><br>
onTrimMemory() 메서드는 전체 시스템에 메모리가 부족해서 원하는 만큼 백그라운드 프로세스를 실행할 수 없을 때<br>
운영 체제에 의해서 호출되는 메서드입니다.<br>
<br>
<B>onLowMemory() 메서드에 대해 설명</B><br>
onLowMemory() 메서드는 전체 시스템에 메모리가 부족할 때 호출되며,<br>
일반적으로 모든 백그라운드 프로세스가 제거되었을 때 호출됩니다.<br>
<br>
<B>안드로이드의 커널에 대해 설명</B><br>
안드로이드의 커널은 리눅스 커널을 기반으로 불필요한 것을 제거하고<br>
필요한 기능(low memory killer 등)을 확장 패치한 것입니다.<br>
<br>
<B>compileSdkVersion, targetSdkVersion, minSdkVersion 에 대해 설명</B><br>
compileSdkVersion는 컴파일시 어느 버전의 android.jar를 사용할 것인지 지정하는 API레벨을 의미합니다.<br>
컴파일시에만 적용되며 런타임에는 영향을 끼치지 않습니다.<br>
<br>
targetSdkVersion은 애플리케이션이 기기에서 동작할때(런타임) 사용되는 API레벨을 의미합니다.<br>
OS버전 < targetSdkVersion일 경우, OS버전으로 동작<br>
OS버전 > targetSdkVersion일 경우, targetSdkVersion으로 동작<br>
<br>
minSdkVersion은 애플리케이션을 실행하는데 필요한 최소 API레벨을 의미합니다.<br>
기기의 OS버전이 minSdkVersion보다 낮을 경우, 애플리케이션이 설치되지 않습니다.<br>
<br>
<B>RTL이 무엇인지 설명</B><br>
아랍어의 경우는 텍스트를 읽는 방향이 오른쪽에서 왼쪽으로 읽는 RTL입니다.<br>
그래서 아랍어같은 RTL 언어로 서비스를 제공할 경우 이를 설정해야 하는 것으로 알고 있습니다.<br>
<br>
<B>onSaveInstanceState()와 onRestoreInstanceState에 대해 설명</B><br>
onSaveInstanceState()는 onPause() ~ onStop() 사이에 호출되며, Bundle을 통해서 데이터를 저장할 수 있습니다.<br>
onRestoreInstanceState()는 onStart() ~ onResume() 사이에 호출되며, 저장했던 Bundle로부터 데이터를 복구할 수 있습니다.<br>
<br>
<B>안드로이드에서 크기를 표현하는 단위에 대해 설명</B><br>
px : 화면상의 한 점을 의미합니다.<br>
dp: 화면의 해상도값에 따라서 크기가 조정되는 단위입니다. 160dpi 스크린 해상도에서는 1px, 320dpi 해상도이면 2px만큼 가지는 원리입니다. (크기가 일정)<br>
sp: 텍스트에 적용하기 위해 만들어진 단위입니다. sp는 안드로이드 OS의 글자 크기 설정에서 변경하면 그대로 변경 사항이 적용됩니다.<br>
<br>
<B>안드로이드의 쓰레드에 대해 설명</B><br>
안드로이드는 싱글 쓰레드 모델이 적용되고 이 쓰레드를 메인 쓰레드 또는 UI 쓰레드라고 부릅니다.<br>
안드로이드의 UI 변경은 메인쓰레드에서만 할 수 있으며 그 이유는 멀티스레드 환경에서 UI 변경을 할 경우<br>
교착 상태나 경합 상태 등의 문제가 발생할 수 있기 때문입니다.<br>
(쓰레드는 1개의 Looper를 가지며, Looper는 1개의 MessageQueue를 가짐)<br>
<br>
<B>루퍼(Looper)와 핸들러(Handler)에 대해 설명</B><br>
루퍼(Looper)는 자신이 속한 스레드의 MessageQueue에 추가되는 Message를 꺼내서 Handler에게 전달하는 역할을 합니다.<br>
핸들러(Handler)는 Message를 MessageQueue에 보내는 일(sendMessage 메서드)과<br>
루퍼로부터 전달받은 Message를 처리하는 일(handleMessage 메서드)을 담당합니다.<br>
<br>
<B>백그라운드 스레드와 메인 스레드간의 핸들러를 통한 통신 방법은</B><br>
백그라운드 스레드에서 핸들러의 sendMessage()를 통해 메인 루퍼와 연결된 메시지큐로 메시지를 전달합니다. 메인루퍼는 메시지큐에서 메시지를 꺼내서 핸들러에 전달하면 핸들러는 이를 처리합니다. (handleMessage메서드)<br>
<br>
<B>핸들러 쓰레드(Handler Thread)에 대해 설명</B><br>
핸들러 스레드(Handler Thread)는 별도의 루퍼(Looper)와 메시지 큐(Message Queue)를 가지고 있는 클래스입니다. (Java의 Thread는 안드로이드의 Looper를 별도로 가지고 있지 않기 때문에 만들어짐)<br>
<br>
<B>ThreadPool 이란 무엇인가요 ? 몇개의 분리된 스레드에서 사용할 때 효율적으로 하는 방법은 무엇일까요 ?</B><br>
스레드 풀은 스레드를 포함한 리소스를 제한하고 관리하는 방법을 제공합니다.<br>
그리고 대기 상태의 스레드를 유지해서 스레드 종료/생성 오버헤드를 줄일 수 있습니다.<br>
<br>
<B>LMK(Low Memory Killer)에 대해 설명</B><br>
LMK(Low Memory Killer)는 안드로이드에서 가용 메모리가 설정된 Threshold 이하로 떨어지게 되면 우선순 위에 따라서 프로세스를 종료시키는 역할을 합니다.
<br>
<B>안드로이드에서 레이아웃이 그려지는 과정에 대해 설명</B><br>
Activity가 포커스를 얻게 되면 시스템은 Activity의 Root Node를 요청합니다. (setContentView에 세팅한 레이아웃이 Root Node)<br>
View는 레이아웃의 Root Node를 시작으로 레이아웃 트리를 순회하면서 View를 그리기 시작합니다.<br>
View를 그리는 과정은 Measure[메져]->Layout->Draw 3단계로 진행이 됩니다.<br>
측정(Measure) 단계에서 뷰의 크기를 측정하고, 레이아웃(Layout) 단계에서 뷰의 크기와 위치를 결정하고, 그리기(Draw) 단계에서 뷰를 화면에 그립니다.<br>
<br>
<B>View와 ViewGroup의 차이점에 대해서 설명</B><br>
View는 Button, EditText, TextView와 같이 안드로이드에서 UI를 구성하는 기본 요소를 말합니다.<br>
ViewGroup은 ConstraintLayout, LinearLayout과 같이 View 또는 ViewGroup을 포함하는 요소를 말합니다.<br>
<br>
<B>Display, Window, Surface, Canvas, View에 대해서 설명</B><br>
Display는 안드로이드의 화면을 의미합니다.<br>
Window는 1개의 Surface를 가진 틀이라고 할 수 있습니다. 어플리케이션은 Window Manager와 상호작용하면서 Window를 생성합니다. Window Manager는 각각의 Window에 대해서 Surface를 생성하고 어플리케이션에게 전달합니다. 그러면 어플리케이션은 Surface위에 화면을 그립니다. (Window 예시: Dialog, Activity, status bar 등등)
Surface는 픽셀들을 가지고 있는 객체입니다. 2개의 버퍼를 가지고 있다.<br>
Canvas는 실제 UI를 그리기 위한 공간으로 비트맵이 그려지는 공간입니다.<br>
View는 UI를 구성하고 있는 요소로 Window에는 단일 뷰 계층 구조가 연결되어 있으며 모든 Window의 동작을 제공합니다.<br>
<br>
<B>이중 버퍼 렌더링에 대해서 설명해 주세요.</B><br>
스크린에 출력될 화면 데이터는 프레임 버퍼에 저장되는데, 하나의 버퍼만 가지는 경우 이미지가 반복해서 그려지게 되거나, 이미지가 다 그려지지 않아도 화면 주사율 때문에 렌더링을 해야할 때, 다 그려지지 않은 프레임 버퍼가 렌더링이 되어서 이미지가 깜빡이는 Flicker 현상이 나타날 수 있습니다. 이를 해결하기 위해 프레임 버퍼에 바로 렌더링 하지 않고, 다른 버퍼를 만들어서 그 버퍼에 렌더링을 완료 하고, 다음 프레임 버퍼에 옮기는 방식을 사용하여 Flicker 현상을 해결할 수 있습니다.
<br>
<B>Android의 SurfaceView에 대해서 설명해 주세요.</B><br>
SurfaceView는 View를 상속받는 클래스로 SurfaceHolder를 이용해 데이터를 처리합니다. 그리고 보통 안드로이드의 뷰(View)는 onDraw() 메서드를 안드로이드에서 자동으로 호출해서 화면에 그리는데, SurfaceView는 UI스레드와 별도로 백그라운드 스레드를 이용해서 강제로 화면에 그립니다. 대표적으로 동영상이나 게임같이 그래픽 연산처리가 많은 곳에서 SurfaceView가 사용됩니다. SurfaceView는 더블 버퍼링 기법을 사용합니다.
Window가 다시 뭔가를 그려야할때마다 Window의 Surface에서 작업이 수행됩니다. 만약 Surface가 잠기면 그리는데 사용할 수 있는
Canvas가 반환이 되니다. 그럼 Draw Traversal로 인해 각 뷰를 계층적으로 Canvas에 전달하여 UI를 그리기 시작합니다.
완료가 되면 Surface가 잠기고 방금 그린 Buffer가 포그라운드 상태로 바뀌고 Surface Flinger에 의해서 화면에 합성됩니다.
SurfaceView기존의 뷰를 상속받으며, 그래픽처리가 빠른 View 이다. 일반적인 View는 Main Thread에서 캔버스를 그리기 때문에, 그리기를 하는 동안에는 사용자의 입력을 받을 수 없고 그로 인해 반응성이 좋지 못합니다. 그렇다고 그리는 작업을 작업 스레드에서 하고 싶어도 안드로이드 정책상 main thread 이외에서는 할 수가 없습니다. 이때 사용하는게 SurfaceView입니다. 일반 view와 달리 그리기를 onDraw를 호출하는 것이 아닌 스레드를 이용해 강제로 화면에 그려버린다. SurfaceView는 Canvas가 아닌 Surface(= 가상 메모리 화면)에 그리고 그려진 Surface를 화면에 뿌리기 때문에 게임이나 카메라 같은 높은 반응성이 필요한 UI 작업이 필요한 경우 사용할 수 있습니다SurfaceView의 구조는 Surface와 SurfaceHolder 로 구성되며, SurfaceHolder가 Surface에 미리 그리고, 이 Surface가 SurfaceView에 반영하는 구조입니다.
<br>
<B>NDK에 대해서 설명</B><br>
NDK는 안드로이드에서 C나 C++ 같은 네이티브 코드를 사용할 수 있도록 도와주는 툴킷입니다.<br>
<br>
<B>안드로이드 key hash값에 대해서 설명</B><br>
Key Hash는 안드로이드 스튜디오에서 생성하는 signing key의 해시값입니다.<br>
signing키는 PC별로 고유한 값으로 알고 있습니다.<br>
<br>
<B>FCM(Firebase Cloud Messaging)의 원리</B><br>
크게 두가지 과정으로 나뉩니다.
첫번째는 키를 얻는 과정입니다. 앱에서 Firebase서버로 Key를 요청해서 Key를 리턴받습니다. 그러면 이 Key를 서버에 전송해서 DB에 저장합니다.
두번째는 서버에서 데이터를 전송하는 과정입니다. DB에 저장한 키를 가져와서 키값과 데이터를 Firebase 서버에 보내면 Firebase 서버에서 앱으로 데이터를 전달합니다.
<br>
</div>
</details>

<br>

<details>
<summary>Android 런타임</summary>
<div markdown="1">
<br>
<B>안드로이드 런타임(Android RunTime, ART)에 대해 설명</B><br>
기존의 달빅 가상 머신(Dalvik VM)의 한계점을 해결하기 위해서 새로 나온 런타임입니다.<br>
원래는 AOT컴파일러를 기반으로 작동하며, 최근에는 JIT컴파일러와 AOT 컴파일러가 같이 사용됩니다.<br>
<br>
<B>달빅(Dalvik VM)과 ART(Android RunTime)의 차이점에 대해 설명</B><br>
달빅 가상 머신(Dalvik VM)은 JIT 컴파일러를 사용하고<br>
ART(Android RunTime)는 JIT 컴파일러와 AOT 컴파일러를 함께 사용합니다.<br>
<br>
<B>JIT(Just In Time)컴파일러와 AOT(Ahead Of Time)컴파일러의 차이점에 대해 설명</B><br>
JIT(Just In Time)컴파일러는 앱 최초 실행시 자바 코드가 일정 부분 한꺼번에 변환이 되며,<br>
변환된 내용을 메모리에 올려둡니다.<br>
JIT의 단점은 JIT컴파일러가 돌아가는 동안에 하드웨어 부하가 크게 발생하고 배터리 소모가 심한 단점이 있습니다.<br>
또한, 애플리케이션 실행시 실행 부분 전체를 RAM에 상주시켜야 합니다.<br>
<br>
AOT(Ahead Of Time) 컴파일러는 애플리케이션 설치시 한번에 컴파일하여 바이트 코드로 변환해두고 있다가<br>
프로그램 실행시 변환된 코드를 읽어 들이는 방식입니다.<br>
AOT는 설치 공간을 더 많이 차지하고, 애플리케이션 설치 시간이 느리다는 단점이 있습니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>Android Jetpack</summary>
<div markdown="1">

<br>

<details>
<summary>ViewModel</summary>
<div markdown="1">
<br>
<B>ViewModel의 onCleared() 함수는 Activity/Fragment 라이프 사이클 중 언제 호출될까요</B><br>
onCleared() 함수는 Activity의 onStop() ~ onDestroy() 사이, Fragment의 onDestroyView() ~ onDestroy() 사이에 호출됩니다.

<B>MVVM 패턴에 대해 설명</B><br>
MVVM패턴은 MVP패턴에서 파생된 패턴입니다. MVVM 패턴은 비즈니스 및 프레젠테이션 로직을 UI와 완전히 분리하는데 도움이 되며 이를 통해 테스트를 쉽게 할 수 있고 유지 보수에 용이합니다. MVVM패턴은 View와 ViewModel 그리고 Model로 이루어져 있습니다.
View는 화면에 보이는 레이아웃 구조를 담당하며 UI와 관련된 로직을 수행합니다.
ViewModel은 View와 연결된 데이터와 명령을 구현하고 변경 알림 이벤트를 통해서 상태 변경을 View에게 알립니다.
Model은 데이터를 가진 클래스입니다. 일반적으로 데이터를 액세스하거나 캐싱이 필요한 서비스 또는 레포지토리와 함께 사용됩니다.
AAC의 ViewModel에 대해서 설명
AAC의 ViewModel은 컴포넌트의 생명 주기에 따라서 상태 정보나 데이터를 관리하기 쉽게 도와주는 클래스입니다. 그래서 예를 들면 화면 회전 같은 구성 변화에도 UI와 관련된 데이터를 보존할 수 있습니다.

<B>AAC의 ViewModel과 MVVM의 ViewModel은 무슨 차이가 있나요</B><br>
먼저 AAC의 ViewModel은 컴포넌트의 생명 주기에 따른 데이터의 관리를 도와주는 클래스입니다. 그리고 MVVM의 ViewModel은 View와 연결된 데이터와 명령을 구현하고 변경 알림 이벤트를 통해서 상태 변경을 View에게 알리는 역할을 합니다. 따라서 두 ViewModel은 역할이 다르지만, AAC의 ViewModel과 LiveData 그리고 DataBinding을 이용해서 MVVM의 ViewModel을 구현할 수 있습니다.

<B>MVP패턴에 대해서 설명해 주세요.</B><br>
MVP패턴은 View와 Presenter, Model의 구조로 이루어진 패턴입니다. MVP패턴은 View를 통해 사용자 액션이 들어오면 View는 Presenter에게 데이터를 요청하고 Presenter는 Model에게 데이터를 요청합니다. Model이 Presenter에게 데이터를 응답하면 Presenter는 View에게 데이터를 응답하고 View는 사용자에게 이를 보여줍니다.
MVP패턴의 단점은 View와 Presenter 사이의 결합도가 매우 높다는 점입니다.

<B>MVP와 MVVM 패턴의 차이점에 대해서 설명</B><br>
MVP패턴은 View와 Presenter의 의존성이 높습니다. 반면에 MVVM패턴은 View와 ViewModel의 의존성을 없앴기 때문에 각 계층을 독립적으로 모듈화해서 개발할 수 있습니다.
<br>
</div>
</details>

<br>

<details>
<summary>Room</summary>
<div markdown="1">
<br>
<B>Room에 대해 설명</B><br>
Room은 SQLite를 좀 더 편하게 사용할 수 있는 ORM 라이브러리입니다.<br>

<B>ORM(Object Relational Mapping)에 대해 설명</B><br>
ORM(Object Relational Mapping)은 객체와 관계형 데이터베이스의 데이터를 매핑시켜주는 것을 말합니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>LiveData</summary>
<div markdown="1">
<br>
<B>LiveData의 setValue와 postValue의 차이점에 대해서 설명</B><br>
setValue() 함수는 메인 스레드에서 실행되고 LiveData의 값을 설정하는 함수입니다.<br>
내부적으로는 현재 스레드가 메인 스레드인지를 판별해서 아닐 경우 exception을 던집니다.<br>
postValue() 함수는 내부적으로 ExecutorService를 사용해서 백그라운드 스레드에서 비동기적으로 실행되고,<br>
runnable객체를 메인 스레드로 보내서 값을 변경합니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>DataBinding</summary>
<div markdown="1">
<br>
### DataBinding에 대해서 설명
데이터바인딩은 UI 요소와 데이터를 선언적 형식으로 결합할 수 있도록 도와주는 라이브러리입니다.

<B>DataBinding을 사용하신 이유가 무엇인가요</B><br>
DataBinding을 사용한 이유는 MVVM 패턴을 구현하기 위해서입니다. ViewModel의 LiveData를 xml에 연결하기 위해서 사용했습니다.

<B>BindingAdapter가 무엇인지 설명</B><br>
BindingAdapter는 View의 속성을 커스텀으로 정의해서 사용할 수 있도록 하는 역할을 합니다.
<br>
</div>
</details>

<br>
</div>
</details>

<br>

<details>
<summary>WebView관련</summary>
<div markdown="1">
<br>
WebViewClient의 onPageStarted(),shouldOverrideUrlLoading(),onPageFinished()의 호출 순서
shouldOverrideUrlLoading() -> onPageStarted() -> onPageFinished() 순으로 호출됩니다.
1. shouldOverrideUrlLoading(): WebView에서 새로운 URL이 로드될 때 이를 컨트롤할 수 있는 함수이다.
2. onPageStarted(): 페이지 로딩을 시작할 때 호출되는 콜백 함수이다.
3. onPageFinished(): 페이지 로딩을 끝냈을 때 호출되는 콜백 함수이다.
   shouldOverrideUrlLoading()는 언제 쓸까요
1) WebViewClient를 제공한 경우
- shouldOverrideUrlLoading()가 true를 리턴: 현재 WebView가 URL로드를 중단한다.
- shouldOverrideUrlLoading()가 false를 리턴: WebView는 정상적으로 URL로드를 진행한다.
2) WebViewClient를 제공하지 않은 경우
- WebView는 Activity Manager에게 URL에 대한 적절한 처리기를 선택하도록 요청한다.
### JNI(Java Native Interface)에 대해서 설명
JNI는 Java와 네이티브 언어 사이를 연결시켜 주는 인터페이스입니다.<br>

<B>JavaScript와 WebView와의 통신 방법에 대해서 설명</B><br>
JavaScript에서 Android의 메서드를 호출하기 위해서 JavaScriptInterface 어노테이션을 사용합니다.<br>
그리고 안드로이드에서 웹을 호출할때는 loadUrl() 메서드를 사용합니다.<br>
<br>
</div>
</details>

<br>

<details>
<summary>DI(Dependency Injection)</summary>
<div markdown="1">
<br>
의존성 주입(Dependency Injection)에 대해 설명
  의존성 주입(Dependency Injection)은 다른 클래스의 인스턴스를 생성자나 필드를 통해서 주입받는 것을 말합니다.
  Koin에 대해서 설명
  Koin은 순수 코틀린으로 개발된 의존성 주입 라이브러리입니다. Koin은 런타임에 의존성을 주입하며 어노테이션과 리플렉션을 사용하지 않고 delegation을 통해서 의존성을 주입합니다.
  Koin의 동작 원리에 대해 설명해 주세요.
  Koin은 위임(delegation)을 통해서 의존성을 주입하는 것으로 알고 있습니다. 내부 DSL을 통해 설정한 객체를 의존성 주입이 필요한 곳에서 by inject()를 통해서 lazy하게 주입하는 것으로 알고 있습니다.
  (참고….)
  interface A { … }
  class B: A {}
  val b = B()
  class C: A by b
  ->A에서 정의하는 B의 모든 메서드를 C에 위임한다는 뜻.
  B는 A 타입의 private 필드로 C 내에 저장되며, B에서 구현된 모든 A의 메서드는 이를 참조하는 정적 메서드로 생성된다.
- Koin의 DSL 키워드는 뭐가 있나요.
  크게 6가지 정도 있는 것으로 알고 있습니다. 저는 그 중에서 single과 viewModel을 사용했습니다.
  single 키워드는 한번 생성하면 앱이 살아있는 동안 계속 사용할 수 있습니다.
  viewModel은 viewModel 인스턴스를 생성할 때 사용됩니다.
  (Factory 키워드는 injection이 일어날 때마다 인스턴스가 새롭게 생성됩니다.)
- Koin의 장단점에 대해 설명
  Koin의 장점은 프로젝트에 빠르게 적용할 수 있다는 점이 가장 크고 별도의 어노테이션을 사용하지 않기 때문에 컴파일 시간이 단축된다는 장점이 있습니다. 반면에 단점은 런타임에서 에러가 날 가능성이 존재한다는 것이 단점입니다.
- Koin과 dagger의 차이는 무엇인가요
  Dagger는 어노테이션을 통해서 컴파일타임에 의존성을 주입합니다. 그렇기 때문에 컴파일 과정이 느려질 순 있지만 런타임에 에러가 날 가능성이 적다는 장점이 있습니다. 반면에 Koin은 런타임에 의존성을 주입합니다. 그렇기 때문에 컴파일 과정에서의 오버헤드는 없지만 런타임에서 에러가 날 가능성이 존재합니다.
- ViewModel은 어떻게 주입되나요
  Koin으로 ViewModel을 주입하게 될 경우 by ViewModel 이라는 특별한 키워드를 사용하며 Koin이 해당 ViewModel을 ViewModelFactory에 등록하고 현재 컴포넌트와 바인딩합니다.

<br>
</div>
</details>

<br>

<details>
<summary>Retrofit</summary>
<div markdown="1">
<br>
<B>Retrofit에 대해 설명</B><br>
Retrofit은 HTTP통신에 사용되는 클라이언트 라이브러리이고, OkHttp라이브러리를 네트워크 레이어로 사용하고 있습니다.

<B>Retrofit의 동작 원리에 대해서 설명</B><br>
Retrofit을 사용하기 위해서 먼저 사용할 API를 인터페이스로 정의합니다. 그리고 레트로핏 빌더의 create 메서드를 통해서 인터페이스의 구현체를 생성합니다. 구현체의 생성에는 프록시와 리플렉션이 사용됩니다. 구현체를 생성하는 과정은 런타임에 어노테이션을 파싱해서 리플렉션을 통해 정의한 인터페이스를 읽고 이를 바탕으로 프록시 클래스를 만들고 그 구현체를 생성합니다. 이후 생성된 구현체를 통해 네트워크 통신을 진행합니다.

<B>OkHttp의 동작 원리에 대해서 설명</B><br>
OkHttp라이브러리는 내부적으로 여러 인터셉터들의 체이닝으로 동작합니다. BridgeInterceptor, CacheInterceptor등을 거쳐서 마지막에 CallServerInterceptor에서 request를 날리고 response를 받아 통신하는 것으로 알고 있습니다.

<B>Gson에 대해 설명</B><br>
Gson은 자바 오브젝트와 JSON간의 변환을 도와주는 라이브러리입니다.
<br>
</div>
</details>

<br>

<details>
<summary>Glide</summary>
<div markdown="1">
<br>
<B>Glide에 대해서 설명</B><br>
Glide는 안드로이드의 이미지 로딩 라이브러리입니다.<br>
내부적으로 커스텀된 HttpUrlConnection을 사용하며<br> 
Volley나 OkHttp를 연결할 수 있는 유틸리티 라이브러리도 포함하고 있습니다.<br>
<br>
<B>Glide 캐시에 대해서 설명</B><br>
Glide 캐시는 메모리 캐시와 디스크 캐시가 사용됩니다.<br>
Glide를 통해서 이미지를 불러올 경우, 먼저 메모리 캐시를 확인해서 데이터가 있으면 메모리 캐시에서 가져옵니다.<br>
메모리 캐시에 없을 경우 디스크 캐시를 확인합니다.<br>
디스크 캐시에 있으면 메모리 캐시에 저장한 후 데이터를 가져옵니다.<br>
디스크 캐시에 없으면 네트워크 통신을 통해서 데이터를 가져옵니다.<br>
그래서 디스크 캐시에 저장하고 그다음 메모리 캐시에 저장한 다음 데이터를 가져옵니다.<br>
<br>
<B>Glide 메모리 캐시와 디스크 캐시에 어떤 알고리즘 사용되는지 설명</B><br>
LRU알고리즘이 사용됩니다. LRU알고리즘은 가장 오랫동안 참조되지 않은 것을 대체하는 알고리즘입니다.
<br>
</div>
</details> 

<br>

<details>
<summary>RxJava</summary>
<div markdown="1">
<br>
### RxJava에 대해 설명
RxJava는 리액티브 프로그래밍을 자바에서 할 수 있도록 도와주는 라이브러리입니다.<br>

<B>옵저버 패턴(Observer Pattern)에 대해서 설명</B><br>
옵저버 패턴은 객체의 상태 변화를 관찰하는 옵저버들을 객체에 등록하고,
상태 변화가 발생할 때마다 메서드 등을 통해서 객체가 직접 옵저버들에게 통지하는 디자인 패턴입니다.

<B>RxJava는 어떤 식으로 동작하나요</B><br>
먼저 데이터를 발행하는 Observable 객체를 정의합니다.
Observable이 연산될 스레드와 옵저버가 관찰할 스레드를 지정합니다.
구독을 하게 되면 데이터가 발행되고 이를 관찰하고 있는 옵저버가 콜백을 받아 데이터를 처리하는 방식으로 동작하게 됩니다.

<B>subsribeOn()과 observeOn()의 차이점에 대해서 설명</B><br>
subscribeOn 메서드는 Observable이 연산되는 스레드를 지정하는 메서드입니다.
observeOn은 옵저버가 Observable을 관찰할 스레드를 지정하는 메서드입니다.

<B>RxJava에서 구독하다(subscribe)의 의미에 대해서 설명해 주세요.</B><br>
데이터를 발행하는 Observable을 구독하면 데이터가 발행되었을 때의 콜백을 받아서 이를 처리할 수 있습니다.

<B>Reactive프로그래밍이 무엇인지 설명</B><br>
리액티브 프로그래밍은 객체 지향 프로그래밍처럼 프로그래밍 패러다임의 한 종류로써 데이터의 흐름을 미리 정의하고 데이터의 값이 변경되었을 때 이를 관찰하는 옵저버들에게 통지하는 방식으로 작동됩니다.

<B>RxJava를 사용한 이유가 무엇인가요</B><br>
RxJava를 쓰지 않아도 Retrofit의 call 인터페이스의 enqueue메서드를 통해서 비동기 통신이 가능합니다.  하지만 RxJava를 사용하면 callback형식이 아니라 체이닝 형식으로 비동기 처리를 쉽게 구현할 수 있고 코드를 단순화할 수 있기 때문에 사용했습니다.

<B>Observable, Single, Completable, Maybe, Flowable에 대해 설명</B><br>
이름	데이터 발행 가능 수	알림
Observable	여러 개(무한)	3개 (onNext, onComplete, onError)
Single	1개	2개 (onSuccess, onError)
Maybe	0 ~ 1개	3개 (onSuccess, onError, onComplete)
Completable	X	2개 (onComplete, onError)
Observable은 옵저버 패턴을 구현해서 상태 변화가 있을 때마다 옵저버들에게 이를 알려주는 객체입니다.
Single은 Observable의 특수한 형태로 데이터가 발행됨과 동시에 종료되는 객체입니다. (onSuccess, onError)
Completable은 데이터의 발행 없이 onComplete와 onError만 있습니다. DB에 insert하거나 update하는 경우에 사용됩니다.
Maybe는 Observable의 특수한 형태로 최대 1개의 데이터를 발행할 수 있으며 데이터 없이도 완료될 수 있습니다. (onSuccess, onError, onComplete)
Flowable은 기본적으로 Observable과 같으나, 추가적으로 backpressure buffer를 가지고 있습니다.
(기본적으로 128개의 버퍼가 있음)
(Flowable을 사용하는 경우: 10,000개 이상의 처리 작업, 네트워크 통신, DB 작업)

<B>배압(BackPressure)에 대해 설명</B><br>
배압은 소비자가 데이터를 소비하는 속도보다 생산자가 데이터를 생성하는 속도가 빠를때를 말합니다.
Hot observable과 Cold observable의 차이점에 대해 설명 (RxAndroid)
Hot Observable은 데이터 발행이 시작된 이후로 모든 구독자에게 같은 데이터를 발행합니다.
Cold Observable은 구독(subscribe)을 요청할 때 아이템이 발행되기 시작합니다. 따라서 모든 구독자가 같은 데이터를 받음을 보장할 수 없습니다.
(참고)
Observable.create()
.subscribe((data)->
// 1
)
.subscribe((data)->
// 2
)
Hot은 1과 2가 같은 값을 구독하지만 Cold는 다른 값을 구독함

<B>RxJava의 flatMap와 map의 차이점</B><br>
map()과 flatMap()함수 모두 Observable로부터 받아온 데이터를 새로운 형태로 가공하는데 사용되는 함수입니다.
flatMap함수는 리턴시 map()함수로 변형한 것을 merge함수에 넣어 반환합니다.
<br>
</div>
</details>

<br>

<details>
<summary>Test</summary>
<div markdown="1">
<br>
<B>AndroidTest와 Test의 차이점에 대해서 설명</B><br>
  AndroidTest는 하드웨어나 에뮬레이터에서 실행되는 테스트입니다. 반면에 Test는 컴퓨터의 JVM 위에서 실행되는 테스트입니다.

<B>Mockito에 대해서 설명</B><br>
Mockito는 모의 객체를 주입해주는 자바 기반의 프레임워크입니다.

<B>Mockito는 왜 사용했나요</B><br>
유닛테스트시 실제 객체가 아니라 모의 객체를 통해서 테스트하기 위해서 사용했습니다.
- 테스트할때 모의 객체를 사용하신 이유가 있나요.
  요즘에 유닛테스트 공부중이다 –> 처음에는 실제 객체로 테스트해야 된다고 생각했다 –> 해보니 잘 안됐다 –> 찾아보니 모의 객체를 많이 사용하더라 –> 테스트 더블이라는 용어도 알게 됨 –> mockito를 사용해서 stubbing 했음
  TDD(Test Driven Development)에 대해 설명
  TDD(Test Driven Development)는 프로그램 설계 후 테스트 코드를 먼저 작성해서 설계를 보완하고, 이를 토대로 코드를 작성하는 개발 방법론을 말합니다.

<B>Hamcrest에 대해 설명</B><br>
Hamcrest는 조금 더 가독성 있는 테스트 코드를 짤 수 있도록 도와주는 라이브러리입니다.

<B>테스트 더블(Test Doubles)에 대해 설명</B><br>
테스트 더블은 실제 객체로 테스트가 어려운 경우 이를 대신해서 사용할 수 있는 객체들을 말합니다.

<B>테스트 더블의 종류와 그 종류들에 대해 설명해 주세요.</B><br>
테스트 더블은 크게 Dummy, Fake, Stub, Spy, Mock으로 나뉩니다.
Dummy는 인스턴스화된 객체만 필요하고 객체의 기능은 필요하지 않을 때 사용됩니다.
Fake는 실제 구현을 단순화시켜서 만든 테스트 객체를 말합니다.
Stub은 테스트에서 호출된 요청에 대해서 미리 준비해둔 결과를 제공하는 것을 말합니다. Android에서 자주 사용되는 Mockito 역시 Stub입니다.
Spy는 Stub의 역할을 가지면서 호출된 내용에 대해 약간의 정보를 기록합니다. Mockito의 verify가 이와 같은 역할을 합니다.
Mock은 행위 검증을 하는 모의 객체를 말합니다.

<B>상태 검증과 행위 검증에 대해서 설명해 주세요.</B><br>
상태 검증은 메서드가 수행된 이후 V 주요 객체나 협력 객체의 상태를 살펴봄으로써 V 올바르게 동작했는지 검증하는 것을 말합니다.
행위 검증은 상태 검증과 달리 V 주요 객체나 협력 객체의 특정 메서드가 호출되었는지의 행위를 검증하는 것을 말합니다.
<br>
</div>
</details>