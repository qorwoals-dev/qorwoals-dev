[English](./README.md) | **한국어**

# AI 활동 포트폴리오

**백재민 (Jaemin Baek)** · 대진전자통신고등학교 AISW과 · [jaeminback.dev@gmail.com](mailto:jaeminback.dev@gmail.com)

앱 개발을 공부하는 학생입니다. 앱에 AI 기능을 붙이다가 모델이 어디서 틀리는지 궁금해져, 캐글과 연구로 AI를 배우고 있습니다.

[GitHub](https://github.com/qorwoals-dev) · [기술 블로그](https://qorwoals-dev.github.io) · [Kaggle](https://www.kaggle.com/jaeminback2da) · [LinkedIn](https://www.linkedin.com/in/%EC%9E%AC%EB%AF%BC-%EB%B0%B1-00a03b405)

---

# 1. 프로젝트

## 개인 프로젝트

### ① Kaggle — Name That LLM (첫 캐글 대회)
- **개요** — 짧은 글을 보고 18개 LLM 중 어떤 모델이 썼는지 맞히는 대회입니다.
- **개인전 결과** — 공개 점수 **0.694, 6,012팀 중 상위 약 7%** (2026.11.16 기준). 이 점수는 공개 노트북을 재현해 얻은 것이고, 직접 바꾼 변형 10회는 기준 점수를 넘지 못했습니다.
- **배운 것** — 로컬에서 좋아진 설정이 리더보드에서는 떨어졌습니다. 원인을 찾으려고 검증 데이터와 공식 데이터를 구분하는 판별기를 만들었더니 AUC 0.903으로 쉽게 구분됐습니다. 검증 데이터가 실제와 달랐던 것입니다. 공식 데이터와 가장 비슷한 공개 데이터(AUC 0.561)를 골라 1,726행짜리 검증 세트를 새로 만들었습니다.
- **대회** — [kaggle.com/competitions/name-that-llm](https://www.kaggle.com/competitions/name-that-llm)

### ② 캐글 분석 에이전트
- **개요** — 상위 공개 노트북의 변경점, 리더보드, 내 제출 기록을 한 대시보드에 모으는 도구입니다. 코드 교체부터 실행 확인, 하루 제출 한도 확인, 제출까지 명령 하나로 처리합니다.
- **확장** — Name That LLM에서 시작해 Google Quantum AI 양자 회로 대회와 Enveda CASMI 2026에도 쓸 수 있게 넓혔습니다.
- **기술** — Python, Kaggle CLI, Claude

### ③ 문제 풀이 에이전트
- **개요** — 프롬프트, 알고리즘, SQL 문제를 가져와 로컬 LLM으로 풀고 풀이 문서까지 쓰는 에이전트입니다.
- **방식** — 틀리면 틀린 입력과 출력을 알려주고 다시 풀게 합니다. 프롬프트 문제는 처음 보는 케이스로 한 번 더 확인해, 답만 외운 프롬프트를 걸러냅니다.
- **결과** — 사이트 통과 45문제, 7,700점 (2026.11.20 기준)

  | 갈래 | 통과 | 점수 |
  |---|:---:|:---:|
  | SQL | 26 | 5,300 |
  | 알고리즘 | 14 | 1,400 |
  | 프롬프트 | 5 | 1,000 |

- **기술** — Node.js, Ollama

### ④ 착톤 — 얼굴 사진으로 퍼스널 컬러를 진단하는 앱
- **개요** — 사진 전체의 색으로 진단하면 배경에 영향을 받습니다. 그래서 ML Kit으로 얼굴을 찾고 뺨 색만 분석하게 했습니다. 결과는 어울리는 색 카드와 QR로 보여줍니다.
- **기술** — Flutter, Google ML Kit
- **저장소** — [https://github.com/qorwoals-dev/muldeulda](https://github.com/qorwoals-dev/muldeulda)

### ⑤ 기술 블로그 자동화
- **개요** — Android, Flutter, 딥러닝 글을 매일 한 편씩 조사하고 써서 올리는 파이프라인입니다. 주제 선정, 원문 조사, 사실 확인, 게시 규칙을 직접 정했고, 글은 LLM이 쓰며 게시 후 제가 검토합니다.
- **기술** — Claude, Jekyll, GitHub Pages
- **블로그** — [https://qorwoals-dev.github.io](https://qorwoals-dev.github.io) · [저장소](https://github.com/qorwoals-dev/qorwoals-dev.github.io)

<details><summary>화면 보기</summary>

<img src="./projects/tech_blog.png" alt="기술 블로그 첫 화면" width="720"/>

</details>

### ⑥ SWAP-FIT — 안 입는 옷을 바꿔 입는 의류 교환 앱
- **개요** — 카드를 넘겨 매칭하고 채팅으로 교환합니다. 혼자 30개 이상의 화면을 만들고 데이터베이스 테이블 16개를 설계했습니다. 결제는 아직 모의 결제입니다.
- **기술** — Flutter, Supabase, FCM

## 팀 · 동아리

### ⑦ Dadot — 기업 공시와 뉴스로 면접을 준비하는 앱 (SWYP 5인 팀)
- **개요** — 지원 기업의 공시와 뉴스를 퀴즈로 익히고 면접 답변을 음성으로 연습하는 앱입니다.
- **역할** — Flutter 앱 개발. 30개 이상의 화면을 만들고 Android와 iOS의 음성 인식 동작 차이를 맞췄습니다. TestFlight로 베타 배포했습니다.
- **기술** — Flutter, Riverpod, go_router, Firebase

### ⑧ 정보기술전공심화 동아리에서 만든 것 (부대표)

| 이름 | 내용 | 기술 |
|---|---|---|
| 퍼스널 컬러 진단 앱 | 얼굴 특징점을 기기 안에서 찾아 진단. 벡스코 AI KOREA 부스에서 관람객에게 시연 | Kotlin, CameraX, ML Kit |
| CAS Researcher | 사진 속 문자를 읽어 화학물질 정보를 조회 | Python, OpenCV, EasyOCR, PubChem API |
| 분리해줘 | 사진으로 분리배출 방법을 안내 | Kotlin, Jetpack Compose, Google Vision AI |
| [Check-On](https://github.com/qorwoals-dev/Check_On_daejin) | 작업장 체감온도를 재서 온열질환을 예방. 체크리스트 화면과 체감온도 경고 전환을 맡음 | Python, Tkinter, Arduino |
| 문화재GO | 문화재를 찾아가 카드를 모으는 위치 기반 앱 | Kotlin, Google Maps API |

---

# 2. 연구 (진행 중)

### 소형 LLM이 한국어 답변을 제대로 채점할 수 있는가
- 개인 PC에서 돌아가는 작은 LLM에게 한국어 답변 채점을 맡겨도 되는지 실험하고 있습니다. 단독 저자로 2027 동계 청소년 IT학술대회 투고를 준비 중이며, 결과는 실험이 끝난 뒤 정리할 예정입니다.
- **저장소** — [https://github.com/qorwoals-dev/korean-small-judge](https://github.com/qorwoals-dev/korean-small-judge)

---

# 3. 수상 및 자격

<!-- 증빙 사진 넣는 법: awards 폴더에 사진을 올리고, 해당 항목 아래에 다음을 붙여 넣으세요.
<details><summary>증빙 보기</summary>

<img src="./awards/파일이름.jpg" alt="설명" width="720"/>

</details>
-->

### ① 2026 — 부산광역시 기능경기대회 은상 (모바일앱개발)
- 제한 시간 안에 요구사항대로 모바일 앱을 완성하는 대회입니다. 과제 앱을 연습 저장소 10개 이상으로 반복해 만들며 준비했습니다.

### ② 2026 — 제6회 부산 청소년 창업경진대회 장려상

### ③ 2026 — 교내 드론 해커톤 1위

### ④ 프로그래밍기능사 (국가기술자격)

---

# 4. 관련 학습

### ① 2026.10 ~ 2026.12 — SWYP 모바일 7기 4팀 수료
- PM, 디자이너, 개발자가 한 팀으로 앱을 만드는 과정입니다. Dadot의 앱 개발을 맡았습니다.

### ② 그 밖의 활동
- 부경대학교 보안영재 프로그램
- 부산 SWAI 라즈베리파이 심화 프로젝트
- 코드페어 해커톤, AWS DeepRacer 참가
- 벡스코 AI KOREA 부스, 직업교육 박람회 학과 홍보 부스 운영

---

# 5. 기술

| 분야 | 사용해 본 기술 |
|---|---|
| AI · 데이터 | Python, pandas, scikit-learn, llama.cpp, Ollama, Hugging Face, Google ML Kit, OpenCV, EasyOCR |
| 앱 | Flutter, Dart, Riverpod, Kotlin, Jetpack Compose |
| 백엔드 · 도구 | Supabase, Firebase, Node.js, Git, Figma |
| 하드웨어 | Arduino |
