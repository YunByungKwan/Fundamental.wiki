### Room과 LiveData 사용시 LiveData에 데이터가 어떤 식으로 담기는지 설명해달라.
먼저 Room을 사용하기 위해서 사용할 쿼리를 Dao 어노테이션을 붙인 인터페이스 안에서 함수로 선언합니다.<br>
선언 후 컴파일하면 Dao impl 클래스가 생성되고 Dao에서 붙인 어노테이션에 따라서 Dao impl클래스에서 SQLite함수로 데이터를 처리합니다.<br>
만약에 조회 함수의 리턴 타입을 LiveData로 할 경우, createLiveData함수로 LiveData를 생성하고 거기에 SQLite로 조회한 데이터를 담아서 리턴하게 됩니다.<br>

