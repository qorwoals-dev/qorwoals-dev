[한국어](./README.md) | **English**

# AI Activity Portfolio

**Jaemin Baek (백재민)** · Daejin Electronics and Communications High School · [jaeminback.dev@gmail.com](mailto:jaeminback.dev@gmail.com)

I am a student learning app development. Adding AI features to my apps made me curious about where models fail, so I am now learning AI through Kaggle and research.

[GitHub](https://github.com/qorwoals-dev) · [Tech blog](https://qorwoals-dev.github.io) · [Kaggle](https://www.kaggle.com/jaeminback2da)

---

# 1. Projects

## AI and Data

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

### ⑥ PDF Analysis Pipeline
- **Overview** — Extracts text, tables, and metadata from PDFs and uses an LLM to write summaries and key figures. Long documents are analyzed in parts and merged, and scanned documents are read as page images.
- **Tech** — Python, PyMuPDF, pdfplumber, Claude API

## Team and Club

### ⑦ CopyHunter AI — detecting pirated content (team of 5)
- **Overview** — We first tried to find piracy sites by address, but addresses change too easily. We switched to comparing the content itself, with a design that uses image similarity for webtoons, MinHash for web novels, and frame-level pHash for videos.
- **Role** — Development, research, Q&A
- **Result** — National finalist, 2026 Korea Youth Startup Competition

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

## Apps and Web

### ⑩ PAO — tracks how long cosmetics and contact lenses last after opening (in development)
- **Overview** — Users register products from receipts, and the app calculates replacement dates from the opening date. I handle planning, design, and development alone and have made 42 screens.
- **Tech** — Flutter, Riverpod, Figma

### ⑪ SWAP-FIT — a clothing swap app
- **Overview** — Users swipe cards to match, then arrange trades by chat. I built more than 30 screens alone and designed 16 database tables. Payment is still simulated.
- **Tech** — Flutter, Supabase, FCM

### ⑫ Daejin High School Website
- **Overview** — A responsive page presenting the school's four departments and our club.
- **Link** — [Open the site](https://qorwoals-dev.github.io/Jaemin_back/daejin-school.html)

<details><summary>View screenshot</summary>

<img src="./projects/daejin_school_web.png" alt="School website home page" width="720"/>

</details>

---

# 2. Research (in progress)

### ① Can small LLMs grade Korean answers reliably?
- I am testing whether small LLMs that run on a personal PC can be trusted to grade Korean answers. I am the sole author and am preparing it for a Korean youth IT conference in winter 2027. I will add results once the experiments are finished.
- **Repository** — [https://github.com/qorwoals-dev/korean-small-judge](https://github.com/qorwoals-dev/korean-small-judge)

### ② Team papers
- I reproduce experiments, review equations, and analyze data with a team at AI Atelier (LingByte). Details are not public because the papers have not been submitted yet.

---

# 3. Awards and Certificates

### ① 2026 — Silver Prize, Busan Skills Competition (Mobile App Development)
- Competitors build a mobile app to specification within a time limit. I prepared by building task apps repeatedly across more than 10 practice repositories.

### ② 2026 — Encouragement Prize, 6th Busan Youth Startup Competition

### ③ 2026 — 1st Place, School Drone Hackathon

### ④ Craftsman Programming (Korean national technical certificate)

---

# 4. Related Learning

### ① Oct 2026 – Present — AI Atelier, 1st Cohort (LingByte, one-year program)
- **Deep learning basics** — Completed and summarized 12 lessons, from linear regression to backpropagation, CNNs, and transfer learning.
- **CAPTCHA CTF** — Passed all 7 problems using CNN, CRNN+CTC, CLIP zero-shot, and other methods, writing the code together with Claude. One model scored 94% on synthetic images but got only 39 of 100 real ones right. Fine-tuning on 127 real images raised that to 94. It taught me to evaluate on data that matches the real thing.
- **Adversarial attack CTF** — Solved a white-box attack (PGD) problem that fools ResNet-18 with nearly identical images, succeeding on all 100.
- **Paper reading** — I read and summarize papers, present them in English, and exchange reviews.

<details><summary>View the 9 papers I summarized</summary>

- AI Models Collapse When Trained on Recursively Generated Data
- STaR: Bootstrapping Reasoning With Reasoning
- Active Prompting with Chain-of-Thought for Large Language Models
- CoT-Self-Instruct: Building High-Quality Synthetic Data for Reasoning and Non-Reasoning Tasks
- Predicting the Algorithm Tags and Difficulty for Competitive Programming Problems
- GPTZero: Robust Detection of LLM-Generated Texts
- A Linguistics-Aware LLM Watermarking via Syntactic Predictability
- LLM Watermark Evasion via Bias Inversion
- The Platonic Representation Hypothesis

</details>

### ② Oct – Dec 2026 — SWYP Mobile 7th Cohort, Team 4 (completed)
- A program where PMs, designers, and developers build an app as one team. I worked on app development for Dadot.

### ③ Other activities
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
