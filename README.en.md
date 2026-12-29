[한국어](./README.md) | **English**

# AI Activity Portfolio

**Jaemin Baek (백재민)** · Daejin Electronics and Communications High School · [jaeminback.dev@gmail.com](mailto:jaeminback.dev@gmail.com)

I am a student learning app development. Adding AI features to my apps made me curious about where models fail, so I am now learning AI through Kaggle and research.

[GitHub](https://github.com/qorwoals-dev) · [Tech blog](https://qorwoals-dev.github.io) · [Kaggle](https://www.kaggle.com/jaeminback2da)

---

# 1. Projects

## Personal Projects

### ① Kaggle — Name That LLM (my first Kaggle competition)
- **Overview** — The task is to identify which of 18 LLMs wrote a short passage.
- **Solo result** — Public score of **0.694, about the top 7% of 6,012 teams** (as of Nov 16, 2026). The score came from reproducing a public notebook. None of my 10 modified submissions beat its baseline.
- **What I learned** — Settings that improved my local score did worse on the leaderboard. To find out why, I trained a classifier to tell my validation data from the official data, and it separated them easily (AUC 0.903). My validation data did not resemble the real data. I chose the public dataset closest to the official one (AUC 0.561) and built a new 1,726-row validation set.
- **Now** — Still competing, as part of the LingByte team. The code stays private while the competition is running.
- **Competition** — [kaggle.com/competitions/name-that-llm](https://www.kaggle.com/competitions/name-that-llm)

### ② Kaggle Analysis Agent
- **Overview** — Collects changes in top public notebooks, the leaderboard, and my submissions in one dashboard. A single command swaps in code, checks the run and the daily limit, and submits.
- **Extended to** — The Google Quantum AI circuit competition and Enveda CASMI 2026.
- **Tech** — Python, Kaggle CLI, Claude

### ③ Local Judge Agent
- **Overview** — Fetches prompt, algorithm, and SQL problems, solves them with a local LLM, and writes up the solutions.
- **How it works** — When an answer is wrong, the agent feeds back the failing input and output and tries again. Prompts are also tested on unseen cases to filter out ones that only memorized answers.
- **Result** — 45 problems passed on the site, 7,700 points (as of Nov 20, 2026)

  | Track | Passed | Points |
  |---|:---:|:---:|
  | SQL | 26 | 5,300 |
  | Algorithm | 14 | 1,400 |
  | Prompt | 5 | 1,000 |

- **Tech** — Node.js, Ollama

### ④ ChakTone — a personal color app that works from one face photo
- **Overview** — Using the colors of the whole photo lets the background affect the result. The app finds the face with ML Kit and analyzes only the cheeks. Results appear as matching color cards and a QR code.
- **Tech** — Flutter, Google ML Kit
- **Repository** — [https://github.com/qorwoals-dev/muldeulda](https://github.com/qorwoals-dev/muldeulda)

### ⑤ Tech Blog Automation
- **Overview** — A pipeline that researches, writes, and publishes one post a day each on Android, Flutter, and deep learning. I set the rules for topics, source research, fact-checking, and publishing. An LLM writes the posts and I review them after they go up. It uses no paid API.
- **Tech** — Claude, Jekyll, GitHub Pages
- **Blog** — [https://qorwoals-dev.github.io](https://qorwoals-dev.github.io) · [Repository](https://github.com/qorwoals-dev/qorwoals-dev.github.io)

<details><summary>View screenshot</summary>

<img src="./projects/tech_blog.png" alt="Tech blog home page" width="720"/>

</details>

### ⑥ SWAP-FIT — a clothing swap app
- **Overview** — Users swipe cards to match, then arrange trades by chat. I built more than 30 screens alone and designed 16 database tables. Payment is still simulated.
- **Tech** — Flutter, Supabase, FCM

### ⑦ PDF Analysis Pipeline
- **Overview** — Extracts text, tables, and metadata from PDFs and uses an LLM to write summaries and key figures. Long documents are analyzed in parts and merged, and scanned documents are read as page images.
- **Tech** — Python, PyMuPDF, pdfplumber, Claude API

## Team and Club

### ⑧ Dadot — interview prep from company filings and news (SWYP team of 5)
- **Overview** — An app for learning company filings and news through quizzes and practicing spoken interview answers.
- **Role** — Flutter development. I built more than 30 screens and handled the differences between Android and iOS speech recognition. We released a beta through TestFlight.
- **Tech** — Flutter, Riverpod, go_router, Firebase

### ⑨ Built in the Advanced IT Club (vice president)

| Name | What it does | Tech |
|---|---|---|
| Personal Color App | Finds facial landmarks on the device. Demonstrated to visitors at our AI KOREA booth at BEXCO | Kotlin, CameraX, ML Kit |
| CAS Researcher | Reads text in a photo and looks up chemical information | Python, OpenCV, EasyOCR, PubChem API |
| BunriHaejwo | Explains how to recycle an item from a photo | Kotlin, Jetpack Compose, Google Vision AI |
| [Check-On](https://github.com/qorwoals-dev/Check_On_daejin) | Measures the heat index at work to prevent heat illness. I built the checklist screen and the heat alert flow | Python, Tkinter, Arduino |
| Munhwajae GO | Location-based app for visiting heritage sites and collecting cards | Kotlin, Google Maps API |

---

# 2. Research (in progress)

### Can small LLMs grade Korean answers reliably?
- I am testing whether small LLMs that run on a personal PC can be trusted to grade Korean answers. I am the sole author and am preparing it for a Korean youth IT conference in winter 2027. I will add results once the experiments are finished.
- **Repository** — [https://github.com/qorwoals-dev/korean-small-judge](https://github.com/qorwoals-dev/korean-small-judge)

---

# 3. Awards and Certificates

### ① 2026 — Silver Prize, Busan Skills Competition (Mobile App Development)
- Competitors build a mobile app to specification within a time limit. I prepared by building task apps repeatedly across more than 10 practice repositories.

### ② 2026 — Encouragement Prize, 6th Busan Youth Startup Competition

### ③ 2026 — 1st Place, School Drone Hackathon

### ④ Craftsman Programming (Korean national technical certificate)

---

# 4. Related Learning

### ① Oct – Dec 2026 — SWYP Mobile 7th Cohort, Team 4 (completed)
- A program where PMs, designers, and developers build an app as one team. I worked on app development for Dadot.

### ② Other activities
- Pukyong National University security program for gifted students
- Busan SWAI advanced Raspberry Pi project
- Code Fair hackathon, AWS DeepRacer
- Ran booths at AI KOREA (BEXCO) and a vocational education fair

---

# 5. Skills

| Area | What I have used |
|---|---|
| AI and data | Python, pandas, scikit-learn, llama.cpp, Ollama, Hugging Face, Google ML Kit, OpenCV, EasyOCR |
| Apps | Flutter, Dart, Riverpod, Kotlin, Jetpack Compose |
| Backend and tools | Supabase, Firebase, Node.js, Git, Figma |
| Hardware | Arduino |
