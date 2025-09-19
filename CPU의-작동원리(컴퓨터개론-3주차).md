# 1. CPU란 무엇인가?

CPU(Central Processing Unit, 중앙 처리 장치)는 컴퓨터 시스템에서 명령어를 해석하고 실행하는 핵심 부품입니다. 프로그램의 연산, 제어, 데이터 이동 등의 모든 처리는 결국 CPU를 통해 수행됩니다.

CPU는 주로 다음과 같은 구성 요소로 이루어져 있습니다:

제어 장치 (Control Unit): 명령어를 해석하고 다른 하드웨어 구성 요소를 제어합니다.

산술 논리 장치 (ALU, Arithmetic Logic Unit): 산술 연산 및 논리 연산을 수행합니다.

레지스터 (Register): CPU 내부에 존재하는 초고속 저장소로, 계산에 필요한 데이터를 임시로 저장합니다.

프로그램 카운터 (PC, Program Counter): 다음에 실행할 명령어의 주소를 가리킵니다.

명령어 레지스터 (IR, Instruction Register): 현재 실행 중인 명령어를 저장합니다.

<img width="1050" height="596" alt="image" src="https://github.com/user-attachments/assets/9c464ec4-76c4-4385-ac77-88040e03f63d" />


#  2. 명령어 사이클 (Fetch–Decode–Execute Cycle)

CPU는 모든 명령어를 다음 세 단계로 처리합니다:

## 1. Fetch (인출)

의미: 주기억장치(RAM)에서 실행할 명령어를 가져오는 단계

과정: 프로그램 카운터(PC)가 현재 실행할 명령어의 주소를 가리킨다. -> 해당 주소의 명령어가 메모리에서 **IR(Instruction Register)**로 로드된다. -> PC는 다음 명령어를 위해 +1 증가한다.

## 2. Decode (해독)

의미: Fetch된 명령어를 CPU가 해석하는 단계

과정: 명령어는 일반적으로 opcode (연산자) + **operand (피연산자)**로 구성되어 있음 -> 제어장치는 opcode를 분석하고 해당 작업을 어떤 하드웨어 유닛(ALU, 메모리 등)에서 수행할지 결정

## 3. Execute (실행)

의미: 해석된 명령어를 실행하는 단계

과정: ALU가 연산을 수행하거나 -> 메모리로부터 값을 읽거나 레지스터 값을 변경하거나 I/O 장치에 데이터를 보내는 등의 작업 수행

(이 사이클은 모든 명령어에 대해 반복되며, 컴퓨터가 프로그램을 순차적으로 실행할 수 있도록 합니다.)

<img width="800" height="304" alt="image" src="https://github.com/user-attachments/assets/3771a818-87c8-4684-a9d6-197aeae86ae3" />


#  3. 고급 언어와 CPU 명령어: load, add, store 예시(인터프리터, 컴파일러)
##  예제 개요

다음과 같은 간단한 어셈블리 수준 명령어가 있다고 가정합니다:

```
load [10]    ; 메모리 주소 10번에서 값을 읽어 누산기(AC)에 저장
add [11]     ; 메모리 주소 11번의 값을 누산기(AC)에 더함
store [12]   ; 누산기(AC)의 값을 메모리 주소 12번에 저장

▶ 대응되는 고급 언어 (예: C 또는 Python)
int mem[100];       // 메모리 공간
mem[10] = 5;
mem[11] = 7;
mem[12] = 0;

int AC = 0;         // 누산기 (Accumulator)

// 어셈블리와 동일한 작업 수행
AC = mem[10];       // load [10]
AC = AC + mem[11];  // add [11]
mem[12] = AC;       // store [12]
```

#  4. 각 명령어의 작동 과정 (정확하고 섬세한 해석)
##   load [10]

### Fetch 단계

PC가 load [10] 명령어의 주소를 가리킴.

해당 명령어를 메모리에서 읽어 IR에 저장.

### Decode 단계

제어 장치가 load가 데이터 이동 명령임을 파악.

operand 10은 메모리 주소를 의미.

<img width="2251" height="1443" alt="491418880-075146fa-79f0-47c2-a8be-b4d83282a103" src="https://github.com/user-attachments/assets/9723b7d4-eba6-41ba-b4cc-d21ea3d2ab1d" />


### Execute 단계

주소 10번지의 메모리 값(5)을 AC(누산기)에 저장.

→ AC = 5

##  add [11]

### Fetch 단계

PC가 add [11]의 주소로 이동하여 해당 명령어를 IR에 저장.

### Decode 단계

제어 장치는 add가 산술 연산임을 파악하고, operand 11을 해석.

### Execute 단계

주소 11번지의 메모리 값(7)을 AC에 더함.

→ AC = AC + 7 = 12

<img width="2280" height="1428" alt="491418930-de13da54-253d-4a4b-9b93-0b1fd639f0b9" src="https://github.com/user-attachments/assets/500037bf-a67c-4547-90d1-0c413dc81816" />


##  store [12]

### Fetch 단계

PC가 store [12]를 가리킴.

명령어가 IR에 저장됨.

### Decode 단계

제어 장치는 store가 메모리에 데이터 저장 명령임을 인식.

### Execute 단계

현재 AC의 값(12)을 메모리 주소 12번지에 저장.

→ mem[12] = 12

<img width="1571" height="802" alt="491419044-d8471cce-6933-45ce-b31b-fe80fa9f9e6b" src="https://github.com/user-attachments/assets/edc8baa4-e315-454a-b33c-effd8fcb5d16" />


# 최종 결과

```
mem[10] = 5
mem[11] = 7
mem[12] = 12  ← 연산 결과 저장됨
AC      = 12
```