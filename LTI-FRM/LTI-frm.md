# LTI Software Short Description

## Project Overview: FutureHire AI
FutureHire AI is an AI-powered Applicant Tracking System (ATS) built for medium to large IT businesses. Its core mission is to streamline recruitment, reduce hiring time, and significantly enhance the candidate experience by automating tasks and providing deep, actionable insights.

---

## Value & Competitive Advantage

FutureHire AI isn't just an ATS; it's a strategic advantage for IT talent acquisition.

### Key Value Delivered

- **Faster Hiring**: Dramatically cuts time-to-hire for critical IT roles.
- **Higher Quality Candidates**: Leverages AI to identify the best-fit technical talent.
- **Superior Candidate Experience**: Transforms the application process into an engaging journey.
- **Optimized Resources**: Frees up recruiters for strategic talent engagement.

### Competitive Edge

- **Contextual AI**: Goes beyond keywords with AI-Powered Resume Parsing and Skill Graph Analysis for true understanding of IT proficiencies.
- **Proactive Insights**: Predictive Analytics forecast candidate success and optimize strategies.
- **Integrated D&I**: Built-in Diversity & Inclusion Tools ensure equitable hiring.
- **Seamless IT Integration**: Robust Integration Hub connects with all key IT-specific HR and developer platforms.

---

## Core Functionalities

FutureHire AI's intelligent features cover the entire recruitment spectrum:

- **AI-Powered Resume Parsing**: Advanced AI to understand resume context, not just keywords.
- **Skill Graph Analysis**: Maps candidate skills to job needs using sophisticated knowledge graphs.
- **Predictive Analytics**: Forecasts candidate success based on historical data.
- **Real-time Collaboration**: Enables seamless multi-stakeholder feedback and evaluation.
- **Automated Communication**: Smart scheduling and personalized candidate engagement.
- **Diversity & Inclusion Tools**: Detects bias and suggests inclusive language.
- **Integration Hub**: Connects with job boards, HR systems, and assessment platforms.
- **Compliance Management**: Automated tracking of hiring regulations.
- **Candidate Experience Portal**: Interactive status tracking and feedback system.
- **Analytics Dashboard**: Comprehensive metrics, pipeline analysis, and ROI tracking.

---

## Lean Canvas: FutureHire AI

| **Key Partners**                     | **Key Activities**                        | **Value Propositions**                                | **Customer Relationships**          | **Customer Segments**           |
| :------------------------------------ | :----------------------------------------- | :---------------------------------------------------- | :---------------------------------- | :------------------------------ |
| - Job Boards, HRIS Providers          | - AI/ML Development & Training             | **Unfair Advantage:**                                 | - Dedicated Account Managers        | - Medium to Large IT Businesses |
| - Assessment Platform Providers       | - Software Development, Sales & Marketing  | - Contextual AI for IT Skills                         | - Online Support, Community         | - Tech Startups                 |
|                                       | - Customer Support & Innovation            | - Predictive Talent Intelligence                      | - User Conferences                  |                                 |
|                                       |                                            | - Enhanced Candidate Experience                       |                                     |                                 |
| **Cost Structure**                    | **Revenue Streams**                        | **Channels**                                          |                                     |                                 |
| - R&D (AI, ML, Software)              | - Subscription Fees (Tiered)               | - Direct Sales (Enterprise Team)                     |                                     |                                 |
| - Cloud & Hosting                     | - Usage-based Pricing                      | - Digital Marketing, Industry Events                 |                                     |                                 |
| - Sales, Marketing, Support           | - Premium Feature Add-ons                  | - Partnerships, Online Demos                         |                                     |                                 |

---

## Main Use Cases

### Automated Candidate Sourcing & Matching
This encompasses the core functionalities of AI-Powered Resume Parsing, Skill Graph Analysis, and AI Matching (in Phase 2). The primary goal is to efficiently identify and match suitable candidates to open roles, moving beyond simple keyword matching to contextual understanding and skill mapping. This significantly reduces the manual effort in reviewing applications and shortlisting candidates.
#### Use Case 1 Diagram

```mermaid
graph TD
    Candidate["Candidate"] -->|"Applies for jobs and tracks application status via the portal."| UC_Portal
    Recruiter["Recruiter"] -->|"Manages hiring processes, reviews candidates within the ATS."| UC_Workflow
    HiringManager["Hiring Manager"] -->|"Evaluates candidates, provides feedback on applications."| UC_Workflow
    Admin["Administrator"] -->|"Manages system configurations and integrations."| UC_Workflow

    subgraph "FutureHire AI System"
        UC_Workflow["Recruitment Workflow Management"]
        UC_Portal["Candidate Experience Portal Interaction"]
        UC_JobPosting["Manage Job Postings"]
        UC_CandidateDB["Handle Candidate Database"]
        UC_Interviews["Coordinate Interviews"]
        UC_AutoComm["Automate Candidate Communication"]
        UC_Collaboration["Enable Real-time Collaboration"]
        UC_Compliance["Manage Compliance"]
        UC_Integrate["Integrate with External Systems"]

        UC_Workflow --> UC_JobPosting
        UC_Workflow --> UC_CandidateDB
        UC_Workflow --> UC_Interviews
        UC_Workflow --> UC_AutoComm
        UC_Workflow --> UC_Collaboration
        UC_Workflow --> UC_Compliance
        UC_Workflow --> UC_Portal
        UC_Workflow --> UC_Integrate
    end

    ExternalSystems["External Systems"] -->|"Interacts with integration use case."| UC_Integrate
```

### Streamlined Recruitment Workflow Management
This use case covers the operational aspects of managing the entire hiring process. It includes features like Simple Job Posting, Candidate Database, Basic Communication, Interview Management, Real-time Collaboration, and Automated Communication. The aim here is to automate and organize tasks related to job posting, candidate tracking, scheduling, and stakeholder communication, making the recruitment process more efficient and less prone to manual errors.
#### Use Case 2 Diagram

```
@startuml
left to right direction

actor "Candidate" as Candidate
actor "Recruiter" as Recruiter
actor "Hiring Manager" as HiringManager
actor "Administrator" as Admin
actor "External Systems" as ExternalSystems

rectangle "FutureHire AI System" {
  usecase "Recruitment Workflow Management" as UC_Workflow

  ' Sub-Use Cases for Workflow Management
  usecase "Manage Job Postings" as UC_JobPosting
  usecase "Handle Candidate Database" as UC_CandidateDB
  usecase "Coordinate Interviews" as UC_Interviews
  usecase "Automate Candidate Communication" as UC_AutoComm
  usecase "Enable Real-time Collaboration" as UC_Collaboration
  usecase "Manage Compliance" as UC_Compliance
  usecase "Facilitate Candidate Portal Access" as UC_Portal

  ' Core Includes for Main Use Case
  UC_Workflow ..> UC_JobPosting : <<includes>>
  UC_Workflow ..> UC_CandidateDB : <<includes>>
  UC_Workflow ..> UC_Interviews : <<includes>>
  UC_Workflow ..> UC_AutoComm : <<includes>>
  UC_Workflow ..> UC_Collaboration : <<includes>>
  UC_Workflow ..> UC_Compliance : <<includes>>
  UC_Workflow ..> UC_Portal : <<includes>>

  ' Shared Include for External Systems Integration
  usecase "Integrate with External Systems" as UC_Integrate
  UC_Workflow ..> UC_Integrate : <<includes>>
}

' Actor to Use Case Associations
Recruiter -- UC_Workflow
HiringManager -- UC_Workflow
Candidate -- UC_Portal
Admin -- UC_Workflow
Admin -- UC_Integrate 

' External Systems Interactions with the integration use case
ExternalSystems -- UC_Integrate
@enduml
```

### Data-Driven Hiring Decisions & Optimization
This use case focuses on leveraging data and analytics to improve recruitment outcomes. It incorporates Predictive Analytics, Basic Analytics, Advanced Reporting, and Analytics Dashboard. The objective is to provide actionable insights into hiring metrics, forecast candidate success, track ROI, and identify areas for improvement in the recruitment strategy, ultimately leading to higher quality hires and reduced costs.
#### Use Case 3 Diagram

```
@startuml
left to right direction

actor "Recruiter" as Recruiter
actor "Hiring Manager" as HiringManager
actor "Administrator" as Admin
actor "External Systems" as ExternalSystems

rectangle "FutureHire AI System" {
  usecase "Data-Driven Hiring Insights" as UC_Insights

  ' Sub-Use Cases for Hiring Insights
  usecase "Generate Basic Analytics" as UC_BasicAnalytics
  usecase "Perform Predictive Analytics" as UC_Predictive
  usecase "Create Advanced Reports" as UC_AdvReports
  usecase "Display Analytics Dashboard" as UC_Dashboard

  ' Core Includes for Main Use Case
  UC_Insights ..> UC_BasicAnalytics : <<includes>>
  UC_Insights ..> UC_Predictive : <<includes>>
  UC_Insights ..> UC_AdvReports : <<includes>>
  UC_Insights ..> UC_Dashboard : <<includes>>

  ' Shared Include for External Systems Integration
  usecase "Integrate with External Systems" as UC_Integrate
  UC_Insights ..> UC_Integrate : <<includes>>
}

' Actor to Use Case Associations
Recruiter -- UC_Insights
HiringManager -- UC_Insights
Admin -- UC_Insights
Admin -- UC_Integrate 

' External Systems Interactions with the integration use case
ExternalSystems -- UC_Integrate
@enduml
```

---

## Data Model and Relations

```
@startuml
hide methods
skinparam classAttributeIconSize 0

class User {
  - id : UUID
  - username : String
  - email : String
  - passwordHash : String
  - roles : Set<String> {Recruiter, HiringManager, Admin}
}

class Candidate {
  - id : UUID
  - firstName : String
  - lastName : String
  - email : String
  - phone : String
  - resumeText : Text
  - parsedResumeData : JSONB
  - diversityData : JSONB
  - currentStatus : String
}

class JobPosting {
  - id : UUID
  - title : String
  - description : Text
  - department : String
  - location : String
  - status : Enum<JobStatus>
  - postedDate : DateTime
  - closingDate : DateTime
  - creatorUserId : UUID
}

class Application {
  - id : UUID
  - applicationDate : DateTime
  - currentStage : Enum<ApplicationStage>
  - matchingScore : Decimal
  - feedbackSummary : Text
  - candidateId : UUID
  - jobPostingId : UUID
}

class Skill {
  - id : UUID
  - name : String
  - category : String
}

class CandidateSkill {
  - candidateId : UUID
  - skillId : UUID
  - proficiency : String
}

class JobSkillRequirement {
  - jobPostingId : UUID
  - skillId : UUID
  - requiredProficiency : String
  - isMandatory : Boolean
}

class Interview {
  - id : UUID
  - scheduledDateTime : DateTime
  - type : Enum<InterviewType>
  - status : Enum<InterviewStatus>
  - feedback : Text
  - applicationId : UUID
  - interviewerUserId : UUID
}

class CommunicationLog {
  - id : UUID
  - type : Enum<CommunicationType>
  - subject : String
  - body : Text
  - sentDateTime : DateTime
  - senderUserId : UUID
  - recipientCandidateId : UUID
  - applicationId : UUID [Optional]
}

class Metric {
  - id : UUID
  - name : String
  - value : Decimal
  - calculationDate : Date
  - period : String
  - jobPostingId : UUID [Optional]
}

' Relationships

User "1" -- "0..*" JobPosting : creates >
User "1" -- "0..*" Interview : conducts >
User "1" -- "0..*" CommunicationLog : sends >

Candidate "1" -- "0..*" Application : submits >
Candidate "1" -- "0..*" CommunicationLog : receives >

JobPosting "1" -- "0..*" Application : has >

Application "1" -- "0..*" Interview : includes >
Application "0..1" -- "0..*" CommunicationLog : relates to >

' Many-to-Many relationships resolved by junction tables
Candidate "1" *-- "0..*" CandidateSkill
CandidateSkill "0..*" -- "1" Skill

JobPosting "1" *-- "0..*" JobSkillRequirement
JobSkillRequirement "0..*" -- "1" Skill

' Metrics are derived from other data, not a direct foreign key relationship
Metric .r.> Application : derived from
Metric .r.> JobPosting : derived from
@enduml
```

## High Level System Design


Based on this MVP focus, and leveraging best practices from modern AI/SaaS platforms, my architectural recommendations remain centered on a **Cloud-Native, Microservices-oriented approach**. This paradigm is widely adopted by innovative software, precisely because it offers the agility, scalability, and cost-efficiency needed for a product to start small and grow without fundamental architectural rehauls.

Here’s why these choices are particularly strong for an MVP like FutureHire AI:

1.  **Rapid Iteration & Feature Delivery:** With microservices, small, independent teams can work on different parts of the system concurrently, accelerating development cycles.
2.  **Focus on Core Value:** Managed cloud services allow your team to concentrate on building the unique AI and recruitment logic, rather than spending precious MVP time on infrastructure provisioning, patching, and maintenance.
3.  **"Pay-as-you-Go" Cost Model:** Cloud services minimize large upfront capital expenditures, aligning perfectly with MVP budgets. You only pay for the resources you consume, scaling costs with usage.
4.  **Inherent Scalability for AI Components:** AI features like resume parsing or predictive analytics can be resource-intensive and bursty. A microservices architecture, combined with cloud elasticity, allows these specific components to scale independently when demand peaks, without over-provisioning your entire system.
5.  **Future-Proofing without Over-engineering:** This architecture provides a solid foundation. You start with the most critical services and managed databases, and as your MVP gains traction, you can incrementally add more services, refine existing ones, or introduce more specialized data stores (like the Graph DB for Skill Graph analysis, which might be a later MVP phase or even post-MVP).

### High-Level System Architecture Diagram (MVP-Focused)

This diagram outlines the key components that would form the backbone of your FutureHire AI MVP.

```
graph TD
    %% Define main system components with simple IDs and labels
    subgraph "FutureHire AI System (MVP)"
        FE[Frontend SPA/PWA]
        API[API Gateway]

        subgraph "Core & AI Services"
            CBS[Core Business Logic Service]
            RPS[Resume Parsing Service]
            AIMS[AI Matching Service]
        end

        subgraph "Data & Integrations"
            MQ[Event Bus / Message Queue]
            RDB((Relational Database AWS RDS/PostgreSQL))
            DS[Document/Object Storage AWS S3]
        end
    end

    %% External Systems (represented as standard rectangles for maximum compatibility)
    JB[Job Boards]
    HR[HR / ERP Systems]
    AP[Assessment Platforms]

    %% Relationships between components (Labels removed for maximum compatibility)
    FE --> API
    API --> CBS
    API --> RPS
    RPS --> API 

    CBS --> RDB
    RPS --> DS
    RPS --> MQ

    CBS --> MQ
    AIMS --> MQ
    AIMS --> RDB
    AIMS --> CBS

    %% Integrations with External Systems
    MQ <--> HR
    MQ <--> AP
    MQ <--> JB
```

### Explanation of Architectural Choices for an MVP

#### 1. Simplified Microservices (or "Modular Monolith" Hybrid)

* **Why:** For an MVP, starting with fewer, slightly larger services (e.g., combining User, Job, Application, Interview, Communication into a `Core Business Logic Service`) can reduce initial operational overhead and deployment complexity. The critical distinction is to *isolate the AI/heavy processing components* from day one.
    * `Core Business Logic Service`: Handles all standard CRUD operations for users, jobs, applications, interviews, communications.
    * `Resume Parsing Service`: A dedicated service for this compute-intensive, asynchronous task.
    * `AI Matching Service`: A dedicated service for matching logic, which might involve complex algorithms and scale independently.
* **Pros (for MVP):** Faster initial development, less operational complexity than a full-blown microservices architecture, still allows for independent scaling and technology choices for critical AI parts. Easier to maintain data consistency initially.
* **Cons:** If not designed modularly, can become a "distributed monolith" later, making future decomposition harder.

#### 2. Cloud-Native Deployment (e.g., AWS for Barcelona/EU focus)

* **Why:** Leverage fully managed services to minimize DevOps burden for an MVP team. Given Barcelona, using an AWS EU region (e.g., Ireland, Frankfurt) is crucial for GDPR compliance and data residency.
    * **Compute:** AWS Lambda (for event-driven functions like Resume Parsing triggering), AWS Fargate/ECS (for stateless API services), or even a single EC2 instance for the combined `Core Business Logic Service` initially.
    * **Database (AWS RDS for PostgreSQL):** Robust, scalable, managed relational database. It directly supports your detailed data model for all core entities.
    * **Object Storage (AWS S3):** For storing raw resumes, documents, and as a foundation for future data lake needs. Extremely cost-effective.
    * **Message Queue (AWS SQS/SNS):** For asynchronous communication between services and external integrations. This is vital for AI tasks.
* **Pros (for MVP):** Dramatically reduces operational costs and effort, allows rapid prototyping and deployment, provides inherent scalability and high availability from day one. GDPR compliance via EU regions.
* **Cons:** Potential vendor lock-in as you utilize more specialized services. Cloud costs can grow rapidly if not monitored and optimized.

#### 3. API Gateway (e.g., AWS API Gateway)

* **Why:** Essential for an MVP. It centralizes all incoming API requests.
    * **Simplified Access:** Provides a single, stable entry point for your frontend and future external integrations.
    * **Security (Authentication/Authorization):** Handles crucial security aspects at the edge, protecting your backend services.
    * **Scalability & Throttling:** Manages API traffic, preventing overload.
* **Pros (for MVP):** Lowers frontend development complexity, provides crucial security and traffic management out-of-the-box.
* **Cons:** Adds a small layer of latency.

#### 4. Asynchronous Communication (Event Bus / Message Queue - e.g., AWS SQS/SNS)

* **Why:** This is perhaps the *most critical* architectural choice for an AI-powered MVP.
    * **Decoupling AI from Core:** When a user uploads a resume, the `Core Business Logic Service` can immediately respond, while the heavy `Resume Parsing Service` works in the background by picking up a message from the queue. This keeps the user interface responsive.
    * **Resilience:** If the parsing service is temporarily down, messages wait in the queue.
    * **Integration Backbone:** Ideal for loosely coupled integrations with external systems like HRIS or Job Boards, where real-time synchronization isn't always strictly required for an MVP.
* **Pros (for MVP):** High responsiveness, improved fault tolerance, easier integration with external systems, allows for future scaling of processing.
* **Cons:** Increases complexity in debugging asynchronous flows; requires careful error handling (e.g., Dead-Letter Queues).

#### 5. Strategic Data Storage (MVP Focused)

* **Why:** Start with the minimum necessary to support core features.
    * **Relational Database (e.g., PostgreSQL on AWS RDS):** This will be the primary database for almost all structured data (`User`, `JobPosting`, `Application`, `Interview`, `CommunicationLog`). It's robust, well-understood, and supports complex queries for basic analytics.
    * **Document/Object Storage (e.g., AWS S3):** Indispensable for storing raw resumes and other unstructured files. Also serves as a cheap and scalable base for a future "Data Lake" if advanced analytics become a priority beyond MVP.
    * **Delayed/Phased Specialized Databases:** While a Graph Database (for Skill Graph) and a dedicated Data Lake/Warehouse (for advanced predictive analytics) are excellent for future phases, for an MVP, you might start with simpler implementations:
        * **Skill Graph:** Initially, the skill data might reside within the main relational database or be a simpler in-memory graph.
        * **Predictive Analytics/Data Lake:** MVP analytics could be derived directly from the relational database or simple CSV exports to S3, deferring a full Data Lake/Warehouse (like Redshift) until data volume and analytical needs justify it.

* **Pros (for MVP):** Minimizes initial database management complexity, optimizes costs, allows specialized databases to be introduced only when truly needed.
* **Cons:** Might face performance limitations if specialized data needs grow rapidly before dedicated solutions are implemented.

This architectural strategy for your MVP allows you to build a powerful core ATS with AI capabilities quickly and efficiently, while laying a robust foundation for FutureHire AI to grow and scale.

Yes, you are absolutely right! While I focused on the architectural components, I didn't explicitly recommend the programming languages or frameworks. This is a critical decision for an MVP, directly impacting development velocity, team capabilities, and the overall efficiency of building and maintaining the system.

Given your context (MVP, medium to large IT business, AI-powered ATS, Barcelona location implying a modern tech talent pool and GDPR considerations), here are my recommendations for programming languages and frameworks:

---

### Programming Language & Framework Recommendations

My core recommendation for FutureHire AI, especially for an MVP, leverages the strengths of **Python** for its AI capabilities and **modern JavaScript frameworks** for the user interface, combined with robust backend choices.

#### 1. Frontend (User Interface - SPA/PWA)

* **Recommendation:** **React** or **Vue.js**
* **Why these choices:**
    * These are the two dominant modern JavaScript frameworks for building **Single Page Applications (SPAs)** or **Progressive Web Apps (PWAs)**. They provide a component-based architecture, which accelerates development, promotes code reusability, and facilitates a rich, interactive user experience essential for a compelling candidate portal and recruiter dashboard.
    * Both have **massive communities, extensive ecosystems** (libraries, tools), and strong job markets globally, including in tech hubs like Barcelona.
* **Pros (for MVP):**
    * **Rapid Development:** Component reusability and mature ecosystems speed up UI development.
    * **Excellent User Experience:** Enable dynamic, responsive interfaces without full page reloads.
    * **Strong Talent Pool:** Easy to find developers proficient in these technologies.
    * **Rich Tooling:** Mature development tools (e.g., CLI, debugging extensions).
* **Cons:**
    * Requires separate API development on the backend.
    * Slightly higher initial learning curve compared to traditional server-rendered approaches, but well worth it for a modern SaaS product.
* **Recommendation for your MVP:** If your team has existing expertise in either, go with that. If starting fresh, **Vue.js** is often cited for its slightly gentler learning curve and excellent documentation, which can be beneficial for a smaller MVP team. **React** offers the largest ecosystem and market share.

#### 2. Backend (Core Business Logic Services)

* **Recommendation:** **Python** with **FastAPI** (or Django), or **Node.js** with **Express.js**
* **Why these choices:**
    * **Python (FastAPI/Django):**
        * **FastAPI:** Known for its extremely high performance, modern asynchronous support (`async/await`), automatic interactive API documentation (Swagger/OpenAPI), and strong type hints. It's excellent for building lean, high-performing microservices quickly. Its Python foundation makes it integrate seamlessly with your AI/ML services.
        * **Django:** A "batteries-included" framework with a powerful ORM, admin panel, and robust security features. While potentially heavier for tiny microservices, it can significantly speed up MVP development by providing many common functionalities out-of-the-box (e.g., user management, database migrations).
    * **Node.js (Express.js):** Allows for a full JavaScript stack end-to-end (frontend to backend), which can streamline team knowledge if you're using React/Vue.js. Express.js is a lightweight, flexible framework ideal for building RESTful APIs. It's excellent for I/O-bound tasks.
* **Pros (for MVP):**
    * **Rapid API Development:** All options offer excellent libraries and tooling for quick API creation.
    * **Concurrency Handling:** FastAPI (async) and Node.js (non-blocking I/O) are well-suited for handling many concurrent requests efficiently.
    * **Developer Productivity:** High-level abstractions and good ecosystems boost productivity.
* **Cons:**
    * Python can be slower for CPU-bound tasks than compiled languages like Java or Go, but this is often mitigated by offloading heavy lifting to specialized AI services.
    * Node.js's single-threaded nature requires careful handling of CPU-bound tasks (e.g., using worker threads).
* **Recommendation for your MVP:** Given the heavy AI component, **Python with FastAPI** is an extremely compelling choice. It offers a modern, high-performance API layer that directly complements your AI services, maximizing code reuse for models and data structures. If your team leans towards JavaScript and is comfortable with its ecosystem, Node.js is also a strong contender.

#### 3. Backend (AI/Processing Services - Resume Parsing, AI Matching, Predictive Analytics, Bias Detection)

* **Recommendation:** **Python**
* **Why this choice:**
    * **Industry Standard for AI/ML:** Python is the undisputed leader in Artificial Intelligence and Machine Learning. It boasts an unparalleled ecosystem of libraries (TensorFlow, PyTorch, Scikit-learn, spaCy, NLTK, Hugging Face Transformers, Pandas, NumPy), tools, and a massive, active community.
    * **Rapid Prototyping & Experimentation:** Its dynamic nature and rich libraries allow data scientists and ML engineers to quickly experiment with models, process data, and iterate on algorithms.
    * **Talent Pool:** The vast majority of AI/ML engineers are proficient in Python, making hiring and knowledge sharing straightforward.
* **Pros (for MVP):**
    * **Best-in-class for AI/ML:** Access to the latest research, pre-trained models, and development tools.
    * **Accelerated Model Development:** Speeds up the most innovative and differentiating features of FutureHire AI.
    * **Rich Data Handling:** Excellent libraries for data manipulation and analysis.
* **Cons:**
    * Can have higher memory consumption compared to compiled languages.
    * Deployment for production AI models requires careful containerization (e.g., Docker) and potentially specialized serving frameworks (e.g., FastAPI, Flask, or TensorFlow Serving).

#### 4. Database Interaction (ORM/ODM)

* **Recommendation:** Use a reputable Object-Relational Mapper (ORM) or Object-Document Mapper (ODM) appropriate for your chosen backend language.
    * For Python: **SQLAlchemy** (highly flexible and powerful) or **Django ORM** (if using Django).
    * For Node.js: **TypeORM** or **Sequelize**.
* **Why:** ORMs/ODMs abstract away raw SQL/database commands, allowing developers to interact with the database using their preferred programming language objects. This significantly reduces development time, boilerplate code, and potential SQL injection vulnerabilities, which is crucial for an MVP.

---

By combining these choices, FutureHire AI can rapidly build its MVP, leverage the strengths of each technology for its specific purpose, and ensure a strong foundation for future growth and scaling, all while attracting skilled talent from the vibrant tech community in Barcelona.

## C4 Diagram of Core and AI Services
```
@startuml c4_container
!include https://raw.githubusercontent.com/plantuml-stdlib/C4-PlantUML/master/C4_Container.puml

' Standard layout for C4 diagrams
LAYOUT_WITH_LEGEND()

' Define People (Actors)
Person(recruiter, "Recruiter", "Manages hiring processes, reviews candidates within the ATS.")
Person(hiring_manager, "Hiring Manager", "Evaluates candidates, provides feedback on applications.")
Person(candidate, "Candidate", "Applies for jobs and tracks application status via the portal.")

' Define External Systems (Systems outside our control)
System_Ext(job_boards, "Job Boards", "External platforms like LinkedIn, Indeed, etc., for job advertising and application submission.")
System_Ext(hr_erp, "HR / ERP Systems", "Company's existing HR/Enterprise Resource Planning systems for employee data.")
System_Ext(assessment_platforms, "Assessment Platforms", "Third-party tools for skills assessments and candidate evaluations.")

' Define the System Boundary for FutureHire AI
Boundary(futurehire_system, "FutureHire AI System") {
    ' User-facing Containers
    Container(frontend, "Frontend", "SPA/PWA (React/Vue.js)", "Provides web-based user interfaces for Recruiters, Hiring Managers, and Candidates.")
    Container(api_gateway, "API Gateway", "AWS API Gateway", "Routes API requests to backend services, handles authentication and authorization.")

    ' Core & AI Services Containers (The focus of this diagram)
    Container(core_svc, "Core Business Logic Service", "Python (FastAPI/Django)", "Manages users, job postings, applications, interviews, and communications. Orchestrates primary recruitment workflows.")
    Container(resume_parsing_svc, "Resume Parsing Service", "Python (ML Frameworks)", "Asynchronously processes raw resumes, extracting and structuring candidate data using AI/ML models.")
    Container(ai_matching_svc, "AI Matching Service", "Python (ML Frameworks)", "Asynchronously matches candidates to job requirements, generates matching scores, and identifies best fits using AI algorithms.")

    ' Data & Integration Containers
    Container(message_queue, "Event Bus / Message Queue", "AWS SQS/SNS", "Facilitates asynchronous communication between internal services and for integrations with external systems.")
    ContainerDb(rel_db, "Relational Database", "AWS RDS (PostgreSQL)", "Stores all structured operational data: users, jobs, applications, interviews, and communication logs.")
    ContainerDb(doc_storage, "Document/Object Storage", "AWS S3", "Stores raw, unstructured documents like original resumes and other attachments.")
}

' Define Relationships between Containers and People/Systems

' User Interactions
Rel(recruiter, frontend, "Uses", "HTTPS")
Rel(hiring_manager, frontend, "Uses", "HTTPS")
Rel(candidate, frontend, "Uses", "HTTPS")

' Frontend to API Gateway
Rel(frontend, api_gateway, "Makes API calls to", "REST/GraphQL over HTTPS")

' API Gateway to Core & AI Services (Direct routing for user-initiated actions)
Rel(api_gateway, core_svc, "Routes requests to", "REST over HTTPS")
Rel(api_gateway, resume_parsing_svc, "Routes direct resume uploads to", "REST over HTTPS")

' Core & AI Services Interactions with Data Stores
Rel(core_svc, rel_db, "Reads from and writes to", "JDBC/SQL")
Rel(ai_matching_svc, rel_db, "Queries candidate/job data from", "JDBC/SQL")
Rel(resume_parsing_svc, doc_storage, "Reads raw resumes from", "AWS S3 API")

' Asynchronous Processing Workflow (via Message Queue)
Rel(core_svc, message_queue, "Publishes 'New Candidate/Job' events to", "AWS SNS")
Rel(resume_parsing_svc, message_queue, "Publishes 'Parsed Data' events to", "AWS SNS")
Rel(ai_matching_svc, message_queue, "Subscribes to 'Candidate/Job' events from", "AWS SQS")
Rel(ai_matching_svc, core_svc, "Updates application/candidate scores in", "REST over HTTPS") ' Updates core data back

' Integrations with External Systems (often via Message Queue for asynchronous sync)
Rel(message_queue, hr_erp, "Exchanges data with", "Async API/Message Exchange")
Rel(message_queue, assessment_platforms, "Exchanges data with", "Async API/Message Exchange")
Rel(message_queue, job_boards, "Ingests applications from", "Async API/Message Exchange")

@enduml
```

```mermaid
graph TD
    %% Define People (Actors)
    recruiter["Recruiter"] -->|"Manages hiring processes, reviews candidates within the ATS."| futurehire_system
    hiring_manager["Hiring Manager"] -->|"Evaluates candidates, provides feedback on applications."| futurehire_system
    candidate["Candidate"] -->|"Applies for jobs and tracks application status via the portal."| futurehire_system

    %% Define External Systems
    job_boards["Job Boards"] -->|"External platforms like LinkedIn, Indeed, etc., for job advertising and application submission."| futurehire_system
    hr_erp["HR / ERP Systems"] -->|"Company's existing HR/Enterprise Resource Planning systems for employee data."| futurehire_system
    assessment_platforms["Assessment Platforms"] -->|"Third-party tools for skills assessments and candidate evaluations."| futurehire_system

    %% Define the System Boundary for FutureHire AI
    subgraph futurehire_system ["FutureHire AI System"]
        frontend["Frontend (SPA/PWA - React/Vue.js)"] -->|"Provides web-based user interfaces for Recruiters, Hiring Managers, and Candidates."| api_gateway
        api_gateway["API Gateway (AWS API Gateway)"] -->|"Routes API requests to backend services, handles authentication and authorization."| core_svc

        subgraph "Core & AI Services"
            core_svc["Core Business Logic Service (Python - FastAPI/Django)"] -->|"Manages users, job postings, applications, interviews, and communications."| rel_db
            resume_parsing_svc["Resume Parsing Service (Python - ML Frameworks)"] -->|"Processes raw resumes, extracting and structuring candidate data using AI/ML models."| doc_storage
            ai_matching_svc["AI Matching Service (Python - ML Frameworks)"] -->|"Matches candidates to job requirements, generates matching scores, and identifies best fits."| rel_db
        end

        subgraph "Data & Integration Containers"
            message_queue["Event Bus / Message Queue (AWS SQS/SNS)"] -->|"Facilitates asynchronous communication between internal services and external systems."| hr_erp
            rel_db["Relational Database (AWS RDS - PostgreSQL)"] -->|"Stores all structured operational data: users, jobs, applications, interviews, and communication logs."| core_svc
            doc_storage["Document/Object Storage (AWS S3)"] -->|"Stores raw, unstructured documents like original resumes and other attachments."| resume_parsing_svc
        end
    end

    %% Relationships between Containers and People/Systems
    frontend -->|"Makes API calls to"| api_gateway
    api_gateway -->|"Routes requests to"| core_svc
    api_gateway -->|"Routes direct resume uploads to"| resume_parsing_svc
    core_svc -->|"Publishes 'New Candidate/Job' events to"| message_queue
    resume_parsing_svc -->|"Publishes 'Parsed Data' events to"| message_queue
    ai_matching_svc -->|"Subscribes to 'Candidate/Job' events from"| message_queue
    ai_matching_svc -->|"Updates application/candidate scores in"| core_svc
    message_queue -->|"Exchanges data with"| hr_erp
    message_queue -->|"Exchanges data with"| assessment_platforms
    message_queue -->|"Ingests applications from"| job_boards
```