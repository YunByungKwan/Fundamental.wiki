### Task

- 과제 API 레벨 범위: 21 ~ 29
- MIN SDK: 21
- Target SDK: 29
- [ 버전명 / 버전 / API레벨 ]
  - <B>롤리팝(버전 5) 21 ~ 22</B>
  - <B>마시멜로(버전 6) 23</B>
  - <B>누가(버전 7) 24 ~ 25</B>
  - <B>오레오(버전 8) 26 ~ 27</B>
  - <B>파이(버전 9) 28</B>
  - <B>퀸 케이크(버전 10) 29</B>
  - 레드벨벳 케이크(버전 11) 30

### Permission
- 위치 권한(ACCESS_FINE_LOCATION)을 왜 요청해야 하는지?
  - 위험 권한이기 때문에
  - GPS를 사용하기 위해서
- 위치 설정을 하는 이유?
  - 지도에 현재 내 위치를 표시하기 위해..??
- 경우의 수
  - 위치 권한 X(거부) / 위치 설정 X
  - 위치 권한 X(거부) / 위치 설정 O
  - 위치 권한 O(승인) / 위치 설정 X
  - 위치 권한 O(승인) / 위치 설정 O
  - 위치 정보 액세스 권한 유형
  
  - 포그라운드 위치
  - 백그라운드 위치
전체적인 구조를 먼저 말씀드리겠습니다.<br>
앱의 구조의 경우, 안드로이드 권장 아키텍처를 참고해서 구성했습니다.<br>
그래서 RemoteDataSoure -> Repository -> ViewModel -> Activity 로 만들었습니다.<br>
그리고 의존성 주입에는 Dagger를 사용했고, 비동기 통신에는 코루틴을 사용했습니다.<br>
Dagger를 사용한 이유는 <br>

Coroutine을 사용한 이유는<br>

[ MainActivity ]
MainActivity에서 처음에 여러가지 초기화를 진행합니다.
그리고 SDK버전이 23 이상일 경우 ACCESS_FINE_LOCATION에 대한 퍼미션 체크를 진행합니다.
그래서 처음에 권한이 승인됐는지 안됐는지로 나뉘고요.
승인이 이미 된 경우, 

### [예상 질문]
- 왜 ACCESS_FINE_LOCATION 권한만 요청했는지?
  - 가이드에 나온대로 ACCESS_FINE_LOCATION 권한을 요청했다.
- ACCESS_FINE_LOCATION 권한에 대해 설명해달라
  - 


처음 진입 시

1. 검색을 하지 않았을 경우

2. 검색을 한 번 이상 한 경우


[요구 사항]
- 카카오 맵 연동
- 카테고리(병원, 약국, 주유소)에 따라 데이터 검색
- 지도 처음 위치는 현재 위치로 표시
- 마커 누를 경우 마커 위치로 지도 중심이 이동
- 검색을 하지 않았을 경우->


### RecyclerView 관련
- ListAdapter말고 그냥 recyclerview adapter 구현시, 데이터 변경할 때 notifyDataSetChanged()를 부르면 리스트를 전체 다 바꿔야 하는 단점이 있다
- notifyDataSetChanged()는 리스트가 깜빡이는 문제가 있다.
- 그래서 android에서 만든 diffUtil은 현재 데이터 리스트와 교체될 리스트를 비교해서 진짜 바뀌어야 할 데이터만 바꿔준다.
- 근데 메인스레드에서 이걸 비교하면 블락을 야기할 수 있기 때문에 백그라운드에서 하도록 해야 한다..=> 그래서 AsyncListDiffer같이 비동기 처리를 지원해주는 확장 클래스도 나옴
- 그러나 ListAdapter가 훨씬 사용하기 쉽다(내부적으로 AsyncListDiffer를 사용함)
- AsyncListDiffer는 백그라운드 스레드로 리스트를 비교한다.
  => <U>newFixedThreadPool(2)를 사용한다.</U>
- diffUtil은 내부적으로 diff 알고리즘을 사용한다.
  - 시간복잡도: O(N + D^2 + N'^2)
  - 공간복잡도: O(N) (N개의 아이템이 있는 경우)
  - <U>공간에는 최적화되어 있지만 시간 복잡도는 꽤 높은 알고리즘(그래서 백그라운드 스레드에서 돌려야 한다)</U>

### 코드 수정이 필요한 부분...
- PlaceListAdapter -> diffUtilCallback 부분
  
  ```kotlin
  companion object {
      val diffUtilCallback = object: DiffUtil.ItemCallback<Place>() {
          // oldItem == newItem ==> oldItem.id == newItem.id 로 바꿔야 할듯..
          override fun areItemsTheSame(oldItem: Place, newItem: Place): Boolean = oldItem == newItem

          // 얘는 맞음 왜냐면 equals 오버라이드해서 필드값들 비교하도록 하고 equals함수를 쓰면 되는데 지금 equals를 쓰고 있고,
          // data class이다 보니 알아서 equals가 내부 필드들 비교하도록 자동으로 만들어져 있기 때문
          override fun areContentsTheSame(oldItem: Place, newItem: Place): Boolean
                = oldItem == newItem
      }
  }
  ```

- ListAdapter에 아이템 클릭 이벤트 넣을 경우?<br>
  ViewHolder 클래스에 아래 코드를 추가하면 될 듯
  ```kotlin
  init {
      itemView.setOnClickListener {
          val pos = adapterPosition
          if(pos != RecyclerView.NO_POSITION) {
              binding.place?.let {
                  val intent = Intent(Intent.ACTION_VIEW, Uri.parse(it.placeUrl))
                  ContextCompat.startActivity(itemView.context, intent, null)
              }
          }
      }
  }
  ```
