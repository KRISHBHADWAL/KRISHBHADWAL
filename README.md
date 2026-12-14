<!-- Profile README | Krish Bhadwal | All artwork is hosted in this repository. -->
<picture>
  <source media="(max-width: 600px)" srcset="./assets/profile-mobile.svg">
  <img src="./assets/profile-banner.svg" width="100%" alt="Krish Bhadwal — Cybersecurity, AI and software engineering">
</picture>

<h1 align="center">Build. Break. Understand. Improve.</h1>

<p align="center">
  <strong>Cybersecurity × Applied AI × Software Engineering</strong><br>
  Computer science graduate · Based in Ireland · Open to graduate opportunities
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/krish-bhadwal-34ba67202/"><strong>LinkedIn</strong></a> &nbsp; / &nbsp;
  <a href="mailto:krish.bhadwal@gmail.com"><strong>Contact</strong></a> &nbsp; / &nbsp;
  <a href="https://github.com/KRISHBHADWAL?tab=repositories"><strong>Explore repositories ↗</strong></a>
</p>

---

I’m **Krish**, a computer science graduate with a background in data annotation, cybersecurity research and software development. I enjoy investigating how systems behave, testing their limits and turning experiments into usable tools. My projects range from phishing and synthetic-media detection to desktop applications and Android systems.

## ⚡ Project spotlight

### 01 / AI & security research

#### <img src="./assets/inbox.svg" width="28" alt="" align="absmiddle"> &nbsp; [Email Phishing Detection](https://github.com/KRISHBHADWAL/Email_Phishing_Detection)

`RESEARCH` · `NLP` · `CYBERSECURITY`

My MSc research project benchmarks **18 models** across classical machine learning, neural networks and transformers. It explores the trade-off between detection accuracy, inference latency, robustness to character-level perturbations and explainability using LIME.

| Model | Macro F1 | Inference latency |
| :--- | ---: | ---: |
| BERT | **0.9880** | 4.39 ms/email |
| SGD Classifier | 0.9843 | **0.05 ms/email** |
| Feed-forward neural network | 0.9820 | 0.095 ms/email |

These are recorded experimental results, not guarantees of real-world detection performance.

[Research pipeline →](https://github.com/KRISHBHADWAL/Email_Phishing_Detection) · [Evaluation notebook →](https://github.com/KRISHBHADWAL/Email_Phishing_Detection/blob/main/phishing_model_validation_v2.ipynb) · [Full benchmark →](https://github.com/KRISHBHADWAL/Email_Phishing_Detection/blob/main/output/all_results.json)

#### <img src="./assets/sentinel.svg" width="28" alt="" align="absmiddle"> &nbsp; [DeepFake Sentinel](https://github.com/KRISHBHADWAL/DeepFake-Sentinel)

`COMPUTER VISION` · `DIGITAL TRUST` · `LOCAL INFERENCE`

A local image and video analyzer for signs of face manipulation. Combines **MTCNN** face detection with **EfficientNetV2-S** classification, CPU/CUDA inference, frame-level review and exportable JSON reports.

- Training and validation pipeline groups face crops by source video to reduce split leakage.
- Local web interface and API support inspecting detections and video samples.
- A trained checkpoint is required; model weights and datasets are not included. Scores are investigative signals, not proof of authenticity.

[Explore the analyzer & training pipeline →](https://github.com/KRISHBHADWAL/DeepFake-Sentinel)

### 02 / Software & systems engineering

#### <img src="./assets/download.svg" width="28" alt="" align="absmiddle"> &nbsp; [SONIC Downloader](https://github.com/KRISHBHADWAL/sonic-downloader)

`ACTIVE DEVELOPMENT` · `WINDOWS` · `ANDROID`

A local-first download manager with batch queues, playlist imports, native Save As dialogs, format conversion and a searchable file library. The Windows application uses **Electron, React, Express, yt-dlp and FFmpeg**; a separate native Android variant is developed independently.

[Windows & web →](https://github.com/KRISHBHADWAL/sonic-downloader/tree/master) · [Android →](https://github.com/KRISHBHADWAL/sonic-downloader/tree/android/standalone-app) · [CI →](https://github.com/KRISHBHADWAL/sonic-downloader/actions)

A public Windows installer is planned, not currently offered.

#### <img src="./assets/brownie.svg" width="28" alt="" align="absmiddle"> &nbsp; [Chocolate Brownie](https://github.com/KRISHBHADWAL/Sonic_Switch_2_Windows)

`EXPERIMENTAL FORK` · `C++` · `WINDOWS x64`

An independent Windows-focused fork of **[Lichii by zortos293](https://github.com/zortos293/Lichii)**, exploring Switch 2 emulation compatibility, build automation, regression testing and performance. The Sonic development branch is used for experimentation and upstream integration; Chocolate Brownie is the intended stable baseline.

[Stable-target branch →](https://github.com/KRISHBHADWAL/Sonic_Switch_2_Windows/tree/chocolate-brownie) · [Experimental branch →](https://github.com/KRISHBHADWAL/Sonic_Switch_2_Windows/tree/sonic-switch-2) · [Windows CI →](https://github.com/KRISHBHADWAL/Sonic_Switch_2_Windows/actions)

Initial Windows compilation and automated regression tests are documented as passing. Gameplay and performance remain unvalidated; no stable release is claimed. Full credit to Lichii, Eglantine, Eden, yuzu, Sudachi and their contributors.

## 🧩 More from my workshop

| Project | What it explores |
| :--- | :--- |
| [Immerse.vr](https://github.com/KRISHBHADWAL/Immerse.vr) | Collaborative AR/VR campus walkthrough prototype for MIET, showcased at the UDAY Startup Festival. |
| [Realme GT Neo2 device tree](https://github.com/KRISHBHADWAL/device_realme_bitra) | Android device configuration and custom ROM development for `bitra`. |
| [Realme SM8250 kernel](https://github.com/KRISHBHADWAL/android_kernel_realme_sm8250) | Android kernel source tree and platform-level exploration. |
| [Banking System Simulator](https://github.com/KRISHBHADWAL/Banking-System-Sim) | Django banking concept with transaction history, account types and scheduled interest calculations. |
| [Railway Manager](https://github.com/KRISHBHADWAL/Railway_Manager) | C++ object-oriented railway scheduling and ticket management project. |

## 🛠️ Technical toolkit

| Domain | Tools and concepts |
| :--- | :--- |
| **AI & ML** | Python, PyTorch, scikit-learn, Transformers, NLP, computer vision, model evaluation, LIME |
| **Security** | Phishing analysis, network security coursework, digital forensics, ethical hacking labs |
| **Application development** | JavaScript, React, Node.js, Express, Electron, Django, C++ |
| **Systems & tooling** | Linux, Windows, Android, Git, GitHub Actions, FFmpeg |
| **Cloud & data** | AWS, Google Cloud, SQL, data annotation and quality assurance |

## 🎓 Experience & milestones

- **Vir Innovations** — Data annotation, dataset structuring and quality assurance.
- **MIET** — Software project internship on Immerse.vr and webmaster for the Teaching Learning Centre.
- **Solitaire Infosys** — Python, Django and database project internship.
- **IEEE YESIST12 2024** — Qualified for the Hackathon Grand Finals.
- **AWS Certified Cloud Practitioner** — Earned the credential.
- **Google Cloud Readiness** — Completed the Data Analyst track.

<details>
<summary><strong>What I’m focusing on next</strong></summary>

- Robust and explainable AI for security applications.
- Reliable local-first software, automated testing and platform-specific engineering.
- Graduate cybersecurity, AI/ML and software engineering opportunities.

</details>

---

<p align="center">
  <strong>Curiosity drives the work. Evidence drives the decisions.</strong><br>
  <sub>Здравей! · Learning Bulgarian, one word at a time.</sub>
</p>
