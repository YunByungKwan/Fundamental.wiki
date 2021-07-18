### LiveData에 대해 설명
LiveData는 데이터를 저장하고 변화를 관찰할 수 있는 Observable data holder 클래스입니다.<br>
LiveData는 데이터가 변경되면, 등록된 Observer객체에게 변경 사항을 알립니다.<br>
그리고 추가된 lifecycleower의 상태가 STARTED나 RESUMED상태인 경우에만 데이터를 업데이트하는 특징이 있습니다.<br>
그리고 LiveData와 자주 사용되는 MutableLiveData가 있습니다. MutableLiveData는 값을 읽고 쓸 수 있고<br>
LiveData는 값을 읽을 수만 있는 차이점이 있습니다.<br>

### LiveData의 setValue와 postValue의 차이점에 대해서 설명
setValue() 함수는 main thread에서 실행이 보장될 때 main thread에서 값을 설정하는 함수입니다.<br>
현재 thread가 main thread가 아닐 경우 exception이 발생합니다.<br>
postValue() 함수는 내부적으로 runnable객체를 main thread로 보내서 값을 설정하는 함수입니다.<br>
따라서 백그라운드 스레드에서 UI 관련 값을 변경해야 하는 경우에 사용합니다.<br>

### [참고]
- LiveData는 추상 클래스임

  ```java
  public abstract class LiveData<T> { ... }
  ```

- LiveData의 setValue()와 postValue()는 protected이다.

  ```java
  protected void setValue(T value) { ... }
  protected void postValue(T value) { ... }
  ```