# 🏢 Enterprise IT Support Agentic RAG Copilot

An end-to-end **Forward Deployed Engineer (FDE) project** that transforms an internal IT support knowledge base into an intelligent AI-powered support copilot using **LangGraph, FastAPI, Pinecone, OpenAI, Tavily, and JavaScript**.

The system uses an Agentic RAG architecture to retrieve information from private company documents, evaluate evidence quality, dynamically switch to external web search when necessary, and generate grounded answers with transparent decision tracing.

---

## 🎯 1. Business Problem

### Customer Scenario

**NovaRetail** – A fictional retail company with 3,000 employees.

The internal IT support team maintains several documents covering:

- VPN configuration and troubleshooting.
- Password management policies.
- Multi-Factor Authentication (MFA).
- Software installation guidelines.
- Laptop troubleshooting.
- Service desk runbooks.

Employees frequently create repetitive support tickets because they cannot easily locate the right information.

Traditional keyword search returns irrelevant results, while basic AI chatbots may generate unsupported answers.

### Solution

Build an intelligent IT Support Copilot that:

1. Searches trusted private company documents first.
2. Evaluates the quality of retrieved information.
3. Uses external web search when internal knowledge is insufficient.
4. Rewrites weak queries and retries retrieval.
5. Generates answers grounded in retrieved evidence.
6. Displays the agent's decision-making process.
7. Allows authorized administrators to upload new company documents.

---

## 🏗️ 2. System Architecture

```mermaid
flowchart TD
    A[Employee / User] --> B[HTML CSS JavaScript UI]
    B -->|POST /api/chat| C[FastAPI Backend]
    C --> D[LangGraph Agentic RAG]

    D --> E[Question Router]
    E --> F[Private KB Retrieval]
    F --> G[Pinecone Vector Database]

    G --> H[Private Evidence Grading]
    H -->|GOOD| I[Generate KB Answer]
    H -->|WEAK| J[Tavily Web Search]

    J --> K[Web Evidence Grading]
    K -->|GOOD| L[Generate Web Answer]
    K -->|WEAK| M[Rewrite Query]

    M --> F

    I --> N[Grounded Response]
    L --> N
    N --> O[Response + Citations + Decision Trace]
    O --> B
```

---

## 🔄 3. Agentic RAG Workflow

The system uses LangGraph to manage the complete workflow through stateful nodes and conditional routing.

### Step 1: Question Routing

The router identifies the type of incoming question.

| Question Type | Action |
|---|---|
| Greeting / Simple Chat | Direct response without retrieval |
| Unrelated Question | Out-of-scope response |
| Company IT Support | Start private knowledge retrieval |

### Step 2: Private Knowledge Retrieval

- Converts the user's question into embeddings.
- Searches the company's private knowledge base using Pinecone.
- Retrieves relevant document chunks.

**Technology:** OpenAI Embeddings + Pinecone.

### Step 3: Private Evidence Grading

An LLM evaluates whether the retrieved documents contain sufficient information to answer the question.

- **GOOD:** Generate an answer using private company knowledge.
- **WEAK:** Continue to external web search.

This prevents the system from blindly generating answers from irrelevant retrieved documents.

### Step 4: External Web Search

When private company knowledge is insufficient:

- Uses Tavily to search the public web.
- Retrieves relevant external information.
- Evaluates the quality of web search results.

If the evidence is good, the system generates an answer using external sources and provides an external-source warning.

### Step 5: Query Rewriting and Retry

If external evidence is also insufficient:

- Rewrites the original question into a more effective search query.
- Retries private knowledge retrieval.
- Uses a retry limit to prevent infinite loops.

If sufficient evidence cannot be found, the system returns an insufficient-evidence response instead of inventing an answer.

### Step 6: Grounded Answer Generation

The LLM generates the final response using the selected evidence source.

The response includes:

- Answer.
- Source used (Private KB or Web).
- Retrieved citations.
- Agent execution trace.

---

## 🧠 4. Why Agentic RAG Instead of Traditional RAG?

| Traditional RAG | Agentic RAG |
|---|---|
| Question → Retrieve → Generate | Question → Route → Retrieve → Evaluate → Decide → Generate |
| Uses a relatively fixed retrieval process | Uses conditional decision-making |
| May generate answers from weak evidence | Grades evidence before generation |
| Usually relies on one knowledge source | Can switch between private KB and public web |
| Limited retrieval recovery | Supports query rewriting and retries |

**Key Advantage:** The system does not simply retrieve documents and generate an answer. It evaluates the available evidence and decides what action to take next.

---

## 🛠️ 5. Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Programming Language | Python | Backend development |
| Agent Orchestration | LangGraph | Stateful workflow and conditional routing |
| LLM | OpenAI GPT-4o-mini | Routing, grading, rewriting, answer generation |
| Embeddings | OpenAI text-embedding-3-small | Document and query embeddings |
| Text Processing | LangChain | Document loading and text splitting |
| Vector Database | Pinecone | Private enterprise knowledge retrieval |
| External Search | Tavily | Public web search fallback |
| Backend API | FastAPI | REST API development |
| Frontend | HTML, CSS, JavaScript | Employee-facing interface |
| Audit Logging | SQLite | Decision-path logging |
| Deployment | Docker | Application packaging |

---

## 📂 6. Project Structure

```text
FDE_Agentic_RAG_IT_Copilot/
│
├── app/
│   ├── api/
│   │   └── routes.py
│   │
│   ├── core/
│   │   ├── config.py
│   │   └── logging.py
│   │
│   ├── rag/
│   │   ├── state.py
│   │   ├── vectorstore.py
│   │   └── workflow.py
│   │
│   ├── services/
│   │   ├── audit.py
│   │   └── ingestion.py
│   │
│   └── main.py
│
├── data/
│   └── sample_kb/
│       ├── company_it_handbook.md
│       └── service_desk_runbook.md
│
├── static/
│   ├── css/style.css
│   └── js/app.js
│
├── templates/
│   └── index.html
│
├── tests/
│   └── test_ingestion.py
│
├── uploads/
├── .env.example
├── Dockerfile
├── ingest_sample_kb.py
├── requirements.txt
├── run.py
├── README.md
```

---

## ⚙️ 7. Installation and Setup

### Prerequisites

- Python 3.10+
- OpenAI-compatible API key (AIRouter supported)
- Pinecone API key
- Tavily API key

### Step 1: Clone the Repository

```bash
git clone <your-repository-url>
cd FDE_Agentic_RAG_IT_Copilot
```

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

Activate on macOS/Linux:

```bash
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Create a `.env` file in the project root.

```env
# LLM Configuration
OPENAI_API_KEY=your_api_key
OPENAI_BASE_URL=https://api.airouter.in/v1
OPENAI_MODEL=openai/gpt-4o-mini
EMBEDDING_MODEL=openai/text-embedding-3-small

# External Search
TAVILY_API_KEY=your_tavily_api_key

# Pinecone Configuration
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=fde-it-support-rag
PINECONE_NAMESPACE=company-it-kb

# Admin Security
ADMIN_API_KEY=your_secure_admin_key

# Application
APP_ENV=development
```

**Security Note:** Never commit your `.env` file or expose API keys in your repository. Use environment variables and secure credentials.

### Step 5: Ingest Sample Knowledge Base

```bash
python ingest_sample_kb.py
```

The ingestion pipeline:

```text
Company Documents
       ↓
Document Loading
       ↓
Text Chunking
       ↓
OpenAI Embeddings
       ↓
Pinecone Vector Database
```

The project uses `RecursiveCharacterTextSplitter` with:

- Chunk size: 900 characters.
- Chunk overlap: 120 characters.

### Step 6: Run the Application

```bash
python run.py
```

Open the application:

```text
http://127.0.0.1:8080
```

FastAPI documentation:

```text
http://127.0.0.1:8080/docs
```

---

## 🧪 8. Demo Scenarios

### Scenario 1: Private Knowledge Base Success

**Question:**

"How do I connect to the company VPN from home?"

Expected workflow:

```text
Question Router
      ↓
Private KB Retrieval
      ↓
Evidence Grade: GOOD
      ↓
Generate Private KB Answer
```

**Expected Result:** Answers using internal VPN documentation without unnecessary public web searches.

### Scenario 2: Company Policy Question

**Question:**

"Can IT support ask me to share my MFA code?"

Expected workflow:

```text
Question Router
      ↓
Private KB Retrieval
      ↓
Evidence Grade: GOOD
      ↓
Generate Policy-Based Answer
```

**Expected Result:** Answers using the internal company handbook.

### Scenario 3: Current External Information

**Question:**

"What is the latest Microsoft Teams outage guidance?"

Expected workflow:

```text
Question Router
      ↓
Private KB Retrieval
      ↓
Evidence Grade: WEAK
      ↓
Tavily Web Search
      ↓
Web Evidence Grade: GOOD
      ↓
Generate External-Source Answer
```

**Expected Result:** Uses current external information when internal documentation is insufficient and identifies the external source.

### Scenario 4: Query Rewriting

**Question:**

"My work communication app is acting strange after the new update. What should I do?"

Expected workflow:

```text
Private KB Retrieval
      ↓
Evidence Grade: WEAK
      ↓
External Search
      ↓
Web Evidence Grade: WEAK
      ↓
Query Rewriting
      ↓
Retry Private KB
      ↓
Generate Answer or Insufficient Evidence
```

**Expected Result:** Attempts improved retrieval instead of immediately generating an unsupported answer.

### Scenario 5: Direct Conversation

**Question:**

"Hello!"

Expected workflow:

```text
Question Router
      ↓
Direct Response
```

**Expected Result:** Responds without unnecessary vector database or web searches.

---

## 📄 9. Document Ingestion

The application provides an **Add Company Document** feature for authorized administrators.

Supported formats:

- PDF
- TXT
- Markdown
- DOCX

### Document Ingestion Workflow

```text
Document Upload
      ↓
File Type Validation
      ↓
Document Loading
      ↓
Text Chunking
      ↓
Embedding Generation
      ↓
Pinecone Indexing
      ↓
Available for Retrieval
```

The ingestion API requires the `ADMIN_API_KEY` through the `X-Admin-Key` request header.

This allows authorized staff to add new company policies and troubleshooting guides without manually modifying the application code.

---

## 🔌 10. API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Application health check |
| POST | `/api/chat` | Process employee questions |
| POST | `/api/ingest` | Upload and index company documents |

### Chat API Example

**Request:**

```json
{
  "question": "How do I reset my company password?"
}
```

**Example Response:**

```json
{
  "answer": "Follow the company password reset procedure...",
  "source_used": "private_kb",
  "trace": [
    "Router → KB",
    "Private KB retrieval",
    "KB evidence grade → GOOD",
    "Answer generation → PRIVATE KB"
  ],
  "citations": []
}
```

---

## 💼 11. Forward Deployed Engineering (FDE) Approach

This project demonstrates the end-to-end process of translating a customer problem into a deployable AI solution.

| FDE Stage | Implementation |
|---|---|
| Customer Discovery | Identified repetitive internal IT support requests |
| Requirements Analysis | Defined private knowledge retrieval and external fallback requirements |
| Solution Architecture | Designed LangGraph-based Agentic RAG |
| Knowledge Integration | Integrated company documents with Pinecone |
| AI Development | Implemented routing, evidence grading, and query rewriting |
| Backend Development | Built FastAPI endpoints |
| Frontend Development | Created an employee-facing web interface |
| Security | Added admin API key protection and environment-based secrets |
| Auditability | Implemented SQLite decision-path logging |
| Deployment Preparation | Added Docker packaging |

---

## 🔮 12. Future Enhancements

- Implement role-based access control for different employee departments.
- Add document versioning and automatic outdated-document detection.
- Introduce human approval for sensitive IT support responses.
- Add advanced citation validation and source credibility scoring.
- Implement conversation history and persistent user sessions.
- Deploy the application to a cloud environment.

---

## 👩‍💻 Author

**Harini**

B.Tech – Computer Science and Engineering (AI & ML)

GitHub: [Harinii665](https://github.com/Harinii665)

---

## ⭐ Key Takeaway

This project demonstrates how **Agentic RAG can solve real-world enterprise support problems** by combining private knowledge retrieval, external web search, evidence evaluation, conditional agent workflows, and grounded answer generation.

It showcases the complete journey from understanding a customer problem to designing and building a usable AI-powered enterprise application.
