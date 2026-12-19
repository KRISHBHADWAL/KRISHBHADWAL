<!-- Original pixel art lives in assets/. Activity cards use public GitHub data. -->
<picture>
  <source media="(max-width: 600px)" srcset="./assets/profile-mobile.svg">
  <img src="./assets/profile-banner.svg" width="100%" alt="Krish Bhadwal — Cybersecurity, AI and software engineering">
</picture>

<p align="center">
  <strong>I'm Krish, a computer science graduate based in Ireland.</strong><br>
  I build tools that flag suspicious emails, inspect video frames and manage downloads locally.<br>
  <sub>Open to graduate roles in cybersecurity, applied AI and software engineering.</sub>
</p>

<p align="center">
  <a href="#security-and-ai"><strong>Security &amp; AI</strong></a> &nbsp;·&nbsp;
  <a href="#software-and-systems"><strong>Software &amp; systems</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/krish-bhadwal-34ba67202/"><strong>LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="mailto:krish.bhadwal@gmail.com"><strong>Email</strong></a>
</p>

<a name="github-activity"></a>
<img src="./assets/activity.svg" width="100%" alt="GitHub activity">

<p align="center">
  <a href="https://github.com/search?q=author%3AKRISHBHADWAL&amp;type=commits"><img width="380" src="https://github-stats-extended.vercel.app/api?username=KRISHBHADWAL&amp;include_all_commits=true&amp;show_icons=true&amp;hide_rank=true&amp;card_width=380&amp;custom_title=Public%20activity&amp;bg_color=110F2A&amp;title_color=FFB586&amp;icon_color=FF80AE&amp;text_color=EDE9FF&amp;border_color=483467&amp;border_radius=12&amp;hide=contribs&amp;show=prs_merged&amp;number_format=long" alt="Public activity — all-time commits, pull requests, merged pull requests, issues and stars"></a>
  <a href="https://github.com/KRISHBHADWAL?tab=repositories"><img width="380" src="https://github-stats-extended.vercel.app/api/top-langs/?username=KRISHBHADWAL&amp;layout=compact&amp;langs_count=8&amp;card_width=380&amp;custom_title=Repository%20languages&amp;bg_color=110F2A&amp;title_color=FFB586&amp;text_color=EDE9FF&amp;border_color=483467&amp;border_radius=12" alt="Language breakdown across my public, non-forked repositories"></a>
</p>

<p align="center">
  <a href="https://github.com/KRISHBHADWAL#js-contribution-activity"><img width="495" src="https://streak-stats.demolab.com/?user=KRISHBHADWAL&amp;background=110F2A&amp;border=483467&amp;stroke=483467&amp;ring=FF80AE&amp;fire=FFB586&amp;currStreakNum=FFFFFF&amp;sideNums=FFFFFF&amp;currStreakLabel=FFB586&amp;sideLabels=F2E9FF&amp;dates=C9B9EE&amp;border_radius=12" alt="Total GitHub contributions, current streak and longest streak"></a>
</p>

<p align="center">
  <a href="https://github.com/search?q=author%3AKRISHBHADWAL&amp;type=commits">Browse commits</a> &nbsp;·&nbsp;
  <a href="https://github.com/search?q=author%3AKRISHBHADWAL+is%3Apr+is%3Apublic&amp;type=pullrequests">Pull requests</a> &nbsp;·&nbsp;
  <a href="https://github.com/KRISHBHADWAL?tab=repositories">All repositories</a>
</p>

## Security and AI

### <img src="./assets/inbox.svg" width="28" alt="" align="absmiddle"> &nbsp; [Email Phishing Detection](https://github.com/KRISHBHADWAL/Email_Phishing_Detection)

**How much speed would I trade for a slightly better phishing detector?** In my MSc research, I compared 18 models. BERT scored highest on macro F1, while the SGD classifier came within 0.0037. The benchmark lists 0.05 ms per email for SGD and 4.39 ms for BERT.

<details>
<summary><strong>Compare three models and inspect the experiment</strong></summary>

| Model | Macro F1 | Inference latency |
| :--- | ---: | ---: |
| BERT | **0.9880** | 4.39 ms/email |
| SGD Classifier | 0.9843 | **0.05 ms/email** |
| Feed-forward neural network | 0.9820 | 0.095 ms/email |

I also tested how character edits affected predictions and used LIME to see which words influenced each decision. The results file lists the same 0.05 ms latency for all nine classical models, so I’d remeasure them on the target hardware before choosing one.

[Research pipeline →](https://github.com/KRISHBHADWAL/Email_Phishing_Detection) · [Evaluation notebook →](https://github.com/KRISHBHADWAL/Email_Phishing_Detection/blob/main/phishing_model_validation_v2.ipynb) · [Full benchmark →](https://github.com/KRISHBHADWAL/Email_Phishing_Detection/blob/main/output/all_results.json)

</details>

### <img src="./assets/sentinel.svg" width="28" alt="" align="absmiddle"> &nbsp; [DeepFake Sentinel](https://github.com/KRISHBHADWAL/DeepFake-Sentinel)

Pick a video frame, inspect the detected faces and export the scores as JSON. My local analyzer uses **MTCNN** to find faces and **EfficientNetV2-S** to flag possible manipulation. A high score is a reason to look closer.

<details>
<summary><strong>How I evaluate the model</strong></summary>

I keep face crops from the same source video together, so frames from one clip cannot appear in both training and validation. The web interface and API support CPU and CUDA inference. Running the analyzer requires a trained checkpoint. Weights and datasets are excluded from the repository.

[Explore the training pipeline →](https://github.com/KRISHBHADWAL/DeepFake-Sentinel)

</details>

## Software and systems

### <img src="./assets/download.svg" width="28" alt="" align="absmiddle"> &nbsp; [SONIC Downloader](https://github.com/KRISHBHADWAL/sonic-downloader)

Queue a playlist, convert formats and find the finished files in a searchable local library. I’m building the Windows app with **Electron, React, Express, yt-dlp and FFmpeg**. The native Android app has its own branch.

[Windows & web →](https://github.com/KRISHBHADWAL/sonic-downloader/tree/master) · [Android →](https://github.com/KRISHBHADWAL/sonic-downloader/tree/android/standalone-app) · [CI →](https://github.com/KRISHBHADWAL/sonic-downloader/actions)

A public Windows installer is planned.

### <img src="./assets/brownie.svg" width="28" alt="" align="absmiddle"> &nbsp; [Chocolate Brownie](https://github.com/KRISHBHADWAL/Sonic_Switch_2_Windows)

I maintain a Windows x64 fork of **[Lichii by zortos293](https://github.com/zortos293/Lichii)**. I use the Sonic branch to integrate upstream changes and test for regressions in the C++ emulator. Chocolate Brownie is the target for stable builds.

[Stable-target branch →](https://github.com/KRISHBHADWAL/Sonic_Switch_2_Windows/tree/chocolate-brownie) · [Experimental branch →](https://github.com/KRISHBHADWAL/Sonic_Switch_2_Windows/tree/sonic-switch-2) · [Windows CI →](https://github.com/KRISHBHADWAL/Sonic_Switch_2_Windows/actions)

Gameplay compatibility and performance still need validation. Credit goes to Lichii, Eglantine, Eden, yuzu, Sudachi and their contributors.

## More projects

| Project | What it explores |
| :--- | :--- |
| [Immerse.vr](https://github.com/KRISHBHADWAL/Immerse.vr) | Collaborative AR/VR campus walkthrough prototype for MIET, showcased at the UDAY Startup Festival. |
| [Realme GT Neo2 device tree](https://github.com/KRISHBHADWAL/device_realme_bitra) | Android device configuration and custom ROM development for `bitra`. |
| [Realme SM8250 kernel](https://github.com/KRISHBHADWAL/android_kernel_realme_sm8250) | Android kernel source tree and platform-level exploration. |
| [Banking System Simulator](https://github.com/KRISHBHADWAL/Banking-System-Sim) | Django banking concept with transaction history, account types and scheduled interest calculations. |
| [Railway Manager](https://github.com/KRISHBHADWAL/Railway_Manager) | C++ object-oriented railway scheduling and ticket management project. |

## Technical toolkit

| Domain | Tools and concepts |
| :--- | :--- |
| **AI & ML** | Python, PyTorch, scikit-learn, Transformers, NLP, computer vision, model evaluation, LIME |
| **Security** | Phishing analysis, network security coursework, digital forensics, ethical hacking labs |
| **Application development** | JavaScript, React, Node.js, Express, Electron, Django, C++ |
| **Systems & tooling** | Linux, Windows, Android, Git, GitHub Actions, FFmpeg |
| **Cloud & data** | AWS, Google Cloud, SQL, data annotation and quality assurance |

## Experience and milestones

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
  <a href="#github-activity">Back to activity ↑</a><br>
  <sub>Здравей! · Learning Bulgarian, one word at a time.</sub>
</p>
