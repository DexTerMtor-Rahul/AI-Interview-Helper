# AI Interview Helper - System Architecture

## 🏗️ 1. Core Tech Stack Architecture (Implementation View)

> **Purpose**: Shows the actual technologies and how they connect for implementation

```mermaid
graph TB
    subgraph "Frontend Layer - Electron + React"
        subgraph "Main Application"
            REACT_APP[⚛️ React Application<br/>• TypeScript + TailwindCSS<br/>• Component-based UI<br/>• Real-time State Management]

            ELECTRON_MAIN[⚡ Electron Main Process<br/>• Desktop Integration<br/>• System Access<br/>• Window Management]
        end

        subgraph "Transparent Overlay"
            OVERLAY_WINDOW[👻 Transparent Overlay<br/>• Invisible UI Layer<br/>• Always on Top<br/>• Click-through Support]

            TESSERACT_JS[👁️ Tesseract.js OCR<br/>• Screen Text Recognition<br/>• Real-time Processing<br/>• Browser-based OCR]
        end

        subgraph "Desktop Services"
            AUDIO_CAPTURE[🎤 Audio Capture Service<br/>• Desktop Audio Recording<br/>• Real-time Streaming<br/>• Device Management]

            SCREEN_CAPTURE[🖥️ Screen Capture<br/>• Window Detection<br/>• Content Analysis<br/>• Multi-monitor Support]

            HOTKEY_MGR[⌨️ Global Hotkeys<br/>• System-wide Shortcuts<br/>• Quick Controls<br/>• Emergency Hide]
        end
    end

    subgraph "Backend Layer - FastAPI"
        subgraph "API Gateway"
            FASTAPI[🚀 FastAPI Server<br/>• RESTful APIs<br/>• Auto Documentation<br/>• Type Validation]

            WEBSOCKET[🔄 WebSocket Server<br/>• Real-time Communication<br/>• Bi-directional Updates<br/>• Low Latency]
        end

        subgraph "Speech Processing"
            WHISPER[🎯 Whisper STT<br/>• OpenAI Whisper<br/>• High Accuracy<br/>• Multi-language Support]

            DEEPGRAM[📡 Deepgram API<br/>• Real-time Transcription<br/>• Low Latency<br/>• Streaming Support]

            AUDIO_PROCESSOR[🎚️ Audio Processing<br/>• Voice Activity Detection<br/>• Noise Reduction<br/>• Stream Management]
        end

        subgraph "AI Intelligence"
            OPENAI_GPT[🧠 OpenAI GPT-4<br/>• Context Understanding<br/>• Answer Generation<br/>• Code Analysis]

            CLAUDE[🤖 Anthropic Claude<br/>• Alternative LLM<br/>• Safety Focused<br/>• Long Context]

            LLAMA_LOCAL[🦙 Local Llama via Ollama<br/>• Privacy-first Option<br/>• Offline Capability<br/>• Custom Fine-tuning]
        end

        subgraph "Document Processing"
            RESUME_PARSER[📄 Resume Parser<br/>• PyMuPDF + pdfplumber<br/>• Skill Extraction<br/>• Format Support]

            SPACY_NLP[🔤 spaCy NLP<br/>• Named Entity Recognition<br/>• Text Analysis<br/>• Skill Matching]

            JD_ANALYZER[💼 Job Description Analyzer<br/>• Requirement Extraction<br/>• Skill Gap Analysis<br/>• Context Building]
        end
    end

    subgraph "Data Storage Layer"
        subgraph "Primary Database"
            POSTGRESQL[🐘 PostgreSQL<br/>• Interview Sessions<br/>• User Profiles<br/>• Performance Data<br/>• ACID Compliance]
        end

        subgraph "Cache & Session"
            REDIS[⚡ Redis Cache<br/>• Session Management<br/>• Real-time Data<br/>• Quick Access Storage]
        end

        subgraph "File Storage"
            LOCAL_FILES[💾 Local File System<br/>• Resume Documents<br/>• Audio Recordings<br/>• Generated Reports]
        end
    end

    subgraph "Authentication & Security"
        JWT_AUTH[🔐 JWT Authentication<br/>• Stateless Tokens<br/>• Secure Sessions<br/>• OAuth2 Support]

        ENCRYPTION[🔒 Data Encryption<br/>• AES-256 Encryption<br/>• Secure Storage<br/>• Privacy Protection]
    end

    %% Frontend Connections
    REACT_APP --> ELECTRON_MAIN
    ELECTRON_MAIN --> OVERLAY_WINDOW
    OVERLAY_WINDOW --> TESSERACT_JS
    ELECTRON_MAIN --> AUDIO_CAPTURE
    ELECTRON_MAIN --> SCREEN_CAPTURE
    REACT_APP --> HOTKEY_MGR

    %% Frontend to Backend
    REACT_APP --> FASTAPI
    AUDIO_CAPTURE --> WEBSOCKET
    SCREEN_CAPTURE --> FASTAPI
    TESSERACT_JS --> FASTAPI

    %% Backend Processing Flow
    FASTAPI --> WHISPER
    FASTAPI --> DEEPGRAM
    WEBSOCKET --> AUDIO_PROCESSOR

    FASTAPI --> OPENAI_GPT
    FASTAPI --> CLAUDE
    FASTAPI --> LLAMA_LOCAL

    FASTAPI --> RESUME_PARSER
    RESUME_PARSER --> SPACY_NLP
    SPACY_NLP --> JD_ANALYZER

    %% Data Storage Connections
    FASTAPI --> POSTGRESQL
    FASTAPI --> REDIS
    RESUME_PARSER --> LOCAL_FILES
    AUDIO_CAPTURE --> LOCAL_FILES

    %% Security Layer
    FASTAPI --> JWT_AUTH
    POSTGRESQL --> ENCRYPTION
    LOCAL_FILES --> ENCRYPTION

    %% Styling
    classDef frontend fill:#e3f2fd,stroke:#1976d2,stroke-width:3px
    classDef backend fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    classDef database fill:#e8f5e8,stroke:#388e3c,stroke-width:3px
    classDef security fill:#fff3e0,stroke:#f57c00,stroke-width:3px

    class REACT_APP,ELECTRON_MAIN,OVERLAY_WINDOW,TESSERACT_JS,AUDIO_CAPTURE,SCREEN_CAPTURE,HOTKEY_MGR frontend
    class FASTAPI,WEBSOCKET,WHISPER,DEEPGRAM,AUDIO_PROCESSOR,OPENAI_GPT,CLAUDE,LLAMA_LOCAL,RESUME_PARSER,SPACY_NLP,JD_ANALYZER backend
    class POSTGRESQL,REDIS,LOCAL_FILES database
    class JWT_AUTH,ENCRYPTION security
```

### 📋 **Architecture Guide:**

- **Section 1** (above) = **"What to build with"** - Shows actual technologies (React, FastAPI, PostgreSQL)
- **Section 2** (below) = **"How features work"** - Shows functional components and AI workflows

## 🧠 2. Functional Flow Architecture (Feature View)

> **Purpose**: Shows how features work together and data flows through the system

```mermaid
graph TB
    %% Input Sources
    subgraph "Multi-Modal Input Sources"
        MIC[🎤 Microphone Input<br/>• Candidate Voice<br/>• Interviewer Voice<br/>• Background Audio]
        SCREEN[🖥️ Screen Capture<br/>• Coding Platforms<br/>• Problem Statements<br/>• Code Editor]
        DOCS[📄 Document Input<br/>• Resume/CV<br/>• Job Description<br/>• Company Info]
        CAM[📷 Video Input<br/>• Facial Recognition<br/>• Gesture Analysis<br/>• Stress Detection]
    end

    %% Enhanced Audio Processing Pipeline
    subgraph "Advanced Audio Processing"
        CAPTURE[Audio Capture<br/>• Multi-channel Support<br/>• Quality Monitoring<br/>• Real-time Preprocessing]

        DIARIZATION[Speaker Diarization<br/>• PyAnnote Integration<br/>• Role Assignment<br/>• Voice Profiling]

        VAD[Enhanced VAD<br/>• Emotion Detection<br/>• Stress Analysis<br/>• Confidence Scoring]

        SEGMENT[Intelligent Segmentation<br/>• Context-aware Splitting<br/>• Question Detection<br/>• Response Timing]
    end

    %% Vision Processing Pipeline
    subgraph "Computer Vision Pipeline"
        OCR[OCR Engine<br/>• Tesseract.js + EasyOCR<br/>• Problem Extraction<br/>• Code Reading]

        SCREEN_AI[Screen Analysis<br/>• UI Element Detection<br/>• Platform Recognition<br/>• Content Classification]

        CODE_PARSER[Code Parser<br/>• Syntax Analysis<br/>• Pattern Recognition<br/>• Complexity Detection]
    end

    %% AI/ML Processing Hub
    subgraph "AI Intelligence Hub"
        WHISPER_STT[🎯 Whisper STT<br/>• Real-time Transcription<br/>• 99% Accuracy<br/>• Multi-language Support]

        LLM_ENGINE[🧠 LLM Engine<br/>• GPT-4 Integration<br/>• Claude Support<br/>• Local Ollama Models<br/>• Context Management]

        QUESTION_AI[Question Classifier<br/>• Technical/Behavioral<br/>• Difficulty Assessment<br/>• Topic Extraction]

        ANSWER_GEN[Answer Generator<br/>• Context-aware Responses<br/>• Code Examples<br/>• STAR Framework]

        KNOWLEDGE_BASE[📚 Knowledge Base<br/>• Technical Concepts<br/>• Algorithm Patterns<br/>• Company Database<br/>• Best Practices]
    end

    %% Context & Analysis Engine
    subgraph "Context Intelligence"
        RESUME_AI[Resume Analyzer<br/>• Skill Extraction<br/>• Experience Mapping<br/>• Gap Identification]

        JD_ANALYZER_AI[JD Analyzer<br/>• Requirement Parsing<br/>• Skill Matching<br/>• Context Building]

        CONTEXT_BUILDER[Context Builder<br/>• Dynamic Profiling<br/>• Real-time Updates<br/>• Personalization]

        FACT_CHECKER[Fact Checker<br/>• Answer Validation<br/>• Accuracy Scoring<br/>• Improvement Suggestions]
    end

    %% Invisible Overlay System
    subgraph "Stealth Overlay Interface"
        OVERLAY[Transparent Overlay<br/>• Invisible UI<br/>• Smart Positioning<br/>• Anti-detection]

        HOTKEYS[Hotkey Manager<br/>• Global Shortcuts<br/>• Quick Access<br/>• Emergency Hide]

        WIDGETS[Smart Widgets<br/>• Answer Suggestions<br/>• Code Hints<br/>• Stress Monitor<br/>• Performance Metrics]

        POSITIONING[Position Engine<br/>• Multi-monitor Support<br/>• Safe Zone Detection<br/>• Dynamic Placement]
    end

    %% Advanced Analytics
    subgraph "Performance Analytics"
        PERFORMANCE[Performance Scorer<br/>• Technical Assessment<br/>• Communication Analysis<br/>• Overall Rating]

        TRANSCRIPT_AI[Transcript Analyzer<br/>• Answer Quality<br/>• Speaking Patterns<br/>• Improvement Areas]

        RECOMMENDATIONS[Recommendation Engine<br/>• Study Plans<br/>• Practice Problems<br/>• Skill Development]

        REPORTS[Report Generator<br/>• PDF Export<br/>• Progress Charts<br/>• Action Plans]
    end

    %% Enhanced Data Management
    subgraph "Secure Data Management"
        VECTOR_DB[(🧠 Vector Database<br/>• Embeddings Storage<br/>• Semantic Search<br/>• Knowledge Graphs)]

        MAIN_DB[(🗄️ PostgreSQL<br/>• Interview Sessions<br/>• Performance Data<br/>• User Profiles)]

        CACHE[⚡ Redis Cache<br/>• Real-time State<br/>• Quick Access Data<br/>• Session Management]

        ENCRYPTED_STORAGE[🔒 Encrypted Storage<br/>• Secure File System<br/>• Resume Data<br/>• Sensitive Information]
    end

    %% Stealth User Interfaces
    subgraph "User Interfaces"
        OVERLAY_UI[👻 Invisible Overlay<br/>• Stealth Mode<br/>• Hotkey Control<br/>• Real-time Assistance]

        DASHBOARD[📊 Control Dashboard<br/>• Performance Review<br/>• Settings Management<br/>• Practice Mode]

        MOBILE_APP[📱 Mobile Companion<br/>• Remote Control<br/>• Performance Review<br/>• Practice Sessions]

        API_GATEWAY[🔌 API Gateway<br/>• External Integrations<br/>• Webhook Support<br/>• Third-party Access]
    end

    %% Real-time Communication
    subgraph "Real-time Processing"
        WS_SERVER[🔄 WebSocket Server<br/>• Live Updates<br/>• Bi-directional Sync<br/>• Low Latency Comm]

        MESSAGE_QUEUE[📮 Message Queue<br/>• Async Processing<br/>• Task Distribution<br/>• Event Handling]

        STREAM_PROCESSOR[🌊 Stream Processor<br/>• Real-time Analytics<br/>• Live Transcription<br/>• Instant Feedback]
    end

    %% External Services
    subgraph "External Services"
        LLM_APIS[🤖 LLM APIs<br/>• OpenAI GPT-4<br/>• Anthropic Claude<br/>• Local Models]

        KNOWLEDGE_APIS[📚 Knowledge APIs<br/>• LeetCode Problems<br/>• Company Data<br/>• Tech Documentation]

        MONITORING[📊 Monitoring<br/>• Performance Metrics<br/>• Error Tracking<br/>• Usage Analytics]

        SECURITY[🔒 Security Services<br/>• Encryption Keys<br/>• Access Control<br/>• Audit Logging]
    end

    %% Input Processing
    MIC --> CAPTURE
    SCREEN --> OCR
    DOCS --> RESUME_AI
    CAM --> VAD

    %% Audio Processing Flow
    CAPTURE --> DIARIZATION
    DIARIZATION --> VAD
    VAD --> SEGMENT
    SEGMENT --> WHISPER_STT

    %% Vision Processing Flow
    OCR --> SCREEN_AI
    SCREEN_AI --> CODE_PARSER
    CODE_PARSER --> ANSWER_GEN

    %% AI Intelligence Flow
    WHISPER_STT --> QUESTION_AI
    QUESTION_AI --> LLM_ENGINE
    LLM_ENGINE --> ANSWER_GEN
    KNOWLEDGE_BASE --> ANSWER_GEN

    %% Context Building
    RESUME_AI --> CONTEXT_BUILDER
    JD_ANALYZER_AI --> CONTEXT_BUILDER
    CONTEXT_BUILDER --> LLM_ENGINE
    ANSWER_GEN --> FACT_CHECKER

    %% Overlay System
    ANSWER_GEN --> OVERLAY
    FACT_CHECKER --> WIDGETS
    HOTKEYS --> OVERLAY
    POSITIONING --> OVERLAY

    %% Analytics Flow
    WHISPER_STT --> TRANSCRIPT_AI
    TRANSCRIPT_AI --> PERFORMANCE
    PERFORMANCE --> RECOMMENDATIONS
    RECOMMENDATIONS --> REPORTS

    %% Data Storage
    CONTEXT_BUILDER --> VECTOR_DB
    TRANSCRIPT_AI --> MAIN_DB
    PERFORMANCE --> MAIN_DB
    ANSWER_GEN --> CACHE

    %% User Interfaces
    OVERLAY --> OVERLAY_UI
    PERFORMANCE --> DASHBOARD
    REPORTS --> MOBILE_APP
    MAIN_DB --> API_GATEWAY

    %% Real-time Communication
    ANSWER_GEN --> WS_SERVER
    WS_SERVER --> OVERLAY_UI
    TRANSCRIPT_AI --> MESSAGE_QUEUE
    MESSAGE_QUEUE --> STREAM_PROCESSOR

    %% External Integrations
    LLM_ENGINE --> LLM_APIS
    KNOWLEDGE_BASE --> KNOWLEDGE_APIS
    PERFORMANCE --> MONITORING
    ENCRYPTED_STORAGE --> SECURITY

    %% Styling for Enhanced Diagram
    classDef inputNode fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef audioProcess fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef visionProcess fill:#e8f5e8,stroke:#1b5e20,stroke-width:2px
    classDef aiNode fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef contextNode fill:#fce4ec,stroke:#880e4f,stroke-width:2px
    classDef overlayNode fill:#e0f2f1,stroke:#004d40,stroke-width:2px
    classDef analyticsNode fill:#f1f8e9,stroke:#33691e,stroke-width:2px
    classDef dataNode fill:#fff8e1,stroke:#f57f17,stroke-width:2px
    classDef uiNode fill:#fce4ec,stroke:#ad1457,stroke-width:2px
    classDef commNode fill:#e0f2f1,stroke:#00695c,stroke-width:2px
    classDef extNode fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px

    class MIC,SCREEN,DOCS,CAM inputNode
    class CAPTURE,DIARIZATION,VAD,SEGMENT audioProcess
    class OCR,SCREEN_AI,CODE_PARSER visionProcess
    class WHISPER_STT,LLM_ENGINE,QUESTION_AI,ANSWER_GEN,KNOWLEDGE_BASE aiNode
    class RESUME_AI,JD_ANALYZER_AI,CONTEXT_BUILDER,FACT_CHECKER contextNode
    class OVERLAY,HOTKEYS,WIDGETS,POSITIONING overlayNode
    class PERFORMANCE,TRANSCRIPT_AI,RECOMMENDATIONS,REPORTS analyticsNode
    class VECTOR_DB,MAIN_DB,CACHE,ENCRYPTED_STORAGE dataNode
    class OVERLAY_UI,DASHBOARD,MOBILE_APP,API_GATEWAY uiNode
    class WS_SERVER,MESSAGE_QUEUE,STREAM_PROCESSOR commNode
    class LLM_APIS,KNOWLEDGE_APIS,MONITORING,SECURITY extNode
```

## 3. Simple Deployment Architecture

```mermaid
graph TB
    subgraph "User's Desktop"
        DESKTOP_APP[💻 AI Interview Helper<br/>Electron + React App<br/>• Transparent Overlay<br/>• Audio Capture<br/>• Screen OCR<br/>• Local Storage]
    end

    subgraph "Cloud Backend (VPS/Docker)"
        subgraph "API Layer"
            FASTAPI_SERVER[🚀 FastAPI Server<br/>• REST API Endpoints<br/>• WebSocket Real-time<br/>• Authentication<br/>• Request Validation]
        end

        subgraph "AI Services"
            WHISPER_SERVICE[🎯 Whisper STT<br/>• Speech-to-Text<br/>• Audio Processing<br/>• Real-time Transcription]

            LLM_SERVICES[🧠 LLM Services<br/>• OpenAI GPT-4<br/>• Anthropic Claude<br/>• Answer Generation]

            DOC_PROCESSOR[📄 Document Processing<br/>• Resume Parser<br/>• Job Description Analysis<br/>• NLP Processing]
        end

        subgraph "Data Layer"
            POSTGRES_DB[🐘 PostgreSQL<br/>• User Data<br/>• Session History<br/>• Performance Analytics]

            REDIS_CACHE[⚡ Redis<br/>• Session Cache<br/>• Real-time Data<br/>• Quick Storage]
        end
    end

    subgraph "External APIs"
        OPENAI_API[🤖 OpenAI API<br/>• GPT-4 Integration<br/>• Text Generation]

        DEEPGRAM_API[📡 Deepgram API<br/>• Alternative STT<br/>• Real-time Processing]

        ANTHROPIC_API[🧠 Anthropic API<br/>• Claude Integration<br/>• Advanced Reasoning]
    end

    %% Connections
    DESKTOP_APP <--> FASTAPI_SERVER
    FASTAPI_SERVER --> WHISPER_SERVICE
    FASTAPI_SERVER --> LLM_SERVICES
    FASTAPI_SERVER --> DOC_PROCESSOR

    FASTAPI_SERVER <--> POSTGRES_DB
    FASTAPI_SERVER <--> REDIS_CACHE

    LLM_SERVICES --> OPENAI_API
    LLM_SERVICES --> ANTHROPIC_API
    WHISPER_SERVICE --> DEEPGRAM_API

    %% Styling
    classDef desktop fill:#e3f2fd,stroke:#1976d2,stroke-width:3px
    classDef server fill:#f3e5f5,stroke:#7b1fa2,stroke-width:3px
    classDef database fill:#e8f5e8,stroke:#388e3c,stroke-width:3px
    classDef external fill:#fff3e0,stroke:#f57c00,stroke-width:3px

    class DESKTOP_APP desktop
    class FASTAPI_SERVER,WHISPER_SERVICE,LLM_SERVICES,DOC_PROCESSOR server
    class POSTGRES_DB,REDIS_CACHE database
    class OPENAI_API,DEEPGRAM_API,ANTHROPIC_API external
```

## 4. Technology Stack Overview

### Frontend Technologies

- **Electron.js**: Cross-platform desktop application framework
- **React**: Component-based UI library with TypeScript
- **TailwindCSS**: Utility-first CSS framework
- **Tesseract.js**: Client-side OCR for screen reading
- **WebSocket**: Real-time communication with backend

### Backend Technologies

- **FastAPI**: Modern Python web framework
- **Whisper**: OpenAI's speech-to-text model
- **Deepgram**: Alternative cloud-based STT service
- **spaCy**: Advanced NLP library for text processing
- **PyMuPDF & pdfplumber**: PDF processing libraries

### AI/LLM Integration

- **OpenAI GPT-4**: Primary language model for answer generation
- **Anthropic Claude**: Alternative LLM for safety and reasoning
- **Ollama**: Local LLM hosting for privacy-focused deployment

### Data Storage

- **PostgreSQL**: Primary relational database
- **Redis**: In-memory cache and session storage
- **Local File System**: Document and audio storage

### Security & Authentication

- **JWT**: Token-based authentication
- **AES-256**: Data encryption
- **OAuth2**: Third-party authentication support

### Deployment

- **Docker**: Containerization for backend services
- **Electron-builder**: Desktop app packaging and distribution
- **VPS/Cloud**: Backend hosting options

This architecture provides a solid foundation for building a modern, scalable AI Interview Helper with advanced features while maintaining security and performance.

## 5. Implementation Breakdown & Flow Diagrams

### 5.1 Audio Processing Pipeline Flow

```mermaid
flowchart TD
    A[🎤 Microphone Input] --> B[Audio Capture Service]
    B --> C[Audio Buffer<br/>• Real-time chunking<br/>• Quality check<br/>• Format conversion]
    C --> D[Voice Activity Detection<br/>• Silence detection<br/>• Speaker identification<br/>• Noise filtering]
    D --> E{Audio Quality OK?}
    E -->|No| F[Audio Enhancement<br/>• Noise reduction<br/>• Volume normalization]
    F --> G[Whisper STT Processing]
    E -->|Yes| G
    G --> H[Text Post-processing<br/>• Punctuation<br/>• Capitalization<br/>• Confidence scoring]
    H --> I[Real-time Transcript<br/>• WebSocket to frontend<br/>• Store in Redis cache]
    I --> J[Question Detection<br/>• Pattern matching<br/>• Context analysis<br/>• Type classification]
    J --> K[🧠 LLM Answer Generation]

    style A fill:#e3f2fd
    style K fill:#fff3e0
    style I fill:#e8f5e8
```

### 5.2 Screen Reading & OCR Flow

```mermaid
flowchart TD
    A[🖥️ Screen Capture Trigger] --> B[Region Detection<br/>• Active window<br/>• Coding area<br/>• Problem statement]
    B --> C[Screenshot Capture<br/>• High-res capture<br/>• Multi-monitor support<br/>• Privacy filtering]
    C --> D[Tesseract.js OCR<br/>• Text extraction<br/>• Confidence scoring<br/>• Layout analysis]
    D --> E[Text Processing<br/>• Code detection<br/>• Language identification<br/>• Structure parsing]
    E --> F[Content Classification<br/>• Problem statement<br/>• Code snippet<br/>• Error message<br/>• Documentation]
    F --> G{Content Type?}
    G -->|Code| H[Code Analysis<br/>• Syntax parsing<br/>• Complexity assessment<br/>• Pattern recognition]
    G -->|Problem| I[Problem Analysis<br/>• Algorithm type<br/>• Difficulty level<br/>• Requirements extraction]
    G -->|Error| J[Error Analysis<br/>• Error type<br/>• Solution hints<br/>• Debug suggestions]
    H --> K[Context Builder]
    I --> K
    J --> K
    K --> L[🧠 Smart Suggestions]

    style A fill:#e3f2fd
    style L fill:#fff3e0
    style K fill:#e8f5e8
```

### 5.3 LLM Integration & Answer Generation Flow

```mermaid
flowchart TD
    A[📝 Question Input<br/>• Audio transcript<br/>• Screen OCR<br/>• Manual input] --> B[Question Analysis<br/>• Type classification<br/>• Difficulty assessment<br/>• Topic identification]
    B --> C[Context Building<br/>• Resume skills<br/>• Job requirements<br/>• Previous answers<br/>• Performance history]
    C --> D[Prompt Engineering<br/>• System prompts<br/>• Context injection<br/>• Answer formatting<br/>• Example inclusion]
    D --> E{LLM Provider Selection}
    E -->|Primary| F[OpenAI GPT-4<br/>• High accuracy<br/>• Code generation<br/>• Complex reasoning]
    E -->|Fallback| G[Anthropic Claude<br/>• Safety focused<br/>• Long context<br/>• Ethical responses]
    E -->|Local| H[Ollama Llama<br/>• Privacy mode<br/>• Offline capability<br/>• Custom fine-tuning]
    F --> I[Response Processing<br/>• Quality check<br/>• Format validation<br/>• Confidence scoring]
    G --> I
    H --> I
    I --> J[Answer Enhancement<br/>• Code formatting<br/>• Example addition<br/>• Structure improvement]
    J --> K[Fact Checking<br/>• Technical accuracy<br/>• Consistency check<br/>• Best practices validation]
    K --> L[📋 Final Answer<br/>• Formatted response<br/>• Confidence score<br/>• Alternative suggestions]

    style A fill:#e3f2fd
    style L fill:#fff3e0
    style C fill:#e8f5e8
    style K fill:#fce4ec
```

### 5.4 Document Processing Flow

```mermaid
flowchart TD
    A[📄 Document Upload<br/>• Resume PDF/DOCX<br/>• Job Description<br/>• Company info] --> B[File Processing<br/>• Format detection<br/>• Security scan<br/>• Size validation]
    B --> C{File Type?}
    C -->|PDF| D[PyMuPDF + pdfplumber<br/>• Text extraction<br/>• Layout preservation<br/>• Table parsing]
    C -->|DOCX| E[python-docx<br/>• Text extraction<br/>• Style preservation<br/>• Table parsing]
    C -->|Text| F[Direct Processing]
    D --> G[Text Cleaning<br/>• Remove artifacts<br/>• Fix encoding<br/>• Normalize formatting]
    E --> G
    F --> G
    G --> H[spaCy NLP Processing<br/>• Named Entity Recognition<br/>• Skill extraction<br/>• Experience parsing]
    H --> I[Structured Data<br/>• Skills list<br/>• Experience timeline<br/>• Education details<br/>• Contact info]
    I --> J[Context Database<br/>• PostgreSQL storage<br/>• Redis caching<br/>• Vector embeddings]
    J --> K[🎯 Personalized Context<br/>• Interview preparation<br/>• Skill matching<br/>• Gap analysis]

    style A fill:#e3f2fd
    style K fill:#fff3e0
    style I fill:#e8f5e8
    style J fill:#f1f8e9
```

### 5.5 Real-time Communication Flow

```mermaid
flowchart TD
    A[🖥️ Electron Frontend] --> B[WebSocket Connection<br/>• Persistent connection<br/>• Auto-reconnection<br/>• Message queuing]
    B --> C[FastAPI WebSocket Server<br/>• Connection management<br/>• Message routing<br/>• State synchronization]
    C --> D{Message Type?}
    D -->|Audio Stream| E[Audio Processing Pipeline<br/>• Buffer management<br/>• STT processing<br/>• Transcript generation]
    D -->|Screen Data| F[OCR Processing<br/>• Image analysis<br/>• Text extraction<br/>• Content classification]
    D -->|User Action| G[Action Handler<br/>• Command processing<br/>• State updates<br/>• Response generation]
    E --> H[Message Queue<br/>• Redis pub/sub<br/>• Async processing<br/>• Load balancing]
    F --> H
    G --> H
    H --> I[Response Processing<br/>• Format responses<br/>• Add metadata<br/>• Queue for delivery]
    I --> J[WebSocket Broadcast<br/>• Send to frontend<br/>• Update UI state<br/>• Trigger actions]
    J --> K[🔄 Real-time Updates<br/>• Transcript display<br/>• Answer suggestions<br/>• Performance metrics]

    style A fill:#e3f2fd
    style K fill:#fff3e0
    style H fill:#e8f5e8
    style I fill:#f1f8e9
```

### 5.6 Overlay System Implementation Flow

```mermaid
flowchart TD
    A[🎯 Trigger Event<br/>• Hotkey pressed<br/>• Audio detected<br/>• Screen change] --> B[Overlay Manager<br/>• Check active state<br/>• Validate permissions<br/>• Prepare content]
    B --> C[Position Calculator<br/>• Screen detection<br/>• Safe zones<br/>• Window boundaries]
    C --> D[Content Preparation<br/>• Format suggestions<br/>• Calculate size<br/>• Apply styling]
    D --> E[Overlay Rendering<br/>• Transparent window<br/>• Always on top<br/>• Click-through mode]
    E --> F[Display Management<br/>• Fade in/out<br/>• Auto-hide timer<br/>• Collision detection]
    F --> G{User Interaction?}
    G -->|Hover| H[Show Details<br/>• Expand content<br/>• Show controls<br/>• Enable interaction]
    G -->|Hotkey| I[Quick Actions<br/>• Copy suggestion<br/>• Hide overlay<br/>• Switch mode]
    G -->|Timer| J[Auto Hide<br/>• Fade out<br/>• Clear content<br/>• Reset state]
    H --> K[👻 Invisible Assistance<br/>• Stealth mode<br/>• Smart positioning<br/>• Context-aware display]
    I --> K
    J --> K

    style A fill:#e3f2fd
    style K fill:#fff3e0
    style E fill:#e8f5e8
    style F fill:#f1f8e9
```

## 6. Key Implementation Guidelines

### 6.1 Frontend Development Checklist

- [ ] **Electron Setup**: Main process, renderer process, IPC communication
- [ ] **React Architecture**: Component structure, state management, hooks
- [ ] **TypeScript Configuration**: Strict typing, interfaces, error handling
- [ ] **WebSocket Client**: Connection management, message handling, reconnection
- [ ] **Audio Capture**: MediaDevices API, stream processing, error handling
- [ ] **Screen Capture**: desktopCapturer API, permission handling, privacy
- [ ] **Overlay System**: Transparent window, positioning, interaction modes

### 6.2 Backend Development Checklist

- [ ] **FastAPI Structure**: Router organization, dependency injection, middleware
- [ ] **Database Models**: SQLAlchemy models, migrations, relationships
- [ ] **WebSocket Server**: Connection management, message broadcasting, state sync
- [ ] **Audio Processing**: Whisper integration, stream handling, quality control
- [ ] **LLM Integration**: Multiple provider support, prompt management, rate limiting
- [ ] **Document Processing**: File handling, text extraction, NLP processing
- [ ] **Security Implementation**: JWT authentication, data encryption, CORS

### 6.3 Integration Testing Checklist

- [ ] **Audio Pipeline**: End-to-end audio capture to transcript
- [ ] **Screen Reading**: OCR accuracy and performance testing
- [ ] **LLM Responses**: Answer quality and consistency validation
- [ ] **Real-time Communication**: WebSocket reliability and performance
- [ ] **Overlay Functionality**: Stealth mode and positioning accuracy
- [ ] **Performance Metrics**: Response times, memory usage, CPU utilization
- [ ] **Error Handling**: Graceful degradation and recovery mechanisms

This breakdown provides a clear roadmap for implementation with specific flows, timelines, and checklists to ensure systematic development.
