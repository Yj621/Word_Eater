# 워드이터
# 📄 목차

[1. 개요](https://www.notion.so/2b4ff9fe6e9680dc9d5deb2b76dff8a9?pvs=21)

[2. 게임 설명](https://www.notion.so/2b4ff9fe6e9680dc9d5deb2b76dff8a9?pvs=21)

[3. 게임 플레이 방식](https://www.notion.so/2b4ff9fe6e9680dc9d5deb2b76dff8a9?pvs=21)

### 📌 프로젝트 이름

WordEater(Word +Eater의 합성어)

### 💡 장르

2D 육성 시뮬레이션 방치형 퍼즐

### ⏰ 개발 기간

25.08.07 ~


### ⚙️ **언어 및 게임 엔진**
<img src="https://img.shields.io/badge/Unity-100000?style=for-the-badge&logo=unity&logoColor=white">
<img src="https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white">


### 🛠️ **협업 툴**

<img src="https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white">

<img src="https://img.shields.io/badge/Discord-7289DA?style=for-the-badge&logo=discord&logoColor=white">

<img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white">

<img src="https://img.shields.io/badge/python-3776AB?style=for-the-badge&logo=python&logoColor=white">

<img src="https://img.shields.io/badge/json-%23000000.svg?&style=for-the-badge&logo=json&logoColor=white" />


### 👩‍💻  **팀 구성원 및 역할**

| **이름** | 정윤지 | 장조성 | 임동현 |
| :---: | :---: | :---: | :---: |
| **역할1** | 전체적인 UI 설계 및 기능 | 전체적인 기획 및 도트 | 파이썬을 이용한 단어 유사도 및 관련 단어 알고리즘 구현 |
| **역할2** | 힌트 / 배터리 / 도감 / 인벤토리 시스템 구현 | 키보드 시스템 구현 및 미니 게임 구현 | 튜토리얼 및 워드이터 생애 주기 구현 |
| **GitHub** | [@Yj621](https://github.com/Yj621) | [@hipop1109-dev](https://github.com/hipop1109-dev) | [@saru033](https://github.com/saru033) |

# 게임 설명

### 📱✨ **워드이터 (Word Eater)**

**버려진 스마트폰 속**, 데이터 더미에서 탄생한 작은 네트워크 생명체 **워드이터**!

자신만의 워드이터를 발견하고, 모으고, 키워 **성체로 진화시키는 초단기 육성 게임**!

단어 조합, 추리, 미니게임을 통해 올바른 데이터를 먹여 성장시키고,

귀여운 생명체가 성체가 되어 **도감에 기록되는 순간의 짜릿함**을 경험해보세요!
## 게임 설명
|![image](https://github.com/user-attachments/assets/b1557bd3-dc38-4b33-8fbf-75155026d61e)|![image](https://github.com/user-attachments/assets/92ae820f-400e-4631-b78b-5d8c5d9ae82f)|![image](https://github.com/user-attachments/assets/52adbd93-08f0-42dd-864b-fdc187650ddc) |
| :---: | :---: | :---: | 
|시작 화면|시작 시 힌트가 주어짐|키보드를 열어 단어 만들기| 


## 🧩 **게임 콘셉트 & 핵심 특징**

- **📌 콘셉트**
    
    버려진 스마트폰 속 폴더에서 기어나오는 미스터리한 생명체 **워드이터**
    
    이들에게 데이터를 먹이고 성장시키며 **성체로 완성**하는 짧고 몰입감 있는 육성 게임!
    
- **💡 핵심 재미 요소**
    - 머리 식히는 **가벼운 단어 추리 플레이**
    - 짧고 강렬한 **육성 루프**
    - 귀여운 네트워크 생명체를 길들이는 **수집욕 자극**
- **✨ 차별화 포인트**
    - 파이썬 기반의 **무한 확장 문제 생성**, 지속 가능한 업데이트
    - 단순 단어 게임을 넘어 **데이터 해석 + 힌트 추리 + 미니게임**의 3단 플레이
    - 3단 진화 시스템으로 매번 다른 성장 경험 제공


## 📚 **스토리 & 세계관**

- **📱 배경 설정**
    
    스마트폰 내부 세계를 재현!
    
    앱 아이콘, 키보드, 폴더 등 친숙한 오브젝트가 게임 내 UI/스테이지로 변환됩니다.
    
- **📖 주요 스토리**
    - 스마트폰 폴더 속에서 **워드 이터가 불시에 등장**
    - 데이터 더미 속에서 **랜덤 키워드를 감지**
    - 플레이어는 데이터를 올바르게 주입하여
        
        **비트 → 바이트 → 워드**, 3단계 진화를 완성
        
    - 결국 **성체 도감**에 등록하는 것이 목표!
- **🧸 주요 캐릭터**
    - **플레이어:** 워드이터를 보살피는 “관리자”
    - **워드이터:** 네트워크 속에서 떠돌다가 나타나는 생명체들


## 🎮 **게임 플레이 및 시스템**

### 🔋 **1. 성장 시스템 — 워드이터의 3단 진화**

- **Bit → Byte → Word**
- 단계별로 제공되는 **턴(배터리)**
    - 비트: 4턴
    - 바이트: 8턴
    - 워드: 12턴
- 턴 내에 올바른 데이터를 충분히 주입하지 못하면 **사망**

턴마다 다음 3가지 행동 중 선택 가능:


### 🍽 **2. 데이터 주입 (Feeding)**

- 클릭 시 **키보드 UI**가 등장
- 글자를 드래그해 조합하여 워드이터에게 ‘데이터 먹이’로 전달
- 단계별 올바른 조합 횟수
    - 비트: 2회 성공
    - 바이트: 4회 성공
    - 워드: 6회 성공
- 진화 시 배터리(턴)이 충전됨


### 🧠 **3. 최적 알고리즘 (힌트 시스템)**

미니게임을 통해 **단어 힌트 데이터** 획득!

- **전화 형식**: 유사한 단어를 통째로 제공
- **메시지 형식**: 단어의 유사도 힌트 제공


|전화 버튼을 눌렀을 때|대기 후 정답 단어와의 관련 단어|메세지를 입력하면 정답 단어와의 유사도| 
| :---: | :---: | :---: | 
|![image](https://github.com/user-attachments/assets/59a13ef2-2192-490e-afdc-43495cb040f7)|![image](https://github.com/user-attachments/assets/757c3d8a-97c4-4516-824c-a946113aa16d)|![image](https://github.com/user-attachments/assets/91054666-9245-4484-ac93-ca379d3bde22) |

### 🧹 **4. 노이즈 제거 (2턴 소모)**

난이도에 따라 다른 보상:

- **이지 모드:** 클리어한 미니게임 횟수 → 랜덤 글자 조각 지급
- **하드 모드:** 글자를 직접 선택해 가져갈 수 있는 단어 선택창 제공

|단어 선택권이 모여있는 곳|선택권을 눌렀을 때|선택시 확인창|
| :---: | :---: | :---: |
|![image](https://github.com/user-attachments/assets/07361bc5-f9a0-44ef-9006-9faa5c5faa57)|![image](https://github.com/user-attachments/assets/24095bd2-fc5e-4d4a-a884-e75dba9a078b)|![image](https://github.com/user-attachments/assets/1d917c2e-6d93-4d09-b635-5c4d52cc3d94)|


### 🧬 **5. 워드이터의 특징**

- 경험을 통해 유저가 감각적으로 학습하도록 설계
- 총 20종 내외의 개성 있는 외형 제공 예정
- 워드이터는 진화하면 데이터가 초기화
- 그러나 이전 단계의 단어와 관련되어있는 더 고차원적인 단어로 변경

ex)

- “주사위 → 확률 → 통계학”
- “거울 → 반사 → 광학”
> 추상도 높은 개념까지 확장되는 구조
> 모든 단어 데이터, 힌트, 문장 힌트는 파이썬으로 자동 생성!


### ✔ 진화 성공 시

- 성체가 **도감에 영구 등록**

### ❌ 사망 시

- 선택지가 등장
    - 정답 확인
    - 그냥 포기
    - 광고를 보고 <부활> 가능


### 📗 **6. 도감 시스템**

- 키운 워드 이터의 기록·성체 모습·정답 단어까지 저장
- 진화 과정 비주얼도 확인 가능
- 실제 스마트폰 갤러리를 오마주한 UI
 
|도감 화면|도감에 등록된 워드이터 정보|
| :---: | :---: |
|![image](https://github.com/user-attachments/assets/015b0422-d12a-4c65-8fe2-6b3ec2e8dded)|![image](https://github.com/user-attachments/assets/7e9f6733-ffb4-48e7-a969-379e5f6346e2)|


## 🕹 **조작 방식**

- 터치 & 드래그 앤 드롭 기반의 간단 조작

## 👤 **싱글 플레이**

- 1인 집중 육성 경험 제공

## 🎯 **미션 구조**

- ‘워드이터를 키워 성체까지 진화’ 자체가 메인 퀘스트
- 미니 퀘스트들은 이를 보조하는 방식


## 🎨 **그래픽 & 사운드 스타일**

- **아트:** 캐주얼 2D 도트 그래픽
- **카메라:** 스마트폰 내부를 보는 듯한 시점
- **사운드:** 추리를 방해하지 않는 잔잔하고 편안한 분위기


## 🧭 **UI / UX 디자인**

- 스마트폰의 탭 UI를 모티브로 한 직관적 레이아웃
- 누구나 빠르게 적응하는 친숙함


## 💰 **비즈니스 모델 (BM)**

- 광고로 워드이터 **부활**
- 광고 보고 **배터리 충전**
