# 🎓 Adaptive AI Tutor

### AI-Powered Personalized Learning Platform

\<p align="center">
&#x20; A full-stack AI-powered learning platform that personalizes education through intelligent tutoring, adaptive assessments, and performance-based learning recommendations.
\</p>

\<p align="center">   \<a href="[https://www.adaptiveaitutor.me/](https://www.adaptiveaitutor.me/)">     \<strong>🌐 Live Demo\</strong>   \</a>   \&nbsp; | \&nbsp;   \<a href="[https://github.com/Sujal-Shejwal/adaptive-ai-tutor](https://github.com/Sujal-Shejwal/adaptive-ai-tutor)">     \<strong>💻 Source Code\</strong>   \</a> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/React.js-Frontend-61DAFB?logo=react&logoColor=black](https://img.shields.io/badge/React.js-Frontend-61DAFB?logo=react\&logoColor=black)" />   \<img src="[https://img.shields.io/badge/Java-Spring%20Boot-6DB33F?logo=springboot&logoColor=white](https://img.shields.io/badge/Java-Spring%20Boot-6DB33F?logo=springboot\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=google&logoColor=white](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?logo=google\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/RAG-Implemented-purple](https://img.shields.io/badge/RAG-Implemented-purple)" /> \</p>

---

## 📌 Project Overview

**Adaptive AI Tutor** is an AI-powered educational platform designed to make digital learning more personalized, interactive, and effective.

Traditional learning platforms often provide the same learning experience to every student, regardless of their individual understanding or academic performance.

Adaptive AI Tutor addresses this limitation by combining Generative AI, Retrieval-Augmented Generation (RAG), adaptive assessments, and performance analytics.

The platform provides separate interfaces for students and teachers, enabling teachers to manage learning resources and assessments while students receive personalized learning support.

The AI Tutor uses teacher-uploaded course materials to provide context-aware explanations, while adaptive quizzes and performance analysis help identify topics that require additional attention.

## 🎯 Problem Statement

Students often face difficulties understanding complex academic concepts and identifying their weak areas.

Traditional learning systems generally lack:

- Personalized learning assistance.
- Context-aware answers based on course materials.
- Adaptive assessments based on student performance.
- Meaningful performance analysis and learning recommendations.
- Effective communication between teachers and students.

**Proposed Solution:** An intelligent learning platform that combines AI tutoring, adaptive quizzes, document-based knowledge retrieval, and learning analytics to support personalized education.

## ✨ Key Features

### 👨‍🎓 Student Module

- Personalized student dashboard.
- Subject, unit, and topic-wise learning.
- AI-powered tutor for academic doubt solving.
- Context-aware responses using uploaded learning materials.
- AI-generated adaptive practice quizzes.
- Automatic quiz evaluation and result generation.
- Performance tracking and learning analytics.
- Personalized learning recommendations.
- Classroom access and real-time communication.

### 👨‍🏫 Teacher Module

- Dedicated teacher dashboard.
- Subject, unit, and topic management.
- PDF-based learning material uploads.
- Classroom creation and student management.
- Quiz creation and management.
- AI-powered MCQ generation from uploaded course materials.
- Student quiz performance monitoring.
- Classroom announcements and real-time chat.

### 🤖 AI and Intelligent Learning Features

- Retrieval-Augmented Generation (RAG).
- PDF text extraction and document processing.
- Text chunking with overlapping segments.
- Semantic embedding generation.
- Vector similarity search using pgvector.
- Google Gemini API integration.
- AI-generated multiple-choice questions.
- Performance-based adaptive learning recommendations.

### 💬 Real-Time Communication

- WebSocket-based classroom communication.
- STOMP messaging.
- Real-time student–teacher messaging.
- Persistent chat history.

## 🛠️ Technology Stack

| Layer                   | Technologies           |
| ----------------------- | ---------------------- |
| Frontend                | React.js, JavaScript   |
| Styling                 | Tailwind CSS           |
| Backend                 | Java, Spring Boot      |
| API Architecture        | REST APIs              |
| Database                | PostgreSQL             |
| Vector Storage          | pgvector               |
| AI Integration          | Google Gemini API      |
| AI Framework            | Spring AI              |
| Embeddings              | Gemini Embedding Model |
| Document Processing     | Apache PDFBox          |
| Real-Time Communication | WebSocket, STOMP       |
| Version Control         | Git, GitHub            |
| Frontend Hosting        | Vercel                 |
| Database Hosting        | Railway                |

## 🏗️ System Architecture

The application follows a layered frontend–backend architecture.

### 1. Presentation Layer

React.js provides separate interfaces for students and teachers, including dashboards, learning pages, quizzes, and classroom communication.

### 2. Backend Layer

Spring Boot manages business logic, REST API endpoints, authentication, classroom operations, quiz processing, and AI integration.

### 3. Database Layer

PostgreSQL stores application data, including users, subjects, units, topics, classrooms, quizzes, submissions, and learning records.

### 4. Vector Search Layer

pgvector operates within PostgreSQL to store document embeddings and perform semantic similarity searches.

### 5. AI Integration Layer

Google Gemini processes prompts, generates embeddings, answers student questions, and creates quiz questions.

## 🧠 Retrieval-Augmented Generation (RAG) Workflow

The AI Tutor uses RAG to generate responses grounded in teacher-uploaded educational materials.

**Document Ingestion Process**

1. Teacher uploads a PDF learning document.
2. Backend retrieves the uploaded document.
3. Apache PDFBox extracts the document text.
4. Extracted text is divided into smaller chunks with overlapping content.
5. Google Gemini generates vector embeddings.
6. Embeddings are stored in PostgreSQL using pgvector.

**Question Answering Process**

1. Student submits a question through the AI Tutor.
2. The system generates an embedding for the question.
3. pgvector performs semantic similarity search.
4. Relevant document chunks are retrieved.
5. Retrieved context is included in the prompt.
6. Google Gemini generates a context-aware response.
7. The response is displayed to the student.

This approach helps the AI Tutor answer questions using relevant uploaded course material rather than relying only on general model knowledge.

## 📊 Adaptive Learning Workflow

The platform analyzes student quiz performance to identify topics that require improvement.

- Quiz results are recorded.
- Topic-wise performance is evaluated.
- Weak topics are identified.
- Learning recommendations are generated.
- Students can practise identified topics through adaptive quizzes.
- Quiz difficulty and learning recommendations can be adjusted based on performance.

## 📁 Project Structure

```text
adaptive-ai-tutor/
│
├── backend/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/
│   │       │       └── adaptiveaitutor/
│   │       │           └── backend/
│   │       │               ├── config/
│   │       │               ├── controller/
│   │       │               ├── dto/
│   │       │               ├── entity/
│   │       │               ├── repository/
│   │       │               └── service/
│   │       └── resources/
│   ├── pom.xml
│   └── Dockerfile
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── data/
│   │   └── pages/
│   └── package.json
│
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

Follow these steps to run the application locally.

### Prerequisites

Make sure you have installed:

- Java Development Kit (JDK)
- Maven
- Node.js and npm
- PostgreSQL
- pgvector PostgreSQL extension
- Google Gemini API key

### Step 1: Clone the Repository

```bash
git clone https://github.com/Sujal-Shejwal/adaptive-ai-tutor.git

cd adaptive-ai-tutor
```

### Step 2: Configure PostgreSQL

Create a database:

```sql
CREATE DATABASE adaptive_ai_tutor;
```

Enable the pgvector extension:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### Step 3: Configure Backend Environment Variables

Configure the following environment variables:

```env
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/adaptive_ai_tutor

SPRING_DATASOURCE_USERNAME=your_database_username

SPRING_DATASOURCE_PASSWORD=your_database_password

SPRING_AI_GOOGLE_GENAI_API_KEY=your_gemini_api_key

MAIL_USERNAME=your_email

MAIL_PASSWORD=your_email_app_password
```

Never commit actual API keys, database credentials, or email passwords to GitHub.

### Step 4: Start the Backend

Open a terminal:

```bash
cd backend

mvn spring-boot:run
```

Backend URL:

```text
http://localhost:8080
```

### Step 5: Configure and Start the Frontend

Open another terminal:

```bash
cd frontend

npm install
```

Configure the frontend API URL in `frontend/.env`:

```env
VITE_API_BASE_URL=http://localhost:8080
```

Start the development server:

```bash
npm run dev
```

Frontend URL:

```text
http://localhost:5173
```

The application should now be accessible locally.

## 🧪 Testing

The application has been tested through functional workflows, including:

- Student and teacher login workflows.
- Subject and classroom management.
- PDF learning material upload.
- AI Tutor interactions.
- AI quiz generation.
- Quiz attempts and submissions.
- Quiz result calculation.
- Adaptive learning recommendations.
- Student–teacher classroom messaging.
- REST API verification using Postman.

## 🔮 Future Enhancements

- Multilingual AI tutoring.
- Voice-based AI learning assistance.
- More advanced adaptive learning algorithms.
- Predictive student performance analytics.
- Additional AI model integrations.
- Personalized learning paths.
- Advanced educational analytics and reporting.

## 👨‍💻 Developer

**Sujal Shejwal**

B.Tech – Information Technology

GitHub: [Sujal-Shejwal](https://github.com/Sujal-Shejwal)

LinkedIn: [Sujal Shejwal](https://www.linkedin.com/in/sujal-shejwal-76b369259/)

Project Repository: [Adaptive AI Tutor](https://github.com/Sujal-Shejwal/adaptive-ai-tutor)

Live Demo: [https://www.adaptiveaitutor.me/](https://www.adaptiveaitutor.me/)

---

\<p align="center">
&#x20; \<strong>Adaptive AI Tutor — Making Learning Smarter, Personalized, and Accessible.\</strong>
\</p>
