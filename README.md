<div align="center">

# Yousef Bahgt

### Electronics & Communications Engineering Student · AI & LLM Applications · Web Penetration Testing · Embedded Systems

Cairo, Egypt · GPA 3.9 / 4.0

[![LinkedIn](https://img.shields.io/badge/LinkedIn-yousef--bahgt-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yousef-bahgt/)
[![Email](https://img.shields.io/badge/Email-yousefbahgt31-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:yousefbahgt31@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-yousefbahgt-212C42?style=for-the-badge&logo=tryhackme&logoColor=red)](https://tryhackme.com/p/yousefbahgt)

</div>

---

## About me

I'm an Electronics and Communications Engineering student at Obour Institute with a GPA of 3.9/4.0. Most of my work sits in three areas that I keep combining:

- **AI and LLM applications.** I build ML models and LLM pipelines: LangChain (LCEL, RunnableLambda), prompt engineering, structured JSON output, RAG, YOLO-based computer vision and classical ML on imbalanced data. I'm currently an AI trainee in Samsung Innovation Campus (SIC8).
- **Web penetration testing.** Reconnaissance, vulnerability assessment and exploitation on PortSwigger, TryHackMe and live lab environments: SQL injection, SSTI, XXE, SSRF, JWT attacks, IDOR/BOLA and broken access control.
- **Embedded systems and IoT.** Arduino, ESP32 and Raspberry Pi projects, sensor interfacing, serial and Modbus TCP communication, PCB design, and PLC integration with a Siemens S7-1200.

Before university I finished a 5-year Advanced Technical Diploma, so I've been working with real circuits and hardware since 2017.

---

## Experience

| Role | Organization | Date |
| --- | --- | --- |
| **AI Trainee**, AI Track | Samsung Innovation Campus (SIC8), Life Makers Foundation | Aug 2026 to present |
| **AI Trainee**, Generative AI Summer Program | ITI × NVIDIA Deep Learning Institute | Jun to Jul 2026 |
| **Cybersecurity Intern** (remote) | Money Mitra Network | Jun 2026 |
| **Penetration Testing Web Trainee** | Orange Digital Center × Instant Software Solutions | Feb 2026 |
| **IoT Trainee** | ITI, Smart Village Branch | Jul to Aug 2025 |
| **Electrical Fundamentals & PCB Design Trainee** | Obour Institute | Jan to Feb 2024 |
| **Network & Fiber Optics Trainee** | Telecom Egypt (WE) | Aug to Sep 2023 |

<details>
<summary><b>What I did in each role</b></summary>

<br>

**Samsung Innovation Campus (SIC8), AI Track.** I was selected for a project-based AI and machine learning program. I apply ML to real datasets with mentor guidance and work in a team from problem framing through model testing. My graduation project there is a two-stage product recommender on the H&M fashion dataset.

**ITI × NVIDIA DLI, Generative AI.** 35 hours across five modules: Python Fundamentals, AI for All, Generative AI Explained, Building LLM Applications with Prompt Engineering, and Augmenting LLMs Using RAG. I built an end-to-end LangChain (LCEL) pipeline that chains prompt templates, model API calls and output handlers. I fixed its JSON parsing and schema validation and scored 100% on NVIDIA's evaluator-based competency assessment.

**Money Mitra Network.** A 30-day remote cybersecurity internship applying core security concepts in practical exercises.

**Orange Digital Center.** 28 hours of web penetration testing on live labs, final grade 90%. I mapped attack surfaces, exploited authentication flaws, injection bugs and broken access control, ran client-side attacks, and wrote up each finding with its fix.

**ITI IoT.** Microcontroller fundamentals, sensor interfacing and embedded communication protocols. I built and debugged several IoT mini-projects until each one ran reliably.

**Obour Institute, PCB Design.** I designed power distribution layouts, troubleshot boards with continuity and voltage checks, drew schematics and PCB layouts, generated Gerber files, and built and tested a working DC power supply.

**Telecom Egypt (WE).** Live traffic analysis in Wireshark, fiber-optic and access-network fundamentals through site visits, and router and switch configuration (IP addressing, VLANs, switching and routing).

</details>

---

## Projects

### [AI-Powered Dental Kit](https://github.com/yousefbahgt/ai-powered-dental-kit)

A portable dental unit in a carry case with AI caries screening. An Arduino Mega runs water, air, suction, a micromotor and a curing LED, with tank interlocks and an emergency stop. A USB endoscope feeds a YOLO11 detector trained on 6,313 intraoral photos, and the findings go onto a dental chart. The kit is controlled from an Android app over Bluetooth, a Flask dashboard over USB, or a foot pedal. I work on the AI side of the team (validation mAP50 about 0.87).

`YOLO11` `PyTorch` `Gradio` `Arduino` `Android` `Flask`

### AI Robot Arm: real-time hand mimicry

A robot hand that copies my hand and finger movements live. Computer vision tracks hand landmarks and maps them to five servo positions over Python-Arduino serial, with timing tuned for smooth motion. It records and replays motions, reloads saved sequences on startup, and takes voice commands to open the camera and switch modes.

`Python` `Computer Vision` `Arduino` `Serial`

### [Fake Job Posting Detection](https://github.com/yousefbahgt/fake_job_detection)

Fraud detection on 17,880 job ads where under 5% are fake, built with a team of four in eight experiments: TF-IDF models, ROS and SMOTE oversampling, stacking ensembles, frozen DistilBERT embeddings and finally DistilBERT fine-tuning. The fine-tuned model reached **F1 0.865** and ROC-AUC 0.989 on the test set.

`scikit-learn` `XGBoost` `imbalanced-learn` `Transformers` `NLP`

### AI-driven smart factory (graduation project, team lead)

I lead a team of 11 building monitoring and predictive maintenance around a real thermal batch process controlled by a Siemens S7-1200. My part is the AI, data and IoT side. That includes an Arduino Modbus TCP sensor node sending calibrated voltage, current, flow, tank level, temperature and vibration readings to the PLC, a Python data collector, dashboards, and fault-detection models. The team won a placing at ملتقى العباقرة 2026/2027.

`Siemens S7-1200` `Modbus TCP` `Snap7` `Arduino` `ESP32` `Raspberry Pi` `Python`

### LLM information extraction pipeline

A LangChain LCEL pipeline with RunnableLambda that pulls structured fields (such as product category and location) out of unstructured text through model API calls. I iterated on the prompts and the JSON schema validation until it passed a strict evaluator at 100%.

`LangChain` `LCEL` `Prompt Engineering` `RAG` `JSON Schema`

### [H&M churn prediction and two-stage recommender](https://github.com/yousefbahgt/hm-intelligence-dashboard) (SIC8)

Customer intelligence on 31.8M H&M transactions. The churn model (LightGBM, 23 features) reaches ROC-AUC 0.815 on a future snapshot of 130,967 customers. The recommender retrieves about 100 candidates per customer from purchase history, co-purchases and weekly best sellers, then ranks them with LightGBM LambdaRank, trained and tested on consecutive weeks. Over 30 ranking, retrieval and churn experiments, served through a FastAPI service and a Streamlit dashboard.

`LightGBM` `PyTorch` `Learning to Rank` `FastAPI` `Streamlit` `MLflow`

### More projects

- **Smart Home System (Arduino):** monitors and controls devices with sensors and actuators, combining automatic logic with manual switching.
- **Sumo Robot Car (Arduino):** opponent detection and arena-boundary navigation, tuned over repeated test runs.
- **In progress:** EdgeCare, an FPGA-accelerated ECG risk classifier on MIT-BIH, and a brain MRI benchmark covering tumour classification and 2D/3D segmentation.

---

## Technical skills

**AI & LLM applications**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![YOLO](https://img.shields.io/badge/Ultralytics_YOLO-111F68?style=flat-square)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

LangChain (LCEL, RunnableLambda), prompt engineering, RAG, structured JSON output parsing, information extraction, model API integration, computer vision, NLP, imbalanced classification, XGBoost, LightGBM, MLflow

**Cybersecurity & offensive security**

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white)
![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=flat-square&logo=tryhackme&logoColor=white)
![PortSwigger](https://img.shields.io/badge/PortSwigger_Academy-FF6633?style=flat-square)

Penetration testing, reconnaissance, vulnerability assessment, web application security, SQL injection, SSTI, XXE, SSRF, JWT attacks, IDOR/BOLA, broken access control, wireless network security

**Embedded systems & IoT**

![Arduino](https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)
![Siemens](https://img.shields.io/badge/Siemens_S7--1200-009999?style=flat-square&logo=siemens&logoColor=white)

Microcontrollers, sensor interfacing, serial communication, Modbus TCP, PLC integration, FPGA fundamentals

**Networking**

IP addressing, subnetting, switching and routing, VLANs, OSI model, packet analysis, fiber optics

**Programming & databases**

![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Oracle](https://img.shields.io/badge/Oracle_DB-F80000?style=flat-square&logo=oracle&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

Python, C/C++, Java, SQL, Oracle Database, object-oriented programming, Git and GitHub

**Engineering & design tools**

Proteus, Altium Designer, MATLAB, AutoCAD, Zelio Soft, PCB design, circuit simulation

---

## Certifications

| Program | Issuer | Highlights |
| --- | --- | --- |
| Generative AI Program (35 h) | NVIDIA DLI × ITI | Building LLM Applications with Prompt Engineering (Certificate of Competency), AI for All |
| Ethical Hacker, Introduction to Cybersecurity | Cisco Networking Academy | Verified |
| Cybersecurity Academy | MaharaTech (ITI) | Cybersecurity for Beginners, Ethical Hacking, OWASP Top 10 (Web) 2021, Cloud & Virtualization, Red Hat System Administration I, Wireless Network Pen Tester |
| Web App Pen Testing, Network Hacking | Udemy | SQLi, SSTI, XXE, SSRF, JWT, IDOR/BOLA, wireless security |
| Web Penetration Testing (28 h, grade 90%) | Orange Digital Center | Live lab environments |
| Advent of Cyber 2025, Pre Security | TryHackMe | 24 challenges, 19-hour learning path |
| Red Teaming & Ethical Hacking | Red Nexus | In progress |

Certificate files: [certifications](certifications/README.md)

---

<div align="center">

**Arabic** (native) · **English** (proficient)

Reach me on [LinkedIn](https://www.linkedin.com/in/yousef-bahgt/) or at [yousefbahgt31@gmail.com](mailto:yousefbahgt31@gmail.com).

</div>
