# 🧠 GraphMind AI
### AI-Powered Document Question Answering | RAG | n8n | MCP

## 📌 Project Overview

GraphMind AI is an AI-powered document question-answering and automation workflow developed using **n8n**.

It allows users to upload documents, extract their content, process the text, generate vector embeddings, and store document information in Qdrant.

Users can interact with the chatbot to ask questions about uploaded documents. The system uses Retrieval-Augmented Generation (RAG) to retrieve relevant document content and OpenAI GPT-5 mini to generate contextual answers.

The workflow also includes an MCP integration using an MCP Server Trigger and AI Agent Tool to make AI capabilities accessible through compatible MCP clients.

## ✨ Key Features

- Automated document ingestion.
- PDF text extraction.
- Intelligent text chunking.
- AI-based information extraction.
- JavaScript-based custom processing.
- Gemini embedding generation.
- Qdrant vector storage.
- Semantic document retrieval.
- AI-powered chatbot.
- Retrieval-Augmented Generation (RAG).
- AI Agent and tool integration.
- MCP Server Trigger integration.

## 🏗️ Workflow Architecture

The GraphMind AI project is organized into three major sections.

### 1. Document Ingestion Workflow

This section handles document uploads, text extraction, processing, and vector storage.

**Workflow sequence:**

1. On Form Submission – Receives the uploaded document.
2. Extract From File – Extracts text from the uploaded PDF.
3. Information Extractor – Extracts structured information using an AI model.
4. Google Gemini Chat Model – Provides the language model for information extraction.
5. Code in JavaScript – Performs custom data processing.
6. HTTP Request – Included for external API communication (currently deactivated).
7. Qdrant Vector Store – Stores processed document information and embeddings.
8. Default Data Loader – Loads document content.
9. Recursive Character Text Splitter – Splits document text into smaller chunks.
10. Google Gemini Embeddings – Generates vector representations of document chunks.

### 2. RAG-Based Chatbot Workflow

This section enables users to ask questions about uploaded documents.

**Workflow sequence:**

1. When Chat Message Received – Accepts user questions.
2. AI Agent – Coordinates the language model and retrieval tool.
3. OpenAI Chat Model – Uses GPT-5 mini for answer generation.
4. Qdrant Vector Store1 – Provides document retrieval as an AI Agent tool.
5. Google Gemini Embeddings – Converts questions into vector representations for semantic retrieval.

The retrieved document information is passed to the AI Agent, which generates a contextual response.

### 3. MCP Integration Workflow

This section explores exposing AI capabilities through the Model Context Protocol.

**Components:**

- MCP Server Trigger – Provides the MCP server endpoint.
- AI Agent Tool – Exposes the configured AI Agent as a callable tool.
- OpenAI Chat Model – Provides language-model capabilities to the AI Agent Tool.
- Qdrant Vector Store2 – Configured as a retrieval tool.
- Google Gemini Embeddings – Provides embeddings for retrieval.
- Call n8n Workflow Tool – Included for workflow-calling integration.

External MCP client connectivity and complete end-to-end testing are still pending.

## 🛠️ Technologies and Tools Used

| Technology / Node | Purpose |
|---|---|
| n8n | Workflow automation and integration |
| JavaScript | Custom workflow logic and data processing |
| JSON | Structured data exchange |
| Form Trigger | Receives document uploads |
| Chat Trigger | Receives user questions |
| Extract From File | Extracts PDF text |
| Information Extractor | AI-based information extraction |
| Google Gemini Chat Model | Language model for information extraction |
| Google Gemini Embeddings | Generates vector embeddings |
| Recursive Character Text Splitter | Splits text into chunks |
| Default Data Loader | Loads document content |
| Qdrant Vector Store | Stores document embeddings |
| OpenAI GPT-5 mini | Generates contextual answers |
| AI Agent | Coordinates LLM and retrieval tools |
| AI Agent Tool | Exposes an AI Agent as a tool |
| MCP Server Trigger | Provides an MCP endpoint |
| Call n8n Workflow Tool | Supports workflow-calling integration |
| HTTP Request | External API communication (deactivated) |

## 🔍 How RAG Works in GraphMind AI

GraphMind AI follows a Retrieval-Augmented Generation process.

### Document Processing

**Upload → Text Extraction → Text Chunking → Gemini Embeddings → Qdrant Storage**

- Documents are uploaded through the form.
- Text is extracted from the PDF.
- Extracted content is divided into smaller chunks.
- Gemini converts chunks into numerical vectors.
- Qdrant stores the vectors with their associated content.

### Question Answering

**User Question → Embedding Generation → Qdrant Search → Relevant Content → OpenAI GPT-5 mini → Final Answer**

- The chatbot receives a question.
- The question is converted into an embedding.
- Qdrant searches for semantically relevant content.
- Retrieved information is provided to the AI Agent.
- OpenAI GPT-5 mini generates the response.

## 💻 JavaScript Processing

The workflow includes a Code in JavaScript node.

JavaScript provides the ability to:

- Apply custom processing logic.
- Transform extracted information.
- Work with structured JSON data.
- Prepare information for subsequent workflow steps.

## ⚙️ Configuration

| Parameter | Value |
|---|---|
| Workflow Platform | n8n |
| Document Processing | Extract From File |
| Text Splitter | Recursive Character Text Splitter |
| Chunk Size | 1000 |
| Chunk Overlap | 200 |
| Embedding Provider | Google Gemini |
| Vector Database | Qdrant |
| Retrieval Limit | 5 |
| Answer Generation Model | OpenAI GPT-5 mini |
| AI Integration | MCP |

## 📊 Current Implementation Status

| Component | Status |
|---|---|
| Document Upload | Configured |
| PDF Text Extraction | Configured |
| Information Extraction | Added |
| JavaScript Processing | Added |
| Qdrant Document Storage | Configured |
| Gemini Embeddings | Configured |
| Chat Trigger | Configured |
| AI Agent | Configured |
| OpenAI Chat Model | Connected |
| Qdrant Retrieval Tool | Configured |
| MCP Server Trigger | Added |
| MCP AI Agent Tool | Added |
| External MCP Client Testing | Pending |
| Final Retrieval Accuracy Verification | Pending |

## 🚀 Future Enhancements

- Improve document retrieval accuracy.
- Add document citations and source references.
- Implement reranking.
- Support additional document formats.
- Integrate external MCP-compatible applications.
- Add conversation memory.
- Implement authentication and access control.
- Improve error handling and workflow performance.

## 🎓 What I Learned

Through GraphMind AI, I explored:

- Building AI-powered workflows using n8n.
- Implementing Retrieval-Augmented Generation.
- Understanding embeddings and vector databases.
- Working with Qdrant semantic search.
- Integrating OpenAI and Google Gemini models.
- Using JavaScript for custom workflow processing.
- Building AI Agent workflows.
- Exploring MCP-based AI tool integration.

## 👩‍💻 Author

**Hasini Oruganti**

B.Tech – Computer Science and Engineering (AI & ML)

**Interests:** Generative AI | Agentic AI | RAG | AI Automation | LLMs | MCP

---

⭐ If you find GraphMind AI interesting, feel free to explore the project and share your feedback.

**GraphMind AI – Connecting Documents with Intelligent AI Retrieval.**
