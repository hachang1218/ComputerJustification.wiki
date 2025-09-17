# CPU의 개요
CPU(Central Processing Unit)는 컴퓨터 시스템의 중앙 처리 장치로서, 명령어 집합(Instruction Set Architecture, ISA)에 정의된 명령어들을 해석하고 실행한다.
이 과정은 반복적인 3단계 사이클로 구성되며, 이를 명령어 사이클(Instruction Cycle) 또는 Fetch–Decode–Execute Cycle (FDE Cycle)이라 한다.

## 명령어 실행 사이클의 세 단계

**A. Fetch(명령어 인출 단계)**

  Fetch란? 프로그램 카운터(PC)가 지정한 주소에서 메모리에 저장된 명령어를 인출(fetch)하여, 명령어 레지스터(IR)에 로드하는 단계

1. PC(Program Counter)는 다음에 실행할 명령어의 주소를 보유

2. 이 주소가 주소 버스(Address Bus)를 통해 메모리로 전달됨

3. 해당 주소에서 명령어가 데이터 버스(Data Bus)를 통해 CPU로 전달

4. 명령어는 IR(Instruction Register)에 저장됨

5. PC는 보통 명령어 길이만큼 자동 증가 (예: +4 bytes)

**B. Decode(명령어 해석 단계)**

  Decode란? IR에 저장된 명령어를 CPU 내부의 제어 장치(Control Unit)가 해석하여, 어떤 연산을 어떤 피연산자에 수행해야 하는지를 결정하는 단계

1. 명령어는 보통 Opcode(연산 코드)와 피연산자(Operands)로 구성됨

2. 제어 장치는 명령어 포맷에 따라 Opcode를 파싱하고,
필요한 피연산자 정보(레지스터 번호, 즉시 값, 메모리 주소 등)를 추출

3. 연산에 필요한 내부 회로 설정
    1) ALU 제어 신호 생성
    2) 레지스터 파일 접근
    3) 메모리 읽기/쓰기 설정

<img width="592" height="567" alt="image" src="https://github.com/user-attachments/assets/765cb73b-6c36-49fc-8f48-68c138444e63" />


**C. Execute(명령어 실행 단계)**

  Execute란? 디코딩된 명령어에 따라 CPU 내부의 구성 요소들이 연산, 메모리 접근, 제어 흐름 변경 등의 동작을 수행하는 단계

1. 산술/논리 연산: ALU가 레지스터 간 연산 수행 (예: ADD, SUB, AND 등)

   **-> 여기서 레지스터(Register)와 ALU란?**<br>
    레지스터는 CPU 내부에 존재하는 초고속 임시 기억 장치로, 명령어 실행 중 필요한 데이터를 일시적으로 저장하는 역할을 한다.**(종류로는 PC, IR, MAR, MDR, FLAGS / STATUS)등이 있다.
레지스터는 일반적으로 몇 비트(예: 32비트, 64비트)의 고정된 크기를 가지며, 메모리(RAM)보다 훨씬 빠르다.

    ALU는 CPU의 핵심 계산 장치로, *산술 연산(+, –, , /) 및 논리 연산(AND, OR, NOT, XOR 등)을 수행하는 회로 블록이다.

2. 데이터 이동: 레지스터 ↔ 메모리 간의 데이터 전송 (예: LOAD, STORE)

3. 분기/점프: 프로그램 카운터(PC) 값 변경 → 조건문 및 루프 구현 (예: BEQ, JMP)

4. 시스템 명령: 입출력(I/O), 인터럽트 처리 등

**D. 위 3가지의 실행 과정(그림으로 설명)**

<img width="511" height="841" alt="image" src="https://github.com/user-attachments/assets/2cfcb950-a494-485c-a426-94ceb0381046" />
<img width="1050" height="596" alt="image" src="https://github.com/user-attachments/assets/114c0fca-cab4-47ac-9580-067fa89abd11" />
