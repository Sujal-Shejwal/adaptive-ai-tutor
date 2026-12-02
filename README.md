# Adaptive AI Tutor

**An AI-powered personalized learning platform built with React, Spring Boot, PostgreSQL, pgvector, and Google Gemini.**

Adaptive AI Tutor is a full-stack educational platform designed to deliver personalized learning experiences through AI-assisted tutoring, adaptive assessments, document-based knowledge retrieval, and performance analytics.

The platform connects students and teachers through dedicated learning and management interfaces. It combines Retrieval-Augmented Generation (RAG) with semantic search to provide context-aware academic assistance based on teacher-uploaded learning materials.

<p align="center">
  <a href="https://www.adaptiveaitutor.me/"><strong>Live Application</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/Sujal-Shejwal/adaptive-ai-tutor"><strong>Source Code</strong></a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/sujal-shejwal-76b369259/"><strong>Developer Profile</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Backend-Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot" />
  <img src="https://img.shields.io/badge/Language-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/AI-Google_Gemini-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google Gemini" />
</p>

---

## 1. Overview

Conventional digital learning platforms often deliver standardized educational content without sufficiently considering individual student performance, learning difficulties, or subject-specific requirements.

Adaptive AI Tutor addresses this challenge through an integrated learning environment that combines:

- **AI-assisted learning:** Context-aware academic assistance powered by Google Gemini.
- **Knowledge retrieval:** RAG-based retrieval of relevant information from uploaded educational documents.
- **Adaptive assessment:** Practice quizzes and performance-based learning recommendations.
- **Learning analytics:** Topic-level performance monitoring to identify areas requiring improvement.
- **Classroom collaboration:** Dedicated teacher and student workflows with real-time communication.

The system is designed around two primary user roles:

| User | Responsibilities |
|---|---|
| Student | Access learning materials, interact with the AI Tutor, attempt quizzes, and monitor academic progress. |
| Teacher | Manage subjects, organize classrooms, upload learning resources, create assessments, and monitor student performance. |

## 2. Core Capabilities

### Student Learning Environment

- Personalized dashboard with academic performance insights.
- Subject, unit, and topic-based learning navigation.
- AI-powered academic question answering.
- Document-grounded explanations using RAG.
- AI-generated adaptive practice quizzes.
- Automated assessment evaluation and scoring.
- Topic-level performance tracking.
- Personalized recommendations for topics requiring improvement.
- Classroom participation and real-time messaging.

### Teacher Management Environment

- Dedicated teacher dashboard.
- Subject, unit, and topic management.
- PDF-based educational resource management.
- Classroom creation and student management.
- Quiz creation and assignment management.
- AI-powered MCQ generation from uploaded course materials.
- Student assessment and performance monitoring.
- Classroom communication and announcements.

### Intelligent Learning Infrastructure

- Retrieval-Augmented Generation (RAG).
- PDF text extraction and preprocessing.
- Overlapping text chunking.
- Vector embedding generation.
- Semantic similarity search using pgvector.
- Google Gemini API integration.
- Performance-driven adaptive learning recommendations.

### Real-Time Communication

- WebSocket-based classroom communication.
- STOMP messaging protocol.
- Real-time message broadcasting.
- Persistent classroom message history.

---

## 3. Technology Stack

The application uses a Java-based backend architecture, a React frontend, and a PostgreSQL database integrated with vector search capabilities.

| Component | Technology | Purpose |
|---|---|---|
| Frontend | React.js | User interface and client-side application |
| Programming Language | JavaScript | Frontend application logic |
| Styling | Tailwind CSS | Responsive UI styling |
| Backend | Java, Spring Boot | Business logic and application services |
| API Layer | Spring Boot REST APIs | Frontend–backend communication |
| Database | PostgreSQL | Relational application data |
| Vector Database | pgvector | Embedding storage and similarity search |
| AI Model | Google Gemini | Generative AI and question answering |
| AI Framework | Spring AI | AI model and vector store integration |
| Embedding Model | Gemini Embedding | Semantic vector generation |
| PDF Processing | Apache PDFBox | PDF text extraction |
| Real-Time Messaging | WebSocket, STOMP | Classroom communication |
| Version Control | Git, GitHub | Source code management |
| Frontend Deployment | Vercel | Frontend hosting |
| Database Hosting | Railway | Database hosting |

---

## 4. System Architecture

The application follows a layered client–server architecture that separates presentation, application logic, persistent storage, and AI-powered processing.

### Architectural Components

**1. Presentation Layer**

React.js provides the student and teacher interfaces, including dashboards, classroom management, learning materials, quizzes, and AI Tutor interactions.

**2. Application Layer**

Spring Boot handles application services, REST endpoints, authentication, business logic, classroom operations, assessment workflows, and AI integration.

**3. Data Layer**

PostgreSQL manages structured application data such as users, subjects, units, topics, classrooms, quizzes, submissions, and performance records.

**4. Vector Retrieval Layer**

pgvector operates within PostgreSQL to store document embeddings and support semantic similarity searches.

**5. AI Integration Layer**

Spring AI integrates Google Gemini models for generative responses and embedding operations.

### High-Level Architecture

```text
                  CLIENT APPLICATION
                         |
                  React.js Frontend
                         |
                    REST APIs
                         |
                 Spring Boot Backend
                         |
          +--------------+--------------+
          |              |              |
      Application     AI Services     WebSocket
       Services       (Spring AI)      / STOMP
          |              |              |
          |          Google Gemini   Classroom
          |             API           Messaging
          |              |
          +--------------+
                         |
                   PostgreSQL
                         |
                      pgvector
                         |
                Semantic Retrieval
```

---

## 5. Retrieval-Augmented Generation (RAG)

The AI Tutor implements Retrieval-Augmented Generation to provide answers grounded in teacher-uploaded educational resources.

Rather than depending exclusively on the general knowledge of a language model, the system retrieves relevant document content and supplies it as contextual information during response generation.

### 5.1 Document Ingestion Pipeline

The ingestion workflow processes uploaded PDF documents into searchable vector representations.

```text
Teacher Uploads PDF
        |
        v
PDF Retrieval
        |
        v
Text Extraction (Apache PDFBox)
        |
        v
Text Chunking
        |
        v
Embedding Generation
        |
        v
PostgreSQL + pgvector
```

**Processing stages:**

1. A teacher uploads an educational PDF.
2. The backend retrieves the uploaded document.
3. Apache PDFBox extracts the document text.
4. The extracted content is divided into smaller overlapping chunks.
5. Google Gemini generates embeddings for the text chunks.
6. Embeddings and associated document content are stored in PostgreSQL using pgvector.

### 5.2 Context-Aware Question Answering

When a student submits a question, the system retrieves relevant document content before generating the response.

```text
Student Question
       |
       v
Question Embedding
       |
       v
Vector Similarity Search
       |
       v
Relevant Document Chunks
       |
       v
Context Construction
       |
       v
Google Gemini
       |
       v
AI Tutor Response
```

**Retrieval stages:**

1. The student submits an academic question.
2. The question is converted into an embedding.
3. pgvector performs semantic similarity search.
4. Relevant document chunks are retrieved.
5. Retrieved content is incorporated into the model prompt.
6. Google Gemini generates a context-aware response.
7. The response is returned to the student.

This architecture improves the relevance of responses by incorporating information from the actual learning resources used in the classroom.

---

## 6. Adaptive Learning and Assessment

The adaptive learning module uses assessment performance to identify areas where students may require additional practice.

### Assessment Workflow

1. The student completes a quiz.
2. The system evaluates submitted answers.
3. Assessment results are recorded.
4. Topic-level performance is analyzed.
5. Areas requiring improvement are identified.
6. Learning recommendations are generated.
7. Students can practise recommended topics through adaptive quizzes.

### AI-Powered Quiz Generation

Teachers can generate multiple-choice questions from uploaded course materials by selecting the relevant subject, unit, and topic.

The adaptive practice module also generates personalized quizzes using the selected topic and student-related learning information.

This provides an integrated assessment workflow connecting course content, AI question generation, student performance, and personalized practice.

---

## 7. Real-Time Classroom Communication

Classroom communication is implemented using Spring WebSocket support and the STOMP messaging protocol.

The backend uses a message broker to distribute classroom messages to subscribed clients.

**Communication workflow:**

1. A student or teacher establishes a WebSocket connection.
2. The client subscribes to the relevant classroom topic.
3. A message is sent to the application's messaging destination.
4. The backend processes and persists the message.
5. The message is broadcast to the classroom subscribers.
6. Connected participants receive the message in real time.

This enables classroom communication without repeatedly polling REST endpoints for new messages.

---

## 8. Database Design

PostgreSQL is used as the primary relational database.

The application maintains structured records for its major functional modules, including:

- User accounts and roles.
- Subjects, units, and topics.
- Classroom information and memberships.
- Learning materials and document metadata.
- Quizzes and assessment questions.
- Quiz attempts and submissions.
- Student performance records.
- Classroom chat messages.
- Notifications.

### Vector Storage

The pgvector extension adds vector similarity search capabilities to PostgreSQL.

It is used alongside relational data storage to support semantic retrieval of educational document content.

This approach provides a unified database environment for structured application information and AI-related vector data.

---

## 9. Testing and Verification

The application has undergone functional testing across its primary user workflows.

| Area | Verification |
|---|---|
| Authentication | Student and teacher login workflows |
| Subject Management | Subject, unit, and topic operations |
| Classroom Management | Classroom and student management |
| Learning Resources | PDF upload and document processing |
| AI Tutor | AI interactions and document-grounded responses |
| Quiz Management | Quiz creation and management |
| AI Quiz Generation | AI-based MCQ generation |
| Assessment | Quiz attempts, submissions, and result calculation |
| Adaptive Learning | Topic performance and learning recommendations |
| Classroom Chat | Student–teacher messaging |
| API Verification | REST API testing using Postman |

---

## 10. Local Development Setup

Follow the instructions below to configure and run the application locally.

### Prerequisites

Ensure the following tools are installed:

- Java Development Kit (JDK).
- Apache Maven.
- Node.js and npm.
- PostgreSQL.
- pgvector PostgreSQL extension.
- Google Gemini API key.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Sujal-Shejwal/adaptive-ai-tutor.git

cd adaptive-ai-tutor
```

### Step 2: Configure the Database

Create a PostgreSQL database:

```sql
CREATE DATABASE adaptive_ai_tutor;
```

Enable the pgvector extension:

```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

### Step 3: Configure Backend Environment Variables

Configure the required environment variables in your local development environment.

```env
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/adaptive_ai_tutor

SPRING_DATASOURCE_USERNAME=your_database_username

SPRING_DATASOURCE_PASSWORD=your_database_password

SPRING_AI_GOOGLE_GENAI_API_KEY=your_gemini_api_key

MAIL_USERNAME=your_email

MAIL_PASSWORD=your_email_app_password
```

**Security note:** Never commit actual API keys, database credentials, or email passwords to the repository.

### Step 4: Run the Backend

Open a terminal:

```bash
cd backend

mvn spring-boot:run
```

Backend development URL:

```text
http://localhost:8080
```

### Step 5: Install Frontend Dependencies

Open a separate terminal:

```bash
cd frontend

npm install
```

Configure the frontend API endpoint using the environment variable expected by your application.

For example, if the application uses `VITE_API_BASE_URL`:

```env
VITE_API_BASE_URL=http://localhost:8080
```

### Step 6: Run the Frontend

```bash
npm run dev
```

Frontend development URL:

```text
http://localhost:5173
```

The application should now be available in your browser.

---

## 11. Deployment

The project has been deployed using the following hosting services:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Database | Railway |
| Custom Domain | adaptiveaitutor.me |

**Application URL:** https://www.adaptiveaitutor.me/

The application has previously been deployed and made accessible through its custom domain. Current public availability depends on the hosting account and deployment status.

---

## 12. Future Development

Potential areas for further development include:

- Multilingual academic assistance.
- Voice-enabled AI tutoring.
- More advanced adaptive learning algorithms.
- Predictive student performance analytics.
- Additional AI model integrations.
- Personalized learning path generation.
- Advanced educational reporting and analytics.

---

## 13. Project Information

| Attribute | Details |
|---|---|
| Project Name | Adaptive AI Tutor |
| Project Type | Full-Stack AI-Powered Educational Platform |
| Domain | Artificial Intelligence / EdTech |
| Frontend | React.js |
| Backend | Java, Spring Boot |
| Database | PostgreSQL, pgvector |
| AI Integration | Google Gemini, Spring AI |
| Repository | [adaptive-ai-tutor](https://github.com/Sujal-Shejwal/adaptive-ai-tutor) |

---

## 14. Author

**Sujal Shejwal**

B.Tech in Information Technology

- GitHub: [github.com/Sujal-Shejwal](https://github.com/Sujal-Shejwal)
- LinkedIn: [linkedin.com/in/sujal-shejwal-76b369259](https://www.linkedin.com/in/sujal-shejwal-76b369259/)

---

<p align="center">
  <strong>Adaptive AI Tutor</strong>
  <br />
  Intelligent Learning. Personalized Education.
</p>
