# Sanjeevani: Intelligent Ayurvedic Health Ecosystem 🏥

**Product Status:** Production-Ready MVP | **Development Cycle:** Jan 2026 - Present  
**Role:** Backend & Logic Developer (Team Project)

---

## 📌 The Product Vision
Sanjeevani is a comprehensive mobile health platform that provides personalized Ayurvedic diagnostics and remedy recommendations. It is designed to act as a "Doctor in your Pocket," specifically optimized for regions with inconsistent internet access through a robust **Offline-First** architecture.



---

## 📱 Full-Stack Features
- **Smart Symptom Checker:** A dynamic interface where users input symptoms to receive immediate Ayurvedic analysis.
- **AI-Powered Health Assistant:** A chatbot interface for natural language queries regarding health and wellness.
- **Offline Diagnostics:** Users can perform core health assessments without any active data connection.
- **Localized Remedy Database:** A vast library of Ayurvedic treatments, herbs, and lifestyle changes tailored to specific symptom clusters.
- **Cross-Platform Experience:** Built with **React Native** to ensure a seamless experience on both Android and iOS devices.

---
## System Architecture
![System Architecture](https://github.com/user-attachments/assets/f1a374e5-1d79-4220-bb18-413b8dd1078a)

## 🛠️ My Role: Backend & Logic Engineering
While this was a team effort to build a full-fledged mobile app, I served as the **Backend Lead**, responsible for the "brain" of the application.

### 1. Hybrid Intelligence Scoring Engine
I developed a custom algorithm to solve the problem of AI reliability in healthcare:
- **ML Component (60%):** Utilized a Random Forest model for pattern recognition in symptom datasets.
- **Rule-Based logic (30%):** Codified traditional Ayurvedic principles to act as a safety "guardrail" for the AI.
- **Trend Analysis (10%):** Integrated real-time feedback loops to refine recommendation accuracy.

### 2. RAG & LLM Integration
To power the assistant, I implemented **Retrieval-Augmented Generation (RAG)**:
- **Database:** Managed complex, non-relational remedy structures using **MongoDB**.
- **Orchestration:** Used **Django REST Framework** to pipe grounded data from MongoDB into the **Gemini 2.0 API**, preventing AI hallucinations and ensuring medical accuracy.

### 3. Edge Computing & Synchronization
To achieve **Offline Resilience**, I engineered a synchronization layer:
- **On-Device Execution:** Ported core diagnostic logic to run locally on the mobile hardware using SQLite and optimized Python scripts.
- **Data Sync:** Built a background worker in Django to handle data reconciliation once the device reconnects to the network.

---

## 🏗️ The Tech Stack
- **Frontend:** React Native (Mobile Framework)
- **Backend:** Django, Django REST Framework (DRF)
- **Database:** MongoDB (Cloud Store), SQLite (Local Cache)
- **AI/ML:** Gemini 2.0 (LLM), Scikit-learn (Random Forest), TensorFlow Lite

---

## 📄 Team & Contributions
This project was a collaborative effort.
- **My Primary Responsibilities:** Backend architecture, Database management, ML Model training, API development, and RAG implementation.
- **Frontend/UI:** Collaborated with team members to ensure seamless API integration and high-performance data rendering on the mobile client.

---

*Note: The source code for this project is hosted in a private repository to protect proprietary diagnostic logic. Technical documentation regarding the API structure or the Triple-Weighting algorithm is available upon request.*
