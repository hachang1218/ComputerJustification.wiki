# 1. 실습 환경
MySQL 5.6 활용
<img width="400" height="154" alt="컴개 과제5" src="https://github.com/user-attachments/assets/8927c065-e0ea-41ee-93b1-a4318e764a88" />

# SQL 실행 결과
## A-1
<img width="2844" height="922" alt="컴개 과제6" src="https://github.com/user-attachments/assets/80aa8008-8210-415d-8299-b20d82d1b25f" /><br>
<img width="2800" height="746" alt="컴개 과제7" src="https://github.com/user-attachments/assets/81c07613-3ccf-4ac9-8062-be9a43075ac8" />

## A-2
<img width="2824" height="896" alt="컴개 과제8" src="https://github.com/user-attachments/assets/3638068a-65ae-4ce7-bda3-89837b667527" /><br>
<img width="2814" height="372" alt="컴개 과제9" src="https://github.com/user-attachments/assets/05418fff-11cc-47ab-9f73-74a564f82a7b" />

## B-1
<img width="2834" height="920" alt="컴개 과제10" src="https://github.com/user-attachments/assets/b281eeef-26d0-4112-9846-3a9a81a9870c" /><br>
<img width="2818" height="430" alt="컴개 과제11" src="https://github.com/user-attachments/assets/292f3734-8cb0-4f22-b1c1-c3298c46db74" />

## B-2
<img width="2806" height="924" alt="컴개 과제12" src="https://github.com/user-attachments/assets/f120053b-6e73-4027-bb60-1298adea5a8f" /><br>
<img width="2802" height="462" alt="컴개 과제13" src="https://github.com/user-attachments/assets/7be1fc42-eef2-46f7-b862-61e6f756a750" />

## B-3
<img width="2824" height="894" alt="컴개 과제14" src="https://github.com/user-attachments/assets/dc057c4d-ce6f-4065-973f-1197973e0387" /><br>
<img width="2796" height="460" alt="컴개 과제15" src="https://github.com/user-attachments/assets/0fec9352-e1ef-430e-8450-c8fb0f87cbd0" />

## B-4
<img width="2768" height="896" alt="컴개 과제16" src="https://github.com/user-attachments/assets/1bc51722-0d84-4df7-8b89-e1e64a6f690b" /><br>
<img width="2778" height="463" alt="컴개 과제17" src="https://github.com/user-attachments/assets/c39e94f7-3536-469c-9833-2fff51322c60" />

# 3. 개념 정리
## 관계 (스키마) vs 속성
- 관계 (스키마) : 관계 스키마(Relation Schema)는 데이터베이스에서 특정 테이블의 구조를 정의한 설계도입니다. 즉, 테이블에 어떤 속성(열)이 있고, 각 속성이 어떤 도메인(데이터 타입)을 가지는지를 명세한 것입니다.

- 속성 : 관계(테이블)를 구성하는 데이터 항목입니다. 각 속성은 하나의 데이터 타입(도메인)을 가집니다.

- 차이점 : 관계 스키마는 테이블 전체 구조(테이블 이름, 속성 집합, 제약조건)를 정의한 설계도이고,
속성은 그 스키마를 구성하는 개별 열(column)로서 데이터의 종류와 도메인을 나타냅니다.

## DROP vs DELETE
- DROP : SQL에서 테이블, 뷰, 인덱스, 데이터베이스 등을 영구적으로 제거할 때 사용합니다.

- DELETE : SQL에서 테이블 안의 데이터(행, row)를 삭제하는 명령어입니다.

- 차이점 : DROP은 테이블 자체(구조+데이터)를 삭제해 완전히 없애고, DELETE는 테이블 안의 행(row) 데이터만 삭제하며 구조는 그대로 유지합니다.

