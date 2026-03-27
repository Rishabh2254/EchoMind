# EchoMind – AI-Powered Autism Care Assistant

> A production-ready, AI-driven platform designed to empower parents of autistic children with actionable insights, adaptive communication tools, and intelligent care automation.

---

## 🚀 Overview

EchoMind is a full-stack AI application that bridges the gap between therapy sessions and real-world daily care for children with Autism Spectrum Disorder (ASD).

It combines **AI-driven analysis**, **structured child interaction systems**, and a **data-rich parent dashboard** to deliver personalized, scalable, and continuous care support.

---

## 🎯 Problem

Autism care today is fragmented and heavily manual:

* 1 in 100 children are diagnosed with ASD
* 30–40% are non-verbal or minimally verbal
* Parents spend 15–25 hours/week managing care

### Key Gaps

* No unified platform for communication + tracking + insights
* Limited real-time feedback outside therapy sessions
* Manual and inconsistent progress tracking
* Lack of personalization in AAC tools

---

## 💡 Solution

EchoMind introduces a **dual-interface intelligent system**:

### 1. Parent Dashboard

* AI-generated performance reports
* Behavioral and activity tracking
* Personalized recommendations
* Progress visualization and analytics

### 2. Child Interface (Secure Mode)

* Guided daily routines
* Cognitive and motor skill tests
* Speech and communication exercises
* AI-assisted interactive activities

This creates a **closed feedback loop** where:

Child Activity → AI Analysis → Parent Insights → Improved Care Decisions

---

## 🧠 Core Features

* AI-powered assessment reports
* Emotion-aware conversational assistant
* Speech clarity and emotional tone analysis
* Real-time activity monitoring via camera
* Adaptive learning and activity recommendations
* Secure child interface (child-lock system)

---

## 🤖 AI System Design

EchoMind integrates an AI agent platform to power intelligent workflows:

### AI Capabilities

1. **Motor Skill Analysis**

   * Processes test data
   * Compares against normative benchmarks
   * Generates therapy recommendations

2. **Conversational AI (Autism-Friendly)**

   * Structured, predictable dialogue
   * Emotion validation
   * Simplified language patterns

3. **Speech Analysis**

   * Emotion detection
   * Clarity scoring
   * Long-term progress tracking

4. **Vision-Based Monitoring**

   * Engagement detection
   * Task completion tracking
   * Safety signal detection

---

## 🏗️ Architecture

Frontend (React + Vite)
→ Backend API (Flask)
→ AI Layer (OnDemand Agents)
→ Database (MongoDB)
→ Media Processing (Cloudinary)

---

## 🧰 Tech Stack

* Frontend: React, Vite, Tailwind CSS
* Backend: Flask (Python)
* Database: MongoDB
* Authentication: Auth0
* AI Integration: OnDemand AI APIs
* Media Storage: Cloudinary

---

## ⚙️ Setup Instructions

### Prerequisites

* Node.js (v18+)
* Python (v3.9+)
* MongoDB
* Git

---

### Clone Repository

```bash
git clone https://github.com/Rishabh2254/BrainWave_Hackathon_CodeMonks.git
cd BrainWave_Hackathon_CodeMonks
```

---

### Backend Setup

```bash
cd backend
pip install -r requirements.txt
```

Create `.env` file:

```env
MONGO_URI=your_mongodb_uri
AUTH0_DOMAIN=your_auth0_domain
AUTH0_CLIENT_ID=your_client_id
AUTH0_CLIENT_SECRET=your_secret
ONDEMAND_API_KEY=your_api_key
CLOUDINARY_CLOUD_NAME=your_cloud_name
SECRET_KEY=your_secret_key
FRONTEND_URL=http://localhost:5173
```

Run backend:

```bash
python app.py
```

---

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

## 📡 API Highlights

* `/api/ondemand/generate-report` → AI assessment reports
* `/api/ondemand/chat` → Conversational AI
* `/api/ondemand/analyze-video` → Activity monitoring
* `/api/ondemand/analyze-speech` → Speech analysis

---

## 🔐 Security Considerations

* Auth0-based authentication
* Child Lock mode for restricted access
* Secure API communication
* Environment-based secret management

---

## 📈 Scalability & Design Choices

* Modular AI agent integration
* Stateless backend APIs
* Cloud-based media handling
* Extensible architecture for new AI capabilities

---

## 🔮 Future Enhancements

* Multimodal AI (video + audio + text fusion)
* Predictive behavioral analytics
* AI-powered parent coaching
* Long-term developmental modeling

---

## 👨‍💻 Author

Rishabh Srivastava
BTech CSE | AI/ML Enthusiast | Full Stack Developer

---

## 🏁 Summary

EchoMind is not just an application — it is a **scalable AI-driven care system** designed to bring structure, intelligence, and personalization into autism support.

It demonstrates strong capabilities in:

* Full-stack engineering
* AI system integration
* Real-world problem solving
* Product thinking and user empathy

---

## ⭐ If you find this project valuable

Give it a star on GitHub and feel free to connect!
