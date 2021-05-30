# Data Structure

### 해시 테이블(Hash Table)에 대해 설명
해시 테이블은 key-value로 데이터를 저장하는 자료구조 중 하나입니다.<br>
해시 테이블은 각각의 Key값에 해시 함수(Hash Function)를 적용해 배열의 고유한 index를 생성하고,<br>
이 index를 활용해 값을 저장하거나 검색합니다.<br>
<br>
아래 그림에서 (Key, Value)가 ("John Smith", "521-1234")인 데이터를 크기가 16인 해시 테이블에 저장한다고 하면,<br>
먼저 index = hash_function("John Smith") % 16 연산을 통해 index 값을 계산하고<br>
array[index] = "521-1234" 로 전화번호를 저장하게 됩니다.<br>

![해시](https://user-images.githubusercontent.com/51109517/120106830-95a97580-c199-11eb-88ff-0cfa5f4b0e9c.png)
