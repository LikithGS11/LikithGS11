<h1 align="center">Likith G S</h1>
<p align="center"><strong>AI/ML Engineer — Computer Vision, LLMs & RAG Systems</strong></p>

<p align="center">Bengaluru, Karnataka, India · <a href="https://likithgs11.github.io/">Portfolio</a></p>

<br/>

## About

I'm an AI/ML engineer who builds AI that works outside the notebook.

My work spans **computer vision** and **LLMs**. On the vision side: real-time object detection, segmentation and tracking, plus video anomaly detection that catches what doesn't belong. On the language side: RAG assistants that answer from your documents, cite their sources, and are tested against a fixed set of real questions.

I care about the whole path from model to product: training, evaluation, fast APIs, clean interfaces, and containerized deployment.

<br/>

## What I Build

- **RAG & LLM systems** — retrieval-augmented chatbots with hybrid search (FAISS + BM25), cross-encoder re-ranking, and streaming, cited answers; self-hosted LLM serving with vLLM and Ollama.
- **Automation pipelines** — multi-step workflows connecting forms, sheets, email, and calendars, with conditional logic and lead scoring.
- **Computer vision & video analytics** — object detection and segmentation (YOLO, RF-DETR, SAM), multi-object tracking with occlusion handling, Kalman filtering, optical flow, and keypoint detection.
- **Video anomaly detection** — spatial and temporal anomaly models for industrial video, from training through to real-time inference pipelines.
- **Full-stack AI apps** — FastAPI backends with Next.js/React frontends, PostgreSQL, Redis job queues, and Docker Compose deployment.
- **Cloud-integrated tooling** — pricing/data aggregation across AWS, Azure, GCP, and Oracle.

<br/>

## Featured Projects

<table>
<tr>
<td width="50%" valign="top" align="justify">

**[Citely — Local RAG Document Assistant](https://github.com/LikithGS11/citely-local)**<br>
Private document assistant that runs locally and answers questions with citations to the exact document and page. Combines pgvector semantic search with BM25 keyword search and a local LLM through Ollama. Includes OCR, document versioning, background processing with Celery, and search analytics.

`Python` `FastAPI` `Next.js` `PostgreSQL` `pgvector` `BM25` `Celery` `Redis` `Ollama`

</td>
<td width="50%" valign="top" align="justify">

**Cloud Pricing Aggregator Platform**<br>
Modular Python platform comparing cloud service pricing across AWS, Azure, GCP, and Oracle, combining local datasets with live API-driven updates and interactive Streamlit dashboards.

`Python` `REST APIs` `Streamlit`

</td>
</tr>
<tr>
<td width="50%" valign="top" align="justify">

**[VisionAI — Assistive Vision App](https://github.com/LikithGS11/VISIONAI)** · Team project<br>
AI assistant for blind and low-vision people. Describes scenes, reads and translates text, recognises Indian currency, and gives spoken obstacle warnings from a live camera. Speaks 8 languages and can run fully offline with a local vision model.

`Python` `FastAPI` `React` `YOLO` `OpenCV` `Tesseract OCR` `Ollama`

</td>
<td width="50%" valign="top" align="justify">

**Lead Management Automation System**<br>
End-to-end automated lead pipeline (Google Forms → Sheets → Gmail → Calendar) built on Zapier, with a custom lead-scoring model, conditional email logic, timezone-aware follow-ups, and automatic sales-rep assignment.

`Zapier` `Automation` `Lead Scoring`

</td>
</tr>
</table>

<br/>

## Tech Stack

<table align="center">
<tr>
<td align="center" width="100"><img src="https://skillicons.dev/icons?i=py" width="40" height="40" alt="Python"/><br>Python</td>
<td align="center" width="100"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" width="40" height="40" alt="TypeScript"/><br>TypeScript</td>
<td align="center" width="100"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" width="40" height="40" alt="JavaScript"/><br>JavaScript</td>
<td align="center" width="100"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" width="40" height="40" alt="PostgreSQL"/><br>PostgreSQL</td>
<td align="center" width="100"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original.svg" width="40" height="40" alt="Redis"/><br>Redis</td>
</tr>
<tr>
<td align="center" width="100"><img src="https://www.vectorlogo.zone/logos/pytorch/pytorch-icon.svg" width="40" height="40" alt="PyTorch"/><br>PyTorch</td>
<td align="center" width="100"><img src="https://www.vectorlogo.zone/logos/tensorflow/tensorflow-icon.svg" width="40" height="40" alt="TensorFlow"/><br>TensorFlow</td>
<td align="center" width="100"><img src="https://upload.wikimedia.org/wikipedia/commons/0/05/Scikit_learn_logo_small.svg" width="40" height="40" alt="Scikit-Learn"/><br>Scikit-Learn</td>
<td align="center" width="100"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/numpy/numpy-original.svg" width="40" height="40" alt="NumPy"/><br>NumPy</td>
<td align="center" width="100"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/pandas/pandas-original.svg" width="40" height="40" alt="Pandas"/><br>Pandas</td>
</tr>
<tr>
<td align="center" width="100"><img src="https://www.vectorlogo.zone/logos/opencv/opencv-icon.svg" width="40" height="40" alt="OpenCV"/><br>OpenCV</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/ultralytics/111F68/white" width="40" height="40" alt="Ultralytics YOLO"/><br>Ultralytics YOLO</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/meta" width="40" height="40" alt="SAM"/><br>SAM</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/mediapipe" width="40" height="40" alt="MediaPipe"/><br>MediaPipe</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/huggingface" width="40" height="40" alt="Hugging Face"/><br>Hugging Face</td>
</tr>
<tr>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/langchain" width="40" height="40" alt="LangChain"/><br>LangChain</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/vllm" width="40" height="40" alt="vLLM"/><br>vLLM</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/ollama/black/white" width="40" height="40" alt="Ollama"/><br>Ollama</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/fastapi" width="40" height="40" alt="FastAPI"/><br>FastAPI</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/flask" width="40" height="40" alt="Flask"/><br>Flask</td>
</tr>
<tr>
<td align="center" width="100"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/react/react-original.svg" width="40" height="40" alt="React"/><br>React</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/nextdotjs/black/white" width="40" height="40" alt="Next.js"/><br>Next.js</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/streamlit" width="40" height="40" alt="Streamlit"/><br>Streamlit</td>
<td align="center" width="100"><img src="https://skillicons.dev/icons?i=docker" width="40" height="40" alt="Docker"/><br>Docker</td>
<td align="center" width="100"><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/linux/linux-original.svg" width="40" height="40" alt="Linux"/><br>Linux</td>
</tr>
<tr>
<td align="center" width="100"><img src="https://skillicons.dev/icons?i=aws" width="40" height="40" alt="AWS"/><br>AWS</td>
<td align="center" width="100"><img src="https://www.vectorlogo.zone/logos/google_cloud/google_cloud-icon.svg" width="40" height="40" alt="GCP"/><br>GCP</td>
<td align="center" width="100"><img src="https://www.vectorlogo.zone/logos/git-scm/git-scm-icon.svg" width="40" height="40" alt="Git"/><br>Git</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/zapier" width="40" height="40" alt="Zapier"/><br>Zapier</td>
<td align="center" width="100"><img src="https://cdn.simpleicons.org/ffmpeg" width="40" height="40" alt="FFmpeg"/><br>FFmpeg</td>
</tr>
</table>

<br/>

## Experience

<table width="100%">
<tr>
<td width="220" align="center" valign="middle">Dec 2025 — Nov 2026</td>
<td width="680" align="center" valign="middle">

**Software Engineer – Machine Learning** · EmageSoft Private Limited<br>
Full-time · On-site, Bengaluru

<div align="left">

- Developed unsupervised video anomaly detection, trained only on normal production footage, to catch product defects and missing components.
- Built real-time tube tracking and placement verification with YOLO segmentation and ByteTrack, reaching **95.8% mAP@50 at about 20 FPS** on Full HD video.
- Built an LLM chatbot with vLLM and guardrails for controlling platform workflows in natural language.

</div>

</td>
</tr>
<tr>
<td width="220" align="center" valign="middle">Sep 2025 — Nov 2025</td>
<td width="680" align="center" valign="middle">

**Software Engineer Intern** · Codes Minds Software Consultancy<br>
Hybrid, Bengaluru

<div align="left">

- Built internal and client-facing chatbots, plus an end-to-end lead management pipeline with Zapier.

</div>

</td>
</tr>
<tr>
<td width="220" align="center" valign="middle">Apr 2025 — Aug 2025</td>
<td width="680" align="center" valign="middle">

**Research Intern** · Connectivity IT Solutions<br>
Hybrid, Bengaluru

<div align="left">

- Developed a cloud pricing comparison platform in Python covering AWS, Azure, GCP, and Oracle.

</div>

</td>
</tr>
<tr>
<td width="220" align="center" valign="middle">Sep 2024 — Apr 2025</td>
<td width="680" align="center" valign="middle">

**AI & Machine Learning Intern** · Rooman Technologies Pvt Ltd<br>
Remote, Bengaluru

<div align="left">

- Developed CNN-based image classification models with TensorFlow and Keras.

</div>

</td>
</tr>
</table>

<br/>

## Education

**Master of Technology (M.Tech), Computer Science and Engineering** — New Horizon College of Engineering, Bengaluru (2026–Present)

**Bachelor of Engineering (B.E.), Information Science and Engineering** — MVJ College of Engineering, Bengaluru (2021–2025)

<br/>

## Contact

<p align="center">
  <a href="https://www.linkedin.com/in/likithgs"><img src="https://skillicons.dev/icons?i=linkedin" width="48" height="48" alt="LinkedIn"/></a>
  &nbsp;&nbsp;&nbsp;
  <a href="mailto:likithmanju11@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" width="48" height="48" alt="Email"/></a>
  &nbsp;&nbsp;&nbsp;
  <a href="https://github.com/LikithGS11"><img src="https://skillicons.dev/icons?i=github" width="48" height="48" alt="GitHub"/></a>
</p>


