### Program, Process, Thread에 대해 설명
- Program: 어떤 작업을 위해 운영체제 위에서 실행할 수 있는 파일
- Process: 실행 중인 Program, 운영체제로부터 시스템 자원을 할당 받는 작업의 단위

  - `code`, `data`, `heap`, `stack` 영역을 가짐

    - `code`: Program의 코드가 저장되는 공간
    - `data`: 전역 변수(static 변수, global 변수)가 저장되는 공간
    - `heap`: 동적으로 생성된 데이터(new 등)가 저장되는 공간
    - `stack`: 매개 변수, 지역 변수 등 임시 데이터가 저장되는 공간

- Thread: 프로세스 내에서 실행되는 단위, CPU 이용의 기본 단위

  - 같은 프로세스 내 여러 Thread는 그 프로세스의 `code`, `data`, `heap` 영역을 공유함
  - 각 Thread는 별도의 `stack` 영역을 가짐

#### PCB(Process Control Block)
- 프로세스를 제어하기 위한 정보 모음
- process state: 프로세스 상태
- process number: 프로세스 식별자(PID)
- program counter: 다음 실행할 명령어의 주소(pc)
- registers: CPU 레지스터 및 일반 레지스터
- memory limits: 메모리 관리 정보
- list of open files: 입출력 상태 정보
- ...

### Context Switching에 대해 설명
Context switching은 현재 진행하고 있는 Task(Process, Thread)의 상태를 저장하고<br>
그 다음 진행할 Task의 상태 값을 읽어서 적용하는 과정을 말합니다.<br>
<br>
좀 더 자세히 말하면, 하나의 프로세스가 실행 중인 상태에서 interrupt가 발생하면<br>
현재 실행하고 있는 프로세스의 PCB 정보를 저장하고, 바로 다음 실행할 프로세스의 PCB 정보를 읽어 Register에 적재합니다.<br>
이때 PCB를 저장하고 불러오는 과정에서 오버헤드가 발생한다고 하고, 이 과정동안 CPU는 다른 일을 하지 못하게 됩니다.<br>
<br>
Task의 대부분의 정보는 Register에 저장되고 PCB(Process Control Block)로 관리되고 있습니다.<br>
현재 실행하고 있는 Task의 PCB 정보를 저장하게 됩니다.<br>
다음 실행할 Task의 PCB 정보를 읽어 Register에 적재하고 CPU가 이전에 진행했던 과정을 연속적으로 수행할 수 있습니다.<br>

![image](https://user-images.githubusercontent.com/51109517/123911086-49c73780-d9b6-11eb-94a9-a74b4dac3c09.png)

위의 그림에서 PCB에 상태를 저장하고 다시 불러오는 과정(두 프로세스가 idle이 겹침)에서 오버헤드가 발생한다고 합니다.<br>
이 구간의 상태는 PCB에 상태를 저장하고 불러오는 동안 CPU는 아무 일도 하지 못하게 됩니다.<br>

### Multi Process vs Multi Thread
- Multi Process
  - 하나의 작업을 여러 개의 프로세스가 처리하는 것을 말합니다.
  - 프로세스 간 통신(IPC)이 필요합니다.(다른 프로세스의 정보를 이용하기 위해)
  - Context Switching 비용이 큽니다.(PCB를 저장하고 불러오는 과정)
  - 자식 프로세스 중 하나가 문제가 생겨도 다른 프로세스에 영향이 없습니다.
  - Ex) Google Chrome(탭마다 서로 다른 프로세스)

- Multi Thread
  - 프로세스의 자원을 공유합니다.(`code`, `data`, `heap`)
  - Context Switching 비용이 적습니다.
  - 한 프로세스 안에 스레드가 문제가 생기면 같은 프로세스 내 다른 스레드들도 영향을 받는 단점이 있습니다.
  - 자원을 공유하는 만큼 충돌을 주의해야 합니다.(Thread-safe하도록)
  - Ex) Web Server