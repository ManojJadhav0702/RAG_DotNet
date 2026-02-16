# RAG Application — Azure AI Foundry + .NET 10 + Angular

A production-ready Retrieval-Augmented Generation (RAG) application that leverages **Azure AI Foundry** for intelligent document Q&A with source citations.

## Architecture

```
┌─────────────┐     ┌──────────────────────────────────────────────────────────┐
│             │     │                    .NET 10 Backend                       │
│   Angular   │────▶│                                                          │
│   Frontend  │     │  ┌─────────────┐  ┌───────────────┐  ┌───────────────┐  │
│             │◀────│  │   Chat      │  │  Document     │  │   Search      │  │
│  • Chat UI  │     │  │ Orchestrator│  │  Ingestion    │  │   Service     │  │
│  • Upload   │     │  └──────┬──────┘  └───────┬───────┘  └───────┬───────┘  │
│  • Citations│     │         │                  │                  │          │
└─────────────┘     └─────────┼──────────────────┼──────────────────┼──────────┘
                              │                  │                  │
                    ┌─────────▼──────┐ ┌─────────▼──────┐ ┌────────▼───────┐
                    │  Azure OpenAI  │ │  Azure Blob    │ │ Azure AI       │
                    │  (AI Foundry)  │ │  Storage       │ │ Search         │
                    │                │ │                │ │                │
                    │ • GPT-4o       │ │ • Raw docs     │ │ • Vector index │
                    │ • Embeddings   │ │                │ │ • Hybrid search│
                    └────────────────┘ └────────────────┘ └────────────────┘
```

### RAG Pipeline Flow

1. **Document Ingestion**: Upload PDF/TXT/MD/CSV/HTML → Extract text → Chunk with overlap → Generate embeddings → Index in Azure AI Search
2. **Query Processing**: User question → Generate query embedding → Hybrid search (vector + keyword + semantic) → Retrieve top-K chunks
3. **Response Generation**: Augment prompt with retrieved context → GPT-4o generates grounded answer → Return with source citations

---

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [Node.js 20+](https://nodejs.org/) & npm
- [Angular CLI](https://angular.dev/): `npm install -g @angular/cli`
- Azure subscription with:
  - **Azure AI Foundry** (Azure OpenAI) resource with `gpt-4o` and `text-embedding-3-large` deployed
  - **Azure AI Search** service (Basic tier or above for semantic ranking)
  - **Azure Blob Storage** account

---

## Azure Setup

### 1. Azure AI Foundry (Azure OpenAI)

```bash
# Create resource via Azure CLI
az cognitiveservices account create \
  --name <your-ai-foundry> \
  --resource-group <your-rg> \
  --kind OpenAI \
  --sku S0 \
  --location eastus2

# Deploy models
az cognitiveservices account deployment create \
  --name <your-ai-foundry> \
  --resource-group <your-rg> \
  --deployment-name gpt-4o \
  --model-name gpt-4o \
  --model-version "2024-08-06" \
  --model-format OpenAI \
  --sku-capacity 30 \
  --sku-name Standard

az cognitiveservices account deployment create \
  --name <your-ai-foundry> \
  --resource-group <your-rg> \
  --deployment-name text-embedding-3-large \
  --model-name text-embedding-3-large \
  --model-version "1" \
  --model-format OpenAI \
  --sku-capacity 30 \
  --sku-name Standard
```

### 2. Azure AI Search

```bash
az search service create \
  --name <your-search> \
  --resource-group <your-rg> \
  --sku basic \
  --location eastus2
```

### 3. Azure Blob Storage

```bash
az storage account create \
  --name <your-storage> \
  --resource-group <your-rg> \
  --sku Standard_LRS \
  --location eastus2
```

---

## Configuration

### Backend — `appsettings.json`

Edit `backend/RagApi/appsettings.json` with your Azure resource details:

```json
{
  "Azure": {
    "AIFoundry": {
      "Endpoint": "https://<your-ai-foundry>.openai.azure.com/",
      "ApiKey": "<your-api-key>",
      "ChatDeployment": "gpt-4o",
      "EmbeddingDeployment": "text-embedding-3-large"
    },
    "AISearch": {
      "Endpoint": "https://<your-search>.search.windows.net",
      "ApiKey": "<your-search-api-key>",
      "IndexName": "rag-documents"
    },
    "BlobStorage": {
      "ConnectionString": "<your-storage-connection-string>",
      "ContainerName": "rag-uploads"
    }
  }
}
```

> **Tip**: For production, use Azure Key Vault or `dotnet user-secrets` instead of storing keys in config files.

### Frontend — `environment.ts`

The default points to `http://localhost:5000/api`. Update if your backend runs on a different port.

---

## Running the Application

### Backend

```bash
cd backend/RagApi
dotnet restore
dotnet run
```

The API starts at `http://localhost:5000` with Swagger at `http://localhost:5000/swagger`.

### Frontend

```bash
cd frontend
npm install
ng serve
```

The UI starts at `http://localhost:4200`.

---

## API Endpoints

| Method | Endpoint                        | Description                          |
|--------|---------------------------------|--------------------------------------|
| POST   | `/api/chat`                     | Send message, get RAG response       |
| POST   | `/api/chat/stream`              | Stream RAG response (SSE)            |
| POST   | `/api/documents/upload`         | Upload single document               |
| POST   | `/api/documents/upload-batch`   | Upload multiple documents            |
| GET    | `/api/documents`                | List all indexed documents           |
| DELETE | `/api/documents/{fileName}`     | Remove document from index           |
| GET    | `/api/health`                   | Health check                         |

### Example: Chat Request

```bash
curl -X POST http://localhost:5000/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "message": "What are the key findings in the report?",
    "history": []
  }'
```

### Example: Upload Document

```bash
curl -X POST http://localhost:5000/api/documents/upload \
  -F "file=@/path/to/document.pdf"
```

---

## Key Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Hybrid Search** (vector + keyword + semantic) | Best retrieval accuracy — combines dense retrieval for semantic similarity, BM25 for exact keyword matches, and Microsoft's semantic ranker for re-ranking |
| **Chunking with overlap** (1000 chars, 200 overlap) | Preserves context across chunk boundaries while keeping chunks within embedding model limits |
| **text-embedding-3-large** (3072 dims) | Highest quality embeddings from Azure OpenAI; paired with HNSW index for fast ANN search |
| **Server-Sent Events** for streaming | Real-time token-by-token display in UI; lower latency perceived by user |
| **Blob Storage for raw docs** | Preserves original documents; enables re-indexing if embedding model changes |

---

## Project Structure

```
rag-app/
├── backend/
│   └── RagApi/
│       ├── Controllers/
│       │   ├── ChatController.cs          # RAG chat endpoints
│       │   ├── DocumentsController.cs     # Upload/manage documents
│       │   └── HealthController.cs        # Health check
│       ├── Models/
│       │   ├── AzureSettings.cs           # Configuration POCOs
│       │   └── Models.cs                  # DTOs and search index schema
│       ├── Services/
│       │   ├── ChatOrchestrator.cs        # RAG pipeline orchestration
│       │   ├── DocumentIngestionService.cs # PDF parsing, chunking, embedding
│       │   ├── EmbeddingService.cs        # Azure OpenAI embedding client
│       │   └── SearchService.cs           # Azure AI Search operations
│       ├── Program.cs                     # App configuration & DI
│       ├── appsettings.json               # Azure resource configuration
│       └── RagApi.csproj                  # .NET 10 project file
│
└── frontend/
    └── src/
        ├── app/
        │   ├── components/
        │   │   ├── chat/                  # Chat interface
        │   │   ├── citation-panel/        # Source citation viewer
        │   │   ├── document-upload/       # File upload & doc management
        │   │   └── sidebar/               # Navigation sidebar
        │   ├── models/                    # TypeScript interfaces
        │   ├── services/                  # API service (HTTP + SSE)
        │   ├── app.component.ts           # Root component
        │   └── app.config.ts              # Angular providers
        ├── environments/                  # Environment configs
        ├── styles.scss                    # Global design system
        ├── main.ts                        # Bootstrap
        └── index.html                     # Entry HTML
```

---

## Production Deployment

For Azure App Service deployment:

```bash
# Build frontend
cd frontend && ng build --configuration production

# Copy dist to backend wwwroot
cp -r dist/rag-ui/browser/* ../backend/RagApi/wwwroot/

# Publish backend
cd ../backend/RagApi
dotnet publish -c Release -o ./publish

# Deploy to Azure App Service
az webapp deploy --resource-group <rg> --name <app> --src-path ./publish
```

---

## License

MIT
