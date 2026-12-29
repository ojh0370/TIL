# Vision AI 수상작 33건과 DEEPX 실험 설계

2026년 12월 29일 기준  ·  2025년 13건  /  2026년 20건  ·  연도별 대회 14회

[DEEPX 공식 요강](https://challenge.deepx.ai/2027/about/)에 나온 총상금 4,000만 원을 기준으로 선별했다. 해외 사례는 공지 상금이 최소 미화 5만 달러인 대회만 담았다. 1달러를 800원으로 가정해도 4,000만 원에 해당한다. 이는 비교를 위한 하한 계산이며 실제 환율을 인용한 값이 아니다. 부문별 상금, 본선 수, 경쟁률이 같은 대회라는 의미는 아니다.

수상 연도 기준으로 집계했다. 한 회차에서 같은 출품팀이 여러 상을 받았으면 한 건이다. 종합 AI 대회는 영상·사진·시각 정보가 핵심인 수상작을 골랐다. 고정 과제 대회에서는 주최 측이 문제를 정하고 참가팀이 해법을 제시했다. Kaggle은 대회 페이지와 순위가 기재된 해법 글을 함께 사용했다. 영어·한국어 공개 자료 중심의 선별 조사로 전 세계 전수 목록은 아니다.

각 대회 아래에는 결과와 규모의 근거, 각 작품 옆에는 설명의 근거를 달았다. 주최 측이 연결한 팀 원문은 로그인이나 스크립트 실행이 필요할 수 있다. 작품 성능은 독립 재현하지 않았다. 의료 사례는 경진대회 연구·시연 수준으로 해석해야 한다. ‘DEEPX 응용 제안’과 다음 실험 계획은 작성자의 해석이다.

## 먼저 읽을 다섯 사례

|번호|개발 중 생길 질문|읽을 이유|
|---|---|---|
|03|매 프레임 큰 모델을 돌려야 할까?|가벼운 첫 단계로 비싼 판단을 줄인다.|
|07|카메라 한 대로 판단하기 어려우면?|현장 계측값으로 다른 근거를 확보한다.|
|09|인식한 결과를 어떻게 전달할까?|사용자가 눈앞에서 볼 수 있는 표지를 이용한다.|
|21|카메라를 더 달기 전에 무엇을 시험할까?|전방 영상에 이미 가진 이동 이력을 결합한다.|
|26|딥러닝이 틀리는 장면은 어떻게 검증할까?|고전적인 특징점과 기하 검증을 결합한다.|

## 5주 개발 제안 ① FreshEdge 입출고 오류 복구

**연구 질문**  손에 가려져 추적이 끊긴 제품을 입출고로 잘못 세는 오류를, 가림 전후 영상과 선반 무게 변화로 줄일 수 있을까?

- 첫 시연은 선반 하나와 3~5종의 물품으로 제한한다. 꺼내기, 넣기, 들었다 원위치, 자리만 옮기기, 손으로 가리기, 두 개 동시 이동을 구분한다.
- 카메라만 쓸 때는 물체 중심의 경계선 통과를 기준선으로 삼는다. 두 번째 방법은 손이 사라진 뒤의 화면과 동작 전 화면을 비교한다. 세 번째 방법은 무게 변화까지 결합한다. 무게가 같은 제품은 영상 근거가 없으면 보류한다.
- DEEPX NPU에 올릴 후보는 손·제품 탐지 모델이다. CPU는 추적과 전후 비교, 선택적으로 ESP32는 무게 읽기와 시간 기록을 맡긴다. 보드 지원 여부는 실제 변환과 실행으로 확인한다.
- 사건별 정답에는 종류, 수량 변화, 시점, 가림 조건을 적는다. 연속 프레임이 학습과 테스트 양쪽에 섞이지 않도록 촬영 세션 단위로 분리한다.
- 핵심 지표는 100회당 잘못된 재고 변경, 최종 수량 절대오차, 보류율, 동작 종료부터 재고 확정까지의 95백분위 지연이다. 전부 보류해 오류가 줄어드는 경우를 막기 위해 자동 확정률도 공개한다.
- 시연 순서는 단순 통과 방식의 중복 차감, 같은 영상에서 개선 방식의 결과, 처음 보는 물체에서 보류 동작 순이다. 동일 영상 비교와 현장 실시간 시연을 모두 준비한다.

## 5주 개발 제안 ② 안내 로봇의 목적지 오인식 확인

**연구 질문**  모양이 비슷한 서가에서 로봇이 목표 서가 앞에 도착했는지, 전방 영상과 직전 이동 이력으로 확인할 수 있을까?

- 기존 로봇 또는 손수레에 카메라를 달고 유사한 서가 세 곳을 만든다. 표지 일부 가림, 역광, 비슷한 번호, 잘못된 위치에서의 정지를 촬영한다.
- 위치 좌표만 사용, 표지 영상만 사용, 표지와 이동 이력 결합을 비교한다. 불일치하면 도착 안내를 보류하고 재촬영을 요청한다.
- 틀린 곳을 맞다고 안내한 비율, 제대로 도착했는데 보류한 비율, 재확인 시간과 추론 지연을 보고한다. QR 한 장으로 더 쉽게 해결되는 환경도 비교해 적용 범위를 밝힌다.

## 주차별 결정 기준

|주차|확인할 결과|막힐 때 줄일 범위|
|---|---|---|
|1|기본 모델의 실패 영상과 재현 가능한 입력 확보|물체 종류와 장소 수 축소|
|2|보드에서 카메라 입력부터 출력까지 연결|지원 예제 모델로 우선 검증|
|3|가림 전후 비교 또는 이동 이력 결합|추가 센서는 뒤로 미루기|
|4|같은 테스트 영상으로 방법별 오류와 지연 비교|효과 없는 모듈 제거|
|5|통신 차단·전원 재시작·미지 입력 시연과 실행 설명서 완성|시연 시나리오를 핵심 세 가지로 고정|

CPU 단독과 NPU 실행을 같은 입력·해상도에서 비교한다. 모델 추론 시간과 전체 지연을 분리하고 전력은 측정 장비가 있을 때만 실측값으로 표시한다. 공식 안내의 칩 전력과 전체 보드 전력을 섞지 않는다.

## 수상작별 근거와 응용

## 1. 2025 Google Gemma 3n Impact Challenge

15만 달러 · 모바일 및 기기 내 AI로 생활 문제 해결

[대회 공식 자료](https://blog.google/innovation-and-ai/technology/developers-tools/developers-changing-lives-with-gemma-3n/) · [상금 근거](https://developers.googleblog.com/introducing-gemma-3n-developer-guide/)


### 01  Gemma Vision · 종합 1위·Google AI Edge상

흰지팡이를 짚는 사용자가 가슴에 고정한 스마트폰 카메라로 주변을 확인한다. 음성과 소형 컨트롤러로 조작한다. [원문](https://www.kaggle.com/competitions/google-gemma-3n-hackathon/writeups/gemma-vision)

**DEEPX 응용 제안**  사용자가 양손을 쓰는 상황에서 조작 횟수와 성공률을 측정한다.


### 02  Vite Vere Offline · 종합 2위

인지장애인이 찍은 사진을 이해하기 쉬운 행동 지침으로 바꾸고 기기에서 읽어준다. [원문](https://www.kaggle.com/competitions/google-gemma-3n-hackathon/writeups/vite-vere-offline)

**DEEPX 응용 제안**  다음 한 가지 행동을 맞게 안내했는지 평가한다.


### 03  Sixth Sense for Security Guards · 종합 4위

YOLO-NAS로 움직임을 먼저 거른 후 Gemma 3n이 실제 위협인지 문맥을 판단한다. [원문](https://www.kaggle.com/competitions/google-gemma-3n-hackathon/writeups/sixth-sense-for-security-guards-powered-by-googles)

**DEEPX 응용 제안**  가벼운 탐지기를 상시 실행하고 필요한 순간에만 정밀 분석한다. 시간당 오경보를 비교한다.


## 2. 2026 Google Gemma 4 Good Hackathon

20만 달러 · 제한된 기기에서 사회 문제 해결

[대회 공식 자료](https://blog.google/innovation-and-ai/technology/developers-tools/winning-entries-gemma-4-good-challenge/) · [상금 근거](https://www.kaggle.com/competitions/gemma-4-good-hackathon)


### 04  GEM-4 · 종합 1위

31B 모델로 훈련 영상에 라벨을 달고 작은 E2B 제어기가 시각 정보와 언어 지시를 로봇 동작으로 연결한다. [원문](https://www.kaggle.com/competitions/gemma-4-good-hackathon/writeups/new-writeup-1778618527713)

**DEEPX 응용 제안**  학습 때 쓰는 도구와 보드에 올릴 모델을 분리한다. 물체를 옮긴 뒤 성공 여부까지 확인한다.


### 05  PenguinAgent · 종합 3위

펭귄 무리의 영상 추적과 움직임 정보를 이용해 추위에 서로 몸을 모으는 행동을 오프라인으로 분석한다. [원문](https://www.kaggle.com/competitions/gemma-4-good-hackathon/writeups/PenguinAgent)

**DEEPX 응용 제안**  개체 수와 함께 군집 형성 시간이나 이동 변화를 기록한다.


### 06  DEMENTOR · 종합 4위

로컬 카메라와 촉각 피드백으로 치매 환자의 행동 패턴 관찰과 일상 기억을 돕는다. [원문](https://www.kaggle.com/competitions/gemma-4-good-hackathon/writeups/dementor-edge-ai-triage-for-dementia-care)

**DEEPX 응용 제안**  민감한 영상은 저장하지 않고 필요한 상태 변화만 기록하도록 설계한다.


### 07  Acuífero·Vigía · Global Resilience상

하천 카메라, 현장 계측, 주민 음성 제보를 결합해 홍수 징후와 지역별 안내를 제공한다. 주최 측이 Raspberry Pi 5 사용을 명시했다. [원문](https://www.kaggle.com/competitions/gemma-4-good-hackathon/writeups/acuifero4vigia)

**DEEPX 응용 제안**  카메라가 가려졌을 때 센서가 판단을 얼마나 보완하는지 비교한다.


### 08  CodeBuddy · Future of Education상

인터넷 연결이 어려운 학교에서 종이에 쓴 파이썬 코드를 촬영해 오프라인으로 전사·실행·디버깅한다. [원문](https://www.kaggle.com/competitions/gemma-4-good-hackathon/writeups/new-writeup-1778344276798)

**DEEPX 응용 제안**  촬영 결과가 다음 작업까지 이어지는지 확인한다. 글자 정확도와 프로그램 실행 성공률을 구분한다.


### 09  길벗 Gilbeot · LiteRT상

스마트폰이 주변 표지를 분석해 좌표 지시를 눈앞의 랜드마크 중심 보행 안내로 바꾼다. [원문](https://www.kaggle.com/competitions/gemma-4-good-hackathon/writeups/gilbeot)

**DEEPX 응용 제안**  로봇 안내 시 목적지 앞의 실제 표지와 목표가 일치하는지 확인한다.


### 10  PathOS · Ollama상

통신이 어려운 지역에서 저사양 CPU로 병리 영상 선별을 지원하는 데모다. [원문](https://www.kaggle.com/competitions/gemma-4-good-hackathon/writeups/pathos-getalife)

**DEEPX 응용 제안**  네트워크 차단 상태에서 처리 시간과 메모리를 측정한다.


### 11  KawanIsyarat · Cactus상

카메라로 잡은 인도네시아 수어 특징점을 문장으로 바꾼다. 음성 모델과 언어 모델을 필요할 때 교체해 메모리를 관리한다. [원문](https://www.kaggle.com/competitions/gemma-4-good-hackathon/writeups/kawanisyarat-offline-gemma-4-for-bisindo)

**DEEPX 응용 제안**  전체 영상을 넘기는 대신 특징점 시퀀스를 활용하고 최대 메모리를 기록한다.


## 3. 2025 Microsoft Imagine Cup

세계 우승 10만 달러·준우승 2팀 각 2.5만 달러 · 학생 창업 대회

[대회 공식 자료](https://techcommunity.microsoft.com/blog/StudentDeveloperBlog/announcing-the-2025-imagine-cup-world-champion/4414342)


### 12  Argus · 세계 우승

안경 카메라와 연산 모듈로 저시력 사용자의 사물·얼굴 인식과 공간 안내를 지원한다. [원문](https://techcommunity.microsoft.com/blog/StudentDeveloperBlog/announcing-the-2025-imagine-cup-world-champion/4414342)

**DEEPX 응용 제안**  센서 위치와 시야가 실제 사용자 행동에 맞는지 평가한다.


### 13  HairMatch · 세계 준우승 2팀 중 하나

모발을 스캔해 유형과 다공성을 분석하고 관리 방법과 제품을 추천한다. [원문](https://news.microsoft.com/source/features/ai/students-aim-to-help-millions-with-ai-in-this-years-imagine-cup)

**DEEPX 응용 제안**  조명에 영향을 받는 속성의 재촬영 일관성을 검증한다.


## 4. 2026 Microsoft Imagine Cup

세계 우승 상금만 15만 달러 · 학생 창업 대회

[대회 공식 자료](https://techcommunity.microsoft.com/blog/studentdeveloperblog/announcing-the-2026-imagine-cup-world-champion/4524686)


### 14  CopyFlag · 세계 우승

창작물의 복제 및 AI 변형 사례를 검색하고 게시 중단 요청 절차를 자동화한다. 개발사 설명에는 잘라내기와 배경 변경도 포함된다. [원문](https://www.copyflag.com/design-theft-detection)

**DEEPX 응용 제안**  회전·부분 가림·배경 교체 조건별로 같은 물체를 다시 찾는 성능을 측정한다.


## 5. 2025 A2RL × DCL Autonomous Drone Championship

100만 달러 · 자율비행 실기 대회

[대회 공식 자료](https://www.tii.ae/news/artificial-intelligence-triumphs-worlds-most-sophisticated-autonomous-drone-race-abu-dhabi)


### 15  TU Delft MAVLab / MonoRace · AI Grand Challenge·AI Drag Race·AI vs Human 우승

단안 카메라와 관성 센서를 사용해 외부 위치 추적 장치 없이 코스를 비행했다. 기술 논문은 2026년 공개됐다. [원문](https://arxiv.org/abs/2601.15222)

**DEEPX 응용 제안**  화면 흔들림과 급회전 때 인식이 끊긴 시간과 복구 시간을 잰다.


### 16  TII Racing · AI Multi-Autonomous Drone Race 우승

여러 자율 드론이 함께 비행하는 레이스에서 우승했다. 세부 알고리즘은 이 결과문에서 확인되지 않는다. [원문](https://www.tii.ae/news/artificial-intelligence-triumphs-worlds-most-sophisticated-autonomous-drone-race-abu-dhabi)

**DEEPX 응용 제안**  단독 환경과 다른 이동체가 시야를 가리는 환경을 구분해 시험한다.


## 6. 2026 A2RL Drone Championship

60만 달러 · 자율비행 속도와 다기체 레이스

[대회 공식 자료](https://a2rl.io/news/45/a2rl-drone-championship-sets-the-pace-for-ai-in-autonomous-fligh)


### 17  TII Racing · AI Speed Challenge 우승

비전 기반 자율비행으로 12.032초 랩을 기록했다. 사람과 AI의 최종 대결 우승자는 인간 조종사다. [원문](https://a2rl.io/news/45/a2rl-drone-championship-sets-the-pace-for-ai-in-autonomous-fligh)

**DEEPX 응용 제안**  추론 속도와 실제 코스 완료 시간을 따로 잰다.


### 18  MAVLAB · 다기체 부문 우승

여러 드론이 같은 공간을 쓰는 레이스에서 우승했다. 전년도와 동일한 모델을 사용했다고 가정하지 않았다. [원문](https://a2rl.io/news/45/a2rl-drone-championship-sets-the-pace-for-ai-in-autonomous-fligh)

**DEEPX 응용 제안**  반복 완주율과 실패 상황을 함께 공개한다.


## 7. 2026 DARPA Triage Challenge Finals

Systems 대상만 150만 달러 · 재난 현장 로봇 실증

[대회 공식 자료](https://www.darpa.mil/news/2026/triage-finals-winners)


### 19  RoboScout · Systems 대상

드론과 로봇견의 컬러·열화상 카메라, 레이더, 마이크를 이용해 모의 재난 현장의 부상자를 탐색하고 우선순위 판단을 보조했다. [원문](https://windtunnel.umd.edu/news/story/team-roboscout-wins-darpa-triage-challenge)

**DEEPX 응용 제안**  여러 센서의 판단이 충돌하면 사용자에게 불확실성을 표시한다.


## 8. 2025 Waymo Open Dataset Challenges

7.2만 달러 · 전체 대회 중 Vision-based End-to-End Driving 부문

[대회 공식 자료](https://cvpr2025.wad.vision/) · [상금 근거](https://waymo.com/blog/2025/03/2025-waymo-open-dataset-challenges/)


### 20  DiffusionLTF · 부문 2위

여러 주행 데이터셋을 통합하고 인지 중심 사전학습 후 어려운 경로 계획 상황에 맞춰 추가 학습했다. [원문](https://storage.googleapis.com/waymo-uploads/files/research/2025%20Technical%20Reports/2025%20WOD%20E2E%20Driving%20Challenge%20-%202nd%20Place%20-%20DiffusionLTF.pdf)

**DEEPX 응용 제안**  평소에 드문 장면을 별도 테스트 세트로 유지한다.


### 21  Swin-Trajectory · 부문 3위 · 한양대·라이드플럭스

전방 카메라 한 대와 차량의 과거 상태로 미래 경로점을 예측했다. 경량 Swin Transformer를 사용했다. [원문](https://storage.googleapis.com/waymo-uploads/files/research/2025%20Technical%20Reports/2025%20WOD%20E2E%20Driving%20Challenge%20-%203rd%20Place%20-%20Swin-Trajectory.pdf#page=1)

**DEEPX 응용 제안**  카메라 단독과 카메라에 이동 이력을 추가한 경우를 비교한다.


## 9. 2025 Image Matching Challenge · CVPR 연계

5만 달러 · 사진 간 대응점과 공간 관계 추정

[대회 공식 자료](https://www.kaggle.com/competitions/image-matching-challenge-2025/overview)


### 22  MASt3R 기반 해법 · 1위

가까운 후보 사진을 먼저 거칠게 묶고 MASt3R로 국소 특징을 대응시킨다. [원문](https://www.kaggle.com/competitions/image-matching-challenge-2025/discussion/583058)

**DEEPX 응용 제안**  비슷하게 생긴 서가나 상자에서 후보를 좁힌 뒤 세부 위치를 대조한다.


### 23  Nazarko99 · 2위

SuperPoint 특징으로 사진 쌍의 대응점이 30개 이상인지 먼저 확인한다. [원문](https://www.kaggle.com/competitions/image-matching-challenge-2025/writeups/nazarko99-2nd-place-solution)

**DEEPX 응용 제안**  유사도만 높고 대응 근거가 부족하면 판정을 보류한다.


## 10. 2026 CSIRO Image2Biomass Prediction

7.5만 달러 · 호주 목초지 사진에서 방목 가능한 식물량 추정

[대회 공식 자료](https://www.csiro.au/en/news/All/News/2026/April/New-AI-tools-find-smarter-ways-to-measure-pasture)


### 24  卷不动了 · 1위 · 중국

사진을 좌우로 나눠 같은 특징 추출기를 통과시키고 각 부분에 별도로 데이터 증강을 적용했다. 지역과 계절이 다른 환경을 다룬 과제다. [원문](https://www.kaggle.com/competitions/csiro-biomass/writeups/1st-place-solution)

**DEEPX 응용 제안**  재고량 추정도 날짜와 장소를 분리해 검증하고 수량 오차를 보고한다.


## 11. 2026 Recod.ai/LUC Scientific Image Forgery Detection

5.5만 달러 · 공지된 1~5위 상금 합계 · 논문 이미지 복제 영역 검출

[대회 공식 자료](https://www.kaggle.com/competitions/recodai-luc-scientific-image-forgery-detection/overview)


### 25  In Embeddings We Trust · 1위

YOLO로 그림 영역을 찾고 임베딩으로 의심되는 쌍을 검색한 후 특징점과 기하 검증으로 복제 위치를 찾는다. [원문](https://www.kaggle.com/competitions/recodai-luc-scientific-image-forgery-detection/writeups/1st-place-solution)

**DEEPX 응용 제안**  모델이 고른 후보에 위치·모양 검사를 추가하고 오탐 감소를 측정한다.


### 26  Classical Feature Matching with YOLO Preprocessing · 2위

YOLO 전처리에 전통적인 SIFT 특징점과 RANSAC 검증을 결합했다. [원문](https://www.kaggle.com/competitions/recodai-luc-scientific-image-forgery-detection/writeups/classical-feature-matching-with-yolo-preprocessing)

**DEEPX 응용 제안**  NPU는 탐지, CPU는 기하 검증을 맡기는 구성을 비교한다.


## 12. 2025 RSNA Intracranial Aneurysm Detection

5만 달러 · 뇌혈관 영상에서 동맥류 탐지

[대회 공식 자료](https://www.rsna.org/news/2025/november/2025-ai-challenge-winners)


### 27  tomoon33 · 1위

혈관을 대략 찾고 점차 정밀하게 분할한 다음 관심 영역에서 위치별 분류를 수행했다. [원문](https://github.com/uchiyama33/rsna2025_1st_place/blob/main/solution_v1.md)

**DEEPX 응용 제안**  전체 화면 축소로 사라지는 작은 물체를 원본 해상도에서 다시 본다.


### 28  BraveCoWCoW · 2위

세 방향의 2D 영상에서 혈관 영역을 빠르게 추린 후 3D 분할과 분류를 함께 학습했다. [원문](https://www.kaggle.com/competitions/rsna-intracranial-aneurysm-detection/writeups/2nd-place-solution)

**DEEPX 응용 제안**  후보 영역을 줄였을 때 연산 절감과 누락 증가를 같이 비교한다.


## 13. 2026 RSNA Knee Abnormality Detection

본상 5.9만 달러와 효율상 1.8만 달러 · 무릎 MRI 이상 분류

[대회 공식 자료](https://www.rsna.org/news/2026/november/2026-ai-challenge-winners)


### 29  Team Kangaroo · 종합 1위·효율상 1위

팀원이 공개한 방법 중 하나는 학습 데이터에 소견별 확률, 관심 영역과 슬라이스별 병변 상자를 추가해 학습을 지도하는 것이다. [원문](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection/writeups/1st-place-solution)

**DEEPX 응용 제안**  정확도와 처리 속도를 한 표에 병기하고 학습 단계의 보조 정보와 실제 입력을 분리한다.


## 14. 2026 Google MedGemma Impact Challenge

10만 달러 · 의료 업무 지원 프로토타입

[대회 공식 자료](https://blog.google/innovation-and-ai/technology/health/med-gemma-impact-challenge/) · [상금 근거](https://www.kaggle.com/competitions/med-gemma-impact-challenge/overview/evaluation)


### 30  FieldScreen AI · 종합 3위

흉부 X선과 기침 소리를 각각 분석하는 기기 내 선별 보조 데모다. [원문](https://www.kaggle.com/competitions/med-gemma-impact-challenge/writeups/fieldscreen-ai)

**DEEPX 응용 제안**  서로 다른 입력을 합쳤을 때 어느 오류가 줄어드는지 측정한다.


### 31  UniRad3s · Novel Task상 2

영상 이상 지점 탐색, 3D 분할, 쉬운 설명 작성을 한 흐름으로 묶었다. [원문](https://www.kaggle.com/competitions/med-gemma-impact-challenge/writeups/UniRad3s-reimagining-radiology-with-spot-segment)

**DEEPX 응용 제안**  위치 탐지와 윤곽 분할 중 사용자가 실제로 필요한 출력을 정한다.


### 32  CaseTwin · Agentic Workflow상 1

현재 흉부 X선과 유사한 과거 사례를 찾아 의뢰 판단을 보조한다. [원문](https://www.kaggle.com/competitions/med-gemma-impact-challenge/writeups/new-writeup-1771703368723)

**DEEPX 응용 제안**  유사한 과거 불량 사례를 함께 표시하고 검색 상위 3개의 적중률을 평가한다.


### 33  BigTB6 · Agentic Workflow상 2

기침 소리, 흉부 X선과 창백도 평가를 결합하는 음성 중심 선별 보조 데모다. [원문](https://www.kaggle.com/competitions/med-gemma-impact-challenge/writeups/bigtb6)

**DEEPX 응용 제안**  입력 하나가 누락됐을 때 출력과 신뢰도가 어떻게 달라지는지 확인한다.

## 검증하며 제외한 사례

- [2025년 제23회 임베디드SW경진대회](https://www.newswire.co.kr/newsRead.php?no=1010330)는 공개 상금이 3,290만 원으로 기준에 미달했다.
- Waymo의 [공식 워크숍 결과](https://cvpr2025.wad.vision/)는 UniPlan을 1위로 표기하지만 [해당 기술보고서](https://storage.googleapis.com/waymo-uploads/files/research/2025%20Technical%20Reports/2025%20WOD%20E2E%20Driving%20Challenge%20-%201st%20Place%20-%20UniPlan.pdf) 서론에는 리더보드 3위라고 적혀 있다. 순위 차이의 사유를 확인할 수 없어 집계에서 제외했다. [2026년 정식 대회 미개최 안내](https://waymo.com/open/challenges/)도 확인했다.
- Microsoft Imagine Cup 2026의 Revora Health는 비전 기반 프로젝트지만 해당 기사에서는 세계 결선 진출로 소개해 수상작 수에 넣지 않았다.
