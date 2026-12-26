
# ADCET Portal

A React-based web portal for **Annasaheb Dange College of Engineering and Technology (ADCET)**, featuring college information and an AI-powered question-answering assistant.

🌐 **Live Website:** https://adcetportal.vercel.app

📂 **GitHub Repository:** https://github.com/GayatriSutar2004/adcetportal

🧠 **Related Research Project:** [AKLM Prototype](https://github.com/GayatriSutar2004/aklm-prototype-)

---

## 📌 Overview

ADCET Portal is a web application developed using React and Vite to provide an accessible digital interface for college-related information.

The application also integrates **Ask ADCET AI**, an AI-powered question-answering assistant that allows visitors to ask questions about information available on the college website using natural language.

The assistant uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from a precomputed knowledge base and generate context-aware answers using Google's Gemini API.

The project is connected to a broader research initiative called **Adaptive Knowledge Lifecycle Management (AKLM)**, which explores techniques for maintaining and updating knowledge bases efficiently as website content changes.

## ✨ Key Features

### 1. College Information Portal
- Interactive college information interface.
- Organized presentation of college-related information.
- Client-side navigation using React Router.
- Responsive web application structure.

### 2. Ask ADCET AI
- AI-powered question-answering assistant.
- Natural-language queries about college information.
- Retrieval-Augmented Generation (RAG) architecture.
- Context-based answer generation using Google Gemini.
- Source-aware responses with retrieved content metadata.

### 3. Semantic Search
- Converts user questions into vector embeddings.
- Uses cosine similarity to identify relevant knowledge chunks.
- Retrieves the top 5 matching content chunks.
- Supplies retrieved information to the generation model.

### 4. Grounded Answer Generation
- Uses retrieved website content as the answer context.
- Instructs the model to avoid unsupported information.
- Provides a fallback response when relevant information is unavailable.
- Supports source attribution through chunk IDs and source URLs.

### 5. Serverless Backend
- Vercel serverless API.
- Secure server-side Gemini API integration.
- JSON-based request and response handling.
- Configurable AI model fallback.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, JavaScript |
| Build Tool | Vite |
| Routing | React Router DOM |
| Icons | React Icons |
| Backend | Node.js |
| API Architecture | Vercel Serverless Functions |
| Generative AI | Google Gemini API |
| Embeddings | Gemini Embedding API |
| Retrieval | Cosine Similarity |
| Knowledge Storage | JSON Vector Database |
| Deployment | Vercel |
| Version Control | Git, GitHub |

## 🏗️ System Architecture

```text
                 USER
                   |
                   v
          React Web Application
                   |
          +--------+--------+
          |                 |
          v                 v
    College Pages      Ask ADCET AI
                            |
                            v
                     POST /api/ask
                            |
                            v
                  Vercel Serverless API
                            |
                 +----------+----------+
                 |                     |
                 v                     v
           Gemini Embedding       vectors.json
                 |                     |
                 v                     |
          Query Embedding              |
                 |                     |
                 +----------+----------+
                            |
                            v
                   Cosine Similarity
                            |
                            v
                  Top 5 Relevant Chunks
                            |
                            v
                  Gemini Answer Model
                            |
                            v
                   Generated Answer
                            |
                            v
                   Response + Sources
```

## 🤖 How Ask ADCET AI Works

The AI assistant follows a retrieval-augmented generation workflow.

### Step 1: User Query

A visitor enters a natural-language question through the Ask ADCET AI interface.

### Step 2: Query Embedding

The backend sends the question to Google's Gemini Embedding API using the `gemini-embedding-001` model.

### Step 3: Similarity Search

The generated query embedding is compared with the precomputed embeddings stored in `api/vectors.json`.

Cosine similarity is used to calculate semantic relevance.

### Step 4: Context Retrieval

The API ranks the available chunks and selects the five most relevant results.

### Step 5: Answer Generation

The retrieved content and original question are passed to Gemini for answer generation.

The model is instructed to use the supplied context and avoid making unsupported claims.

### Step 6: Response Generation

The API returns the generated answer along with source metadata, including chunk identifiers, source URLs and similarity scores.

## 📂 Project Structure

```text
adcetportal/
│
├── api/
│   ├── ask.js
│   └── vectors.json
│
├── public/
│   └── Static assets
│
├── src/
│   ├── Components/
│   ├── Pages/
│   ├── Assets/
│   └── Main application files
│
├── .github/
│   └── workflows/
│
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── vercel.json
└── README.md
```

**Important files:**

| File | Description |
|---|---|
| `src/` | React frontend application. |
| `api/ask.js` | Serverless AI question-answering endpoint. |
| `api/vectors.json` | Precomputed knowledge chunks and embeddings. |
| `vercel.json` | Vercel routing and deployment configuration. |
| `vite.config.js` | Vite configuration. |
| `package.json` | Dependencies and project scripts. |

## ⚙️ Installation and Setup

### Prerequisites

- Node.js
- npm
- Git
- Google Gemini API Key

### 1. Clone the Repository

```bash
git clone https://github.com/GayatriSutar2004/adcetportal.git
```

### 2. Navigate to the Project

```bash
cd adcetportal
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the project root.

```env
GEMINI_API_KEY=your_gemini_api_key
```

Obtain your API key from:

https://aistudio.google.com/apikey

**Note:** Never expose API keys in frontend code or commit `.env` files to GitHub.

### 5. Start Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal, usually:

```text
http://localhost:5173
```

For local testing of the Vercel serverless API, use:

```bash
npm install --global vercel
vercel dev
```

## 📡 API Documentation

### Ask ADCET AI

**Endpoint:**

```http
POST /api/ask
```

**Content-Type:**

```http
application/json
```

### Request Body

```json
{
  "question": "How many intake seats are offered for the BBA program?"
}
```

### Response Example

```json
{
  "answer": "Answer generated using retrieved website information.",
  "sources": [
    {
      "chunk_id": "page_3_chunk_1",
      "source_url": "https://adcetportal.vercel.app/courses",
      "score": 0.7
    }
  ]
}
```

The response values above are illustrative. Actual results depend on the indexed website content and user query.

### API Testing Using cURL

```bash
curl -X POST "https://adcetportal.vercel.app/api/ask" \
-H "Content-Type: application/json" \
-d '{"question":"Tell me about ADCET"}'
```

## 🚀 Deployment

The application is deployed using Vercel.

### Deployment Steps

1. Push the project to GitHub.
2. Import the repository into Vercel.
3. Configure `GEMINI_API_KEY` in Vercel Environment Variables.
4. Set the build command to `npm run build`.
5. Set the output directory to `dist`.
6. Deploy the application.

The `vercel.json` configuration handles application routing and API requests.

## 🔗 Related Research Project: AKLM

This portal serves as a practical demonstration of the broader **Adaptive Knowledge Lifecycle Management (AKLM)** research project.

The companion research repository explores:

- Website crawling and content extraction.
- Intelligent document chunking.
- Vector embeddings and semantic retrieval.
- Knowledge change detection.
- Stale content identification.
- Selective vector database updates.
- Retrieval evaluation and benchmarking.

**Research Repository:**

https://github.com/GayatriSutar2004/aklm-prototype-

The two repositories have separate responsibilities:

| Repository | Responsibility |
|---|---|
| ADCET Portal | React frontend, deployed AI API and production knowledge snapshot. |
| AKLM Prototype | Python research pipeline, Qdrant indexing, machine-learning models and lifecycle evaluation. |

## 🔐 Security Considerations

- Store API keys in environment variables.
- Never commit credentials to GitHub.
- Keep Gemini API integration on the backend.
- Validate API requests.
- Monitor API usage and rate limits.
- Refresh the knowledge snapshot when source website content changes.

## 🔮 Future Enhancements

- Automated website crawling and indexing.
- Scheduled knowledge-base updates.
- Improved semantic retrieval.
- Chat history and conversation management.
- Enhanced source transparency.
- Improved monitoring and analytics.

## 👩‍💻 Author

**Gayatri Suresh Sutar**

- GitHub: [@GayatriSutar2004](https://github.com/GayatriSutar2004)
- LinkedIn: [Gayatri Sutar](https://www.linkedin.com/in/gayatri-sutar-2004/)

---

⭐ If you find this project interesting, consider giving the repository a star!
