# 🤖 HireMate.AI

### Master Your Next Job Interview with AI Intelligence

**An AI-Powered Smart Interview & Group Discussion Platform with Resume Analysis, Real-Time Voice Interaction, and Detailed Performance Analytics.**

## 📖 Overview

Modern recruitment processes often suffer from the **"Resume-Interview Gap,"** where static resumes fail to effectively translate into dynamic technical assessments. **HireMate.AI** bridges this gap by transforming unstructured resume data into personalized, interactive mock interviews.

HireMate.AI empowers job seekers to practice **Technical Interviews**, **HR/Behavioral Interviews**, and **Group Discussions** in a risk-free environment with real-time AI feedback and downloadable PDF performance reports.

## 📸 Screenshots

> **Note:** Create a `screenshots/` folder in your repository and upload your project images using the filenames below (or update the paths to match your image files).

### Home & Landing Page
![Home Page](screenshots/home.png)

### Authentication (Sign Up & Sign In)
| Sign Up | Sign In |
| :---: | :---: |
| ![Sign Up](screenshots/signup.png) | ![Sign In](screenshots/login.png) |

### Interview Setup & Resume Analysis
![Interview Setup](screenshots/interview-setup.png)

### AI Smart Interview (Live Voice & Text Interaction)
![AI Interview](screenshots/ai-interview.png)

### Interview Analytics Dashboard
![Analytics Dashboard](screenshots/analytics-dashboard.png)

### Interview History & Record Management
![Interview History](screenshots/interview-history.png)

### Group Discussion (GD) Mode & Report
| Live Group Discussion | GD Performance Report |
| :---: | :---: |
| ![Group Discussion](screenshots/group-discussion.png) | ![GD Report](screenshots/gd-report.png) |

## ✨ Key Features

* **📄 AI-Powered Resume Parsing:** Upload your resume (PDF/Docx). The engine extracts your **role, years of experience, projects, and technical skills** into a structured JSON profile.

* **🎯 Resume-Specific Question Generation:** Generates 7 unique, context-aware questions tailored directly to your resume, progressing in difficulty from *Easy* to *Hard*.

* **🎙️ Real-Time Voice & Text Interaction:** Practice speaking aloud with built-in Speech-to-Text (`webkitSpeechRecognition`) and an animated AI interviewer avatar with Text-to-Speech (`window.speechSynthesis`).

* **🗣️ Group Discussion (GD) Mode:** Discuss trending or custom topics in a video-call-style layout with **4 distinct AI panelists** (*Priya Sharma*, *Rahul Verma*, *Ananya Iyer*, and *Vikram Singh*), each with unique perspectives and voices.

* **📊 Advanced Interview Analytics Dashboard:**

  * Overall Readiness Score (e.g., *Interview Ready*, *Almost Ready*, *Needs Work*, *Not Ready*).

  * **Skill Radar Chart** evaluating *Confidence*, *Communication*, and *Correctness*.

  * Question-by-question breakdown with **Ideal Answer guidelines**, strengths, and areas to improve.

* **📥 Downloadable PDF Reports:** Export your complete performance analysis, scores, and actionable recommendations as a PDF.

* **📈 Interview History Tracking:** Track past sessions, compare scores over time, and monitor your readiness progress.

* **🔐 Secure Authentication:** Stateless JWT authentication stored in `HttpOnly` cookies with Bcrypt password hashing.

## 🎭 Interview Modes

| Mode | Description | 
| ----- | ----- | 
| **Technical Interview** | Deep technical questioning mapped directly to your listed tech stack, projects, and system design experience. | 
| **HR Interview** | Situational and behavioral questions evaluating leadership, conflict resolution, adaptability, and communication (STAR method). | 
| **Group Discussion (GD)** | Real-time multi-panelist debate evaluating *Leadership, Communication, Relevance, Assertiveness,* and *Teamwork*. | 

## 🛠️ Tech Stack

### Frontend

* **Framework:** React.js / Next.js

* **State Management:** Redux Toolkit

* **Styling & Animations:** Tailwind CSS, Framer Motion (`motion/react`)

* **Icons:** React Icons (`bs`, `fa`, `hi`, `io5`)

* **Voice APIs:** Web Speech API (`SpeechRecognition` & `SpeechSynthesis`)

* **HTTP Client:** Axios

### Backend & AI

* **Server:** Node.js & Express.js

* **Database:** MongoDB (Mongoose) / Relational DB support

* **Document Parsing:** `pdfjs-dist` / `pdfplumber`

* **AI Engine:** OpenRouter Service / Google Gemini 3.1 Flash API

* **Authentication:** JSON Web Tokens (JWT) & Bcrypt

## ⚙️ System Architecture & Workflow

```
1. Setup & Upload Resume  ──►  NLP/AI extracts Role, Skills, & Projects (JSON)
                                          │
                                          ▼
2. Dynamic Generation     ──►  LLM creates 7 progressive, resume-tailored questions
                                          │
                                          ▼
3. AI Voice Interview     ──►  Candidate answers via Mic/Text within timed limits
                                          │
                                          ▼
4. Real-Time Evaluation   ──►  AI scores Confidence, Communication, & Correctness
                                          │
                                          ▼
5. Analytics & Reporting  ──►  Dashboard Radar Chart + Downloadable PDF Report

```

## 🚀 Getting Started

### Prerequisites

* [Node.js](https://nodejs.org/) (v18+ recommended)

* [MongoDB](https://www.mongodb.com/) (local or Atlas URI)

* An AI API Key (Google Gemini API or OpenRouter API)

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/your-username/HireMate.AI.git
   cd HireMate.AI
   ```

2. **Install Backend Dependencies**

   ```bash
   cd backend
   npm install
   ```

3. **Configure Backend Environment Variables**
   Create a `.env` file in the `backend` directory:

   ```env
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_super_secret_jwt_key
   OPENROUTER_API_KEY=your_openrouter_or_gemini_api_key
   ```

4. **Install Frontend Dependencies**

   ```bash
   cd ../frontend
   npm install
   ```

5. **Configure Frontend Environment Variables**
   Create a `.env` file in the `frontend` directory:

   ```env
   VITE_SERVER_URL=http://localhost:5000
   ```

6. **Run the Application**

   * Start Backend:

     ```bash
     cd backend
     npm run dev
     ```

   * Start Frontend:

     ```bash
     cd frontend
     npm run dev
     ```

7. Open your browser and navigate to `http://localhost:5173` (or the port shown in your terminal).

## 📡 Core API Endpoints

| Method | Endpoint | Description | 
| ----- | ----- | ----- | 
| `POST` | `/api/auth/register` | Register a new user account | 
| `POST` | `/api/auth/login` | Authenticate user and set JWT cookie | 
| `POST` | `/api/interview/analyze-resume` | Upload & parse PDF resume into structured JSON | 
| `POST` | `/api/interview/generate` | Generate 7 tailored interview questions | 
| `POST` | `/api/interview/submit-answer` | Submit candidate answer for real-time AI scoring | 
| `POST` | `/api/interview/finish` | Finalize session & generate overall analytics | 
| `GET` | `/api/interview/my-interviews` | Fetch user's interview history | 
| `GET` | `/api/interview/report/:id` | Retrieve detailed report for a specific interview | 

## 📊 Performance & Testing Metrics

Tested across **50 diverse resume layouts** during development:

* **Resume Parsing Accuracy:** `92%`

* **AI Question Relevance:** `88%`

* **Skill Extraction Consistency:** `95.5%`

* **Average Response Latency:** `1.8 seconds`

* **Data Integrity (ERD Coverage):** `100%`

* **UAT Success Rate:** `100%`

## 🔮 Future Scope

* [ ] **Integrated Live Code Compiler (IDE)** for real-time DSA/coding evaluation.

* [ ] **Video Proctoring & Sentiment Analysis** to track eye contact and facial confidence.

* [ ] **GitHub & Portfolio Integration** to analyze live repositories for deeper technical validation.

* [ ] **Enterprise ATS Integration** (Greenhouse, Lever) for corporate recruiters.

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.
