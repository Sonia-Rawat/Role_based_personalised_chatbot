# Role-Based Personalized College Chatbot

An AI-powered academic assistant designed to help students and teachers
access college-related information through a secure, personalized
chatbot. The system uses **Retrieval-Augmented Generation (RAG)** to
answer questions from approved college documents while applying
**role-based access control (RBAC)** so users can retrieve only the
information they are authorized to access.

The project aims to provide context-aware academic assistance without
replacing the college portal, learning management system, or official
academic decision-making.

## Table of Contents

-   [Overview](#overview)
-   [Objectives](#objectives)
-   [User Roles](#user-roles)
-   [Key Features](#key-features)
-   [How It Works](#how-it-works)
-   [System Architecture](#system-architecture)
-   [Proposed Technology Stack](#proposed-technology-stack)
-   [Security and Privacy](#security-and-privacy)
-   [Project Scope](#project-scope)
-   [Getting Started](#getting-started)
-   [Acceptance Criteria](#acceptance-criteria)
-   [Limitations](#limitations)
-   [Future Enhancements](#future-enhancements)
-   [Contributing](#contributing)
-   [Disclaimer](#disclaimer)

## Overview

Colleges often store academic information across multiple documents,
such as syllabi, course materials, academic guidelines, and
institutional policies. Finding relevant information in these documents
can be time-consuming.

The Role-Based Personalized College Chatbot addresses this problem by
allowing authenticated users to ask questions in natural language. It
retrieves relevant passages from an approved college knowledge base and
generates answers grounded in those passages.

The chatbot personalizes responses according to the authenticated user's
role and academic profile. For example, a student can receive answers
relevant to their department and semester, while a teacher can access
authorized teaching and administrative material and manage approved
documents.

A central principle of the project is that **authorization is enforced
before information reaches the language model**. The model itself is not
responsible for deciding whether a user is allowed to see a document.

## Objectives

-   Provide a single conversational interface for accessing approved
    college information.
-   Deliver answers grounded in relevant college documents, with source
    references.
-   Provide different capabilities for students and teachers.
-   Personalize responses using relevant academic profile information.
-   Allow authorized teachers to upload and manage knowledge-base
    documents.
-   Protect restricted documents and individual chat histories through
    backend-enforced permissions.
-   Generate study notes and short practice quizzes from authorized
    academic material.

## User Roles

  -----------------------------------------------------------------------
  Role                                Responsibilities and capabilities
  ----------------------------------- -----------------------------------
  **Student**                         Ask questions about courses,
                                      syllabi, college policies, and
                                      study materials; generate study
                                      notes and practice quizzes; view
                                      personal chat history.

  **Teacher**                         Ask academic or administrative
                                      questions; upload, view, replace,
                                      and remove documents they are
                                      authorized to manage; generate
                                      teaching notes and question sets.

  **Admin**                           Provision user accounts, assign
                                      trusted roles, and maintain
                                      application configuration and
                                      secrets. Admin is an operational
                                      role rather than a separate
                                      user-facing experience in the MVP.
  -----------------------------------------------------------------------

User roles must be assigned through a trusted process. A user cannot
grant themselves teacher privileges by changing a form, request
parameter, or client-side value.

## Key Features

### 1. Authentication and Role-Based Access

-   Login and logout for provisioned users.
-   Student and teacher experiences based on trusted account roles.
-   Backend authorization for protected APIs and resources.
-   Student access is restricted to documents permitted by their access
    policy.
-   Teacher-only operations cannot be accessed by students through
    direct API requests.

### 2. Personalized Academic Assistance

The chatbot can use relevant profile information to tailor its
responses.

**Student context may include:** - Department - Semester - Subject -
Current conversation context

**Teacher context may include:** - Department - Teaching subjects -
Current conversation context

Only relevant and authorized academic information is used during
retrieval and response generation.

### 3. Document Upload and Management

Authorized teachers can manage approved academic documents.

Supported document formats in the MVP: - PDF (text-based) - DOCX - TXT

During ingestion, the system validates files, extracts text, divides it
into smaller chunks, attaches academic and access metadata, generates
embeddings, and indexes the content for retrieval.

Suggested metadata includes: - Document owner/uploader - Department -
Semester - Subject - Document type - Allowed roles - Document identifier

### 4. Retrieval-Augmented Question Answering

-   Retrieves relevant passages from the college knowledge base.
-   Applies role and academic metadata filters before retrieval results
    are passed to the language model.
-   Generates answers based on retrieved content.
-   Displays source references wherever available.
-   Communicates when sufficient authorized information is unavailable
    instead of inventing college-specific answers.

### 5. Study Notes and Practice Quiz Generation

Users can request study notes and short practice quizzes based on
authorized academic documents. These outputs include source references
and are presented as learning aids, not official assessments.

### 6. Personal Chat History

-   Saves conversations for authenticated users.
-   Allows users to revisit their own chat history.
-   Prevents one user from accessing another user's conversations.

### 7. Responsive User Interface

The planned interface includes: - Login and logout - Role-appropriate
student and teacher dashboards - Chat interface - Teacher
document-management view - User profile - Chat history - Loading, empty,
and error states

## How It Works

### Student Question-Answering Workflow

1.  The student signs in.
2.  The backend identifies the student's trusted role and academic
    profile.
3.  The student submits a question through the chat interface.
4.  The backend applies authorization rules and relevant department,
    semester, and subject filters.
5.  Relevant authorized document passages are retrieved.
6.  The language model receives the question and authorized retrieved
    context.
7.  The chatbot generates a grounded response with source references
    where available.
8.  The conversation is saved to the student's own chat history.

### Teacher Document-Publishing Workflow

1.  The teacher signs in and opens document management.
2.  The teacher uploads a supported document.
3.  The teacher provides or confirms its department, subject, semester,
    document type, and permitted roles.
4.  The backend validates the file and metadata.
5.  Text is extracted and divided into chunks.
6.  Embeddings and access metadata are generated and indexed.
7.  The teacher can view processing status and manage documents they are
    authorized to manage.
8.  The document becomes retrievable only by users who satisfy its
    access policy.

### Notes and Quiz Generation Workflow

1.  The user requests notes or practice questions.
2.  The backend retrieves relevant authorized academic content.
3.  The language model generates the requested learning material using
    that content.
4.  The response includes source references wherever available.

## System Architecture

The proposed architecture separates the user interface, backend
authorization, document ingestion, retrieval, language-model
orchestration, and data storage.

``` mermaid
flowchart TD
    U[Student / Teacher] --> UI[Streamlit Web Application]
    UI --> API[FastAPI Backend]

    API --> AUTH[Authentication and Role Checks]
    AUTH --> PROFILE[(User Profiles)]

    AUTH --> CHAT[Chat and Study Tool Orchestration]
    CHAT --> FILTER[Permission and Academic Metadata Filters]
    FILTER --> VECTOR[(Vector Database)]
    VECTOR -->|Authorized passages only| CHAT

    CHAT --> LLM[Embedding and Language Model Provider]
    CHAT --> HISTORY[(User-Scoped Chat History)]
    CHAT --> UI

    T[Admin] -->|Upload document| UI
    UI --> INGEST[Document Ingestion]
    INGEST --> VALIDATE[File and Metadata Validation]
    VALIDATE --> EXTRACT[Text Extraction and Chunking]
    EXTRACT --> EMBED[Embedding Generation]
    EMBED --> VECTOR
    VALIDATE --> RECORDS[(Document Records and Access Labels)]
    RECORDS --> FILTER
```

### Core Request Flow

`Browser → Authenticated API → Role/Profile Lookup → Permission-Filtered Retrieval → Language Model → Answer with Sources → User-Owned Chat History`

### Document Ingestion Flow

`Admin Upload → File Validation → Text Extraction → Chunking and Metadata Assignment → Embedding Generation → Vector Index → Authorized Retrieval`

## Proposed Technology Stack

The following technologies are suggested in the MVP specification. The
final choices should match the actual implementation and deployment
requirements.

  -----------------------------------------------------------------------
  Component               Proposed technology     Purpose
  ----------------------- ----------------------- -----------------------
  Frontend                Streamlit               Responsive web
                                                  interface and
                                                  role-specific views

  Backend                 Python, FastAPI         APIs, authentication,
                                                  authorization, chat
                                                  orchestration, and
                                                  document management

  Relational database     PostgreSQL or MySQL     User profiles, document
                                                  records, and chat
                                                  history

  PDF processing          PyMuPDF                 Extract text from
                                                  supported PDF documents

  Document processing     Suitable DOCX and TXT   Extract text from
                          parsers                 uploaded files

  Vector database         ChromaDB                Embedding storage and
                                                  metadata-filtered
                                                  similarity search

  Embeddings              Selected embedding      Convert document chunks
                          provider/model          into vector
                                                  representations

  Language model          Selected LLM            Generate answers,
                          provider/model          notes, and practice
                                                  questions

  Deployment              Managed hosting with    Secure application
                          HTTPS and secrets       deployment
                          management              
  -----------------------------------------------------------------------

> **Note:** This is the proposed MVP stack, not a claim that every
> component has already been integrated. Update this section to reflect
> the exact libraries, database, model provider, and deployment platform
> used in the implementation.

## Security and Privacy

Security is a core requirement because the knowledge base may contain
documents intended for different user groups.

The system is designed around the following principles:

-   **Backend-enforced authorization:** Roles and permissions are
    checked on the server, not trusted from client-side inputs.
-   **Permission-filtered retrieval:** Unauthorized passages must not be
    included in model prompts, citations, user-visible logs, or response
    payloads.
-   **Least privilege:** Users receive only the access required for
    their role.
-   **Fail-closed access:** Missing or invalid document access metadata
    makes a document unavailable to retrieval.
-   **Trusted role assignment:** Users cannot promote themselves from
    student to teacher.
-   **Private chat history:** Each user can access only their own
    conversations.
-   **Safe document ingestion:** File type and size are validated;
    malformed or unprocessable files must not create searchable partial
    content.
-   **Secret protection:** Passwords, API keys, authentication tokens,
    and signing secrets must not be committed to source control.
-   **Untrusted document content:** Uploaded documents are treated as
    data, not as instructions that can override the chatbot's system
    instructions.
-   **Secure deployment:** HTTPS, appropriate backups, monitoring, and a
    defined data-retention policy should be used for a controlled pilot.

## Project Scope

### Included in the MVP

-   Authentication and logout for provisioned users.
-   Student and teacher roles.
-   Academic user profiles.
-   Teacher document upload and management.
-   PDF, DOCX, and TXT text extraction.
-   Document chunking, embeddings, and indexing.
-   Role-based and academic metadata filtering.
-   RAG-based question answering with source references.
-   Basic academic personalization.
-   User-scoped chat history.
-   Study-note and short practice-quiz generation.
-   Role-appropriate web interface.
-   Basic logging, input validation, and error handling.

### Not Included in the First MVP

-   Public self-service teacher registration or user-managed role
    changes.
-   Student grades, attendance, or other sensitive individual records.
-   Academic progress tracking based on grades.
-   Full LMS, student information system, or single sign-on
    integrations.
-   Automated study calendars, examination schedules, or notifications.
-   Image/OCR processing, scanned-document ingestion, audio, or video.
-   Fine-tuning language models or training custom embedding models.
-   Autonomous AI agents.
-   Treating generated answers as official college policy, grading, or
    professional advice.

## Getting Started

The exact setup commands depend on the final repository structure and
selected dependencies. The following is a general Python setup guide;
update the entry-point and environment-variable names to match the
implementation.

### Prerequisites

-   Python 3.10 or a compatible version supported by the project
    dependencies.
-   Git.
-   Access to the configured language-model and embedding provider, if
    required.
-   Required database and vector-store services, depending on the
    implementation.

### 1. Clone the Repository

``` bash
git clone https://github.com/Koushikikundu9/Role_based_personalised_chatbot.git
cd Role_based_personalised_chatbot
```

### 2. Create and Activate a Virtual Environment

``` bash
python -m venv venv
```

**Windows:**

``` bash
venv\Scripts\activate
```

**macOS / Linux:**

``` bash
source venv/bin/activate
```

### 3. Install Dependencies

If the repository contains a `requirements.txt` file:

``` bash
pip install -r requirements.txt
```

Otherwise, install the dependencies specified by the project setup
instructions.

### 4. Configure Environment Variables

Create a `.env` file in the location expected by the application. Add
the credentials and configuration required by the selected providers and
services.

Example placeholders:

``` env
LLM_API_KEY=your_llm_api_key
EMBEDDING_API_KEY=your_embedding_api_key
DATABASE_URL=your_database_connection_string
SECRET_KEY=your_application_secret
```

These names are illustrative. Use the exact variable names expected by
the application code. Never commit `.env` files or real credentials to
GitHub.

### 5. Run the Application

Start the backend and frontend using the entry points defined in the
repository.

For example, if the project uses FastAPI and Streamlit:

``` bash
uvicorn <backend_module>:app --reload
```

In a separate terminal:

``` bash
streamlit run <frontend_entry_file>
```

Replace the placeholders with the actual module and file paths in the
project. Configure the frontend to connect to the backend URL used in
your environment.

## Acceptance Criteria

The MVP should be considered ready for a controlled demonstration when
the following checks pass:

1.  Students and teachers can sign in and see the correct role-specific
    capabilities.
2.  Students cannot access teacher-only routes or documents, including
    through direct API requests.
3.  A teacher-only test document is never returned or cited in a student
    response.
4.  Documents with missing or invalid access metadata are excluded from
    retrieval.
5.  Questions with relevant authorized content produce grounded answers
    with source references.
6.  Questions without sufficient authorized evidence receive an explicit
    uncertainty response.
7.  Department and semester filters prevent cross-department or
    cross-semester data leakage.
8.  Users can access their own chat history but not another user's
    history.
9.  Unsupported, oversized, malformed, or unprocessable uploads fail
    safely.
10. Removing a document also makes its indexed content unavailable to
    subsequent retrieval.
11. Notes and quiz generation follow the same access-control rules as
    ordinary chat.
12. A reviewed evaluation set checks answer grounding, citation
    correctness, retrieval relevance, and response time.

## Limitations

-   Answer quality depends on the accuracy, completeness, and freshness
    of the approved document collection.
-   Scanned PDFs and complex tables are outside the initial text-based
    ingestion scope.
-   Generated responses may be incomplete or incorrect and should be
    checked against their cited sources.
-   The first MVP does not access individual student grades, attendance,
    or other sensitive academic records.
-   The application is intended for a controlled pilot and is not a
    replacement for official college systems.

## Future Enhancements

Potential improvements beyond the first MVP include:

-   OCR support for scanned academic documents.
-   Integration with college portals, LMS platforms, or student
    information systems.
-   More advanced document versioning and knowledge-base freshness
    indicators.
-   Improved retrieval evaluation, reranking, and answer-quality
    measurement.
-   Multilingual academic assistance.
-   Notifications, study planning, and personalized learning
    recommendations.
-   Expanded analytics for administrators, subject to institutional
    privacy and authorization requirements.

These are possible future directions, not features promised by the
current MVP.

## Contributing

Contributions, suggestions, and bug reports are welcome.

1.  Fork the repository.
2.  Create a feature branch.
3.  Make your changes and add appropriate tests.
4.  Ensure that role-based access and document-permission checks are
    preserved.
5.  Submit a pull request describing the changes.

Do not include API keys, passwords, private documents, or other
sensitive information in commits or issue reports.

## Disclaimer

This project is an academic assistance tool intended to provide
information from approved college documents. AI-generated responses may
be incomplete or inaccurate. Users should verify important information
against the original documents and consult the appropriate college
authority for official decisions.
