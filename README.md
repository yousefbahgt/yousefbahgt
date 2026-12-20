# Yousef Bahgt

**Electronics & Communications Engineering student building AI that runs on real hardware.**

I work where machine learning meets embedded and industrial systems: intraoral imaging with a YOLO caries detector, PLC data pipelines over Modbus TCP, and models I can actually deploy and measure. I also do web and network security on the side (TryHackMe, PortSwigger labs).

Student at El Obour High Institute for Engineering and Technology, Cairo.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yousef-bahgt/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:yousefbahgt31@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=flat&logo=tryhackme&logoColor=red)](https://tryhackme.com/p/yousefbahgt)

---

## Featured projects

### [AI-Powered Dental Kit](https://github.com/yousefbahgt/ai-powered-dental-kit)

<a href="https://github.com/yousefbahgt/ai-powered-dental-kit"><img src="https://raw.githubusercontent.com/yousefbahgt/ai-powered-dental-kit/main/docs/images/hardware/bag_annotated.jpg" width="520" align="right" alt="Inside the AI-Powered Dental Kit"></a>

A portable dental unit in a carry case with an AI screening step. An Arduino Mega drives water, air, suction, a micromotor and a curing LED with tank interlocks and an emergency stop. A USB endoscope feeds a YOLO11 detector trained on 6,313 intraoral photos, and findings land on a region-level dental chart. You can run it from an Android app over Bluetooth, a Flask dashboard over USB, or the foot pedal.

I am one of three people on the AI side of a 10-person team. Validation mAP50 is about 0.87, and the repo explains why that number is optimistic.

`YOLO11` `PyTorch` `Gradio` `Arduino` `Kotlin` `Flask` `pytest` `GitHub Actions`

<br clear="right">

### [Fake Job Posting Detection](https://github.com/yousefbahgt/fake_job_detection)

Binary classifier for fraudulent job ads on EMSCAD (17,880 postings, under 5% fraud). I compared TF-IDF baselines, oversampling (ROS, SMOTE applied to the training split only), stacking ensembles and frozen DistilBERT embeddings. Stacking reached F1 0.850 on the held-out test set; the frozen transformer reached 0.773, so the simpler pipeline won here.

`scikit-learn` `XGBoost` `imbalanced-learn` `Transformers` `NLP`

### Smart factory monitoring and maintenance (graduation project, team lead)

A team of 11 building monitoring around a real thermal batch process (fill, heat, hold, cool, discharge) on a Siemens S7-1200. I lead the team and own the AI, data and IoT side. That includes an Arduino Modbus TCP sensor node feeding the PLC with calibrated voltage, current, flow, level, temperature and vibration readings, a Python collector, dashboards, and fault detection models benchmarked on SKAB. The PLC keeps control and safety; the AI only advises. The team won a placing at ملتقى العباقرة 2026/2027.

`S7-1200` `Modbus TCP` `Snap7` `Arduino` `ESP32` `Raspberry Pi` `Streamlit` `SQLite`

### H&M two-stage recommender (Samsung Innovation Campus graduation project)

Candidate generation plus a learned ranker on the H&M Personalized Fashion Recommendations data, with a LightGBM churn model and a FastAPI service around the saved artifacts. The code is in a private repository for now.

`PyTorch` `LightGBM` `FastAPI` `Kaggle`

### In progress

- **EdgeCare**: real-time cardiac risk scoring on MIT-BIH. The pipeline is ECG, preprocessing, a CNN, INT8 quantization and an FPGA accelerator.
- **Brain MRI benchmark**: tumour classification, 2D tumour segmentation and 3D metastasis segmentation across Figshare, BRISC 2025 and BrainMetShare.

### Earlier builds

AI robot arm that copies hand movements from a laptop camera (5 servos, motion record and replay, voice control), an Arduino home automation system, and an autonomous Arduino sumo robot.

---

## Skills

| Area | Tools |
| --- | --- |
| Languages | Python, C, C++ |
| Machine learning | PyTorch, TensorFlow, scikit-learn, XGBoost, LightGBM, Hugging Face Transformers, Ultralytics YOLO |
| MLOps and serving | MLflow, FastAPI, Flask, Gradio, Streamlit, pytest, GitHub Actions |
| Embedded and industrial | Arduino, ESP32, Raspberry Pi, FPGA, Siemens S7-1200, Modbus TCP, Snap7 |
| Security | Kali Linux, Burp Suite, Wireshark, OWASP Top 10 |
| Data | pandas, NumPy, SQLite, Matplotlib |

## Certifications

Cisco Ethical Hacker, NVIDIA Building LLM Applications With Prompt Engineering, Red Hat System Administration I (MaharaTech), and others in security, networking and AI. The full list with certificates is in [certifications](certifications/README.md).
