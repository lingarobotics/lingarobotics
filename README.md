# Hi, I'm **Ramalingam Jayavelu**

Final-year **Robotics & Automation Engineering** student with a **Minor in Computer Science & Engineering (Full Stack Development)**, focused on backend engineering, software architecture, and system design.

I develop software systems across backend engineering, AI-powered retrieval, knowledge platforms, and educational technology.

![Portfolio Homepage](home-page-portfolio.png)
🌐 **Portfolio:** [linga.engineer](https://linga.engineer)  
📄 **Resume:** [View Resume](https://resume.linga.engineer/)  
💻 **GitHub:** [github.com/lingarobotics](https://github.com/lingarobotics)  
📧 **Contact:** contact@linga.engineer

---

## LGC Systems

**Founder & Software Engineer | LGC Systems**

LGC Systems (Learn. Govern. Construct.) is my independent software engineering initiative through which I develop educational platforms, backend applications, and AI-integrated systems.

---

## Completed Projects

### 1. Learn With Linga

**Insight-driven Engineering Knowledge Platform**
![Insights Publishing Platform - Homepage](home-page-insights-website.png)

[Live Platform](https://insights.linga.engineer) · [GitHub Repository](https://github.com/lingarobotics/learning-insights-lgc)

Developed a convention-over-configuration publishing platform where Markdown files serve as the single source of truth for content, metadata, and route generation.

- Implemented filesystem-backed serverless APIs that dynamically resolve content routes and expose Markdown documents through structured JSON responses.
- Designed automatic metadata extraction and dynamic content rendering without requiring application code changes for new content.
- Built a structured knowledge platform publishing **90+ engineering insights across 12 perspectives** covering software engineering concepts and technologies.

**Architecture:** React, TypeScript, Vite, Markdown, Serverless Functions.

---

### 2. BugSense AI

**Semantic Bug Retrieval and Duplicate Detection System**

[GitHub Repository](https://github.com/lingarobotics/bug-sense-ai)

Developed as a hackathon team project, BugSense AI identifies semantically similar defect reports through embedding-based retrieval and similarity classification.

- Designed a modular architecture separating AI processing, clustering, service, and API layers.
- Implemented semantic bug retrieval using Sentence Transformers and FAISS vector indexing.
- Developed threshold-based classification to identify duplicate, possible-duplicate, and new defect reports.
- Applied DBSCAN clustering with cosine distance to group semantically related defect reports.

**Technologies:** Python, Sentence Transformers, FAISS, DBSCAN, FastAPI.

---

## Ongoing Projects

### 1. NeuroForge Nexus

**Software Delivery Coordination Platform**

[GitHub Repository](https://github.com/lingarobotics/neuroforge-nexus)

An enterprise-oriented software delivery coordination platform developed as part of the **Infosys Springboard Virtual Internship 7.0**.

The platform covers employee lifecycle management, project coordination, sprint planning, task workflows, and an evolving CI/CD and DevOps operations layer.

**Application Architecture**

- Building the frontend with Angular 20 and the backend with Java 25 and Spring Boot.
- Using PostgreSQL 16 for persistent application data, relational modeling, and application-level authorization.
- Integrating Keycloak for identity management through OpenID Connect and Authorization Code Flow with PKCE.
- Implementing role-based authorization in the backend, keeping identity management separate from application permissions.
- Integrating Apache Kafka for asynchronous task-event processing.

**CI/CD and DevOps Platform (Milestone 3)**

- Developing provider integrations for GitHub Actions and Jenkins to coordinate pipeline execution and build tracking.
- Designing build-attempt lifecycle management, webhook processing, and execution reconciliation.
- Integrating SonarQube for code analysis and quality-gate evaluation.
- Extending the platform toward Docker/OCI artifact management, environment-based deployments, release tracking, and rollback workflows.
- Maintaining auditable execution records and explicit separation between application state and external provider execution state.

**Technologies:** Java 25, Spring Boot, Angular 20, PostgreSQL, Keycloak, Apache Kafka, Docker, GitHub Actions, Jenkins, SonarQube.

---

### 2. Linga: The Engineered Persona

**Portfolio-Scoped Agentic AI System**

An AI-powered engineering persona designed to represent my technical knowledge, project experience, engineering decisions, and documented problem-solving journeys.

Unlike a general-purpose chatbot, the system is intended to answer questions about my engineering work using a curated and continuously evolving technical knowledge base.

**Knowledge and Retrieval Architecture**

- Designing a knowledge base using structured Markdown documents containing project details, architecture decisions, implementation records, debugging journeys, and technical documentation.
- Developing a hybrid retrieval pipeline combining PostgreSQL full-text search and pgvector-based semantic retrieval.
- Implementing evidence-based answer verification to ensure generated responses remain grounded in the available knowledge base.
- Designing bounded regeneration and explicit handling of insufficient knowledge rather than allowing unsupported answers.

**Agentic Workflows and Application Control**

- Separating deterministic application authority from probabilistic AI orchestration.
- Using Java/Spring Boot to govern authentication, authorization, persistence, and application-side effects.
- Using Python for agent workflows, retrieval orchestration, and AI-driven reasoning.
- Designing controlled email workflows with user-provided intent, editable AI-generated drafts, email OTP verification, and explicit user approval before sending.
- Developing a knowledge-ingestion lifecycle with reviewable document processing and controlled knowledge updates.

**Technologies:** Java, Spring Boot, Python, PostgreSQL, pgvector, RAG, AI Agent Workflows, Brevo.

---

### 3. ResultGrid

**Backend-Oriented Academic Result Delivery Platform**

[GitHub Repository](https://github.com/lingarobotics/ResultGrid)

A backend engineering project exploring reliable university examination-result delivery during high-demand publication periods.

- Designing a relational academic data model across districts, colleges, departments, academic years, and student records.
- Exploring high-read backend architecture and caching strategies to reduce database contention.
- Developing layered backend components using Spring Boot and PostgreSQL.
- Planning performance evaluation around concurrent access and result-retrieval workloads.

**Technologies:** Java, Spring Boot, PostgreSQL, Spring Data JPA, Caffeine, Spring Boot Actuator.

---

## Technical Focus

- **Backend Engineering:** Java, Spring Boot, REST API Design
- **Programming:** Java, Python, JavaScript, TypeScript, SQL
- **Databases:** PostgreSQL, Relational Modeling, Database Design
- **System Design:** Software Architecture, Concurrency, Caching, Scalability
- **AI Engineering:** RAG, Vector Search, Semantic Retrieval, Agentic Workflows
- **Infrastructure & DevOps:** Docker, GitHub Actions, Jenkins, CI/CD
- **Identity & Security:** Keycloak, OAuth 2.0, OpenID Connect

---

**Portfolio:** https://linga.engineer  
**GitHub:** https://github.com/lingarobotics  
**Email:** contact@linga.engineer  
**Location:** Chennai, Tamil Nadu, India
