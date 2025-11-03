# Credit OCR System

An intelligent document processing system that extracts structured data from credit documents using OCR (Optical Character Recognition) and Large Language Models (LLM). Built with FastAPI, Celery, and modern AI technologies.

## What We Built

A complete end-to-end document processing pipeline that:

- **Extracts text** from PDF credit documents using EasyOCR
- **Extracts structured fields** using LLM (Llama 3.1:8b via Ollama)
- **Processes documents asynchronously** using Celery workers
- **Stores documents and results** in blob storage and PostgreSQL
- **Provides a REST API** for document upload and status tracking
- **Offers a web interface** for easy document upload and results viewing
- **Visualizes OCR results** with bounding boxes overlaid on documents

## Features

### Document Processing
- **PDF Upload**: Upload credit documents via web interface or REST API
- **OCR Text Extraction**: Automatic text extraction with bounding box coordinates
- **LLM Field Extraction**: Intelligent extraction of structured fields (company name, address, amounts, dates, etc.)
- **Async Processing**: Background processing with Celery for scalability
- **Status Tracking**: Real-time status updates throughout the processing pipeline
- **Results Visualization**: View extracted text with bounding boxes overlaid on original documents

### System Components
- **FastAPI REST API**: Modern, async web framework with automatic API documentation
- **Web Interface**: Beautiful, responsive UI for document upload and results viewing
- **Document Management System (DMS)**: Metadata storage in PostgreSQL with blob storage for files
- **Celery Workers**: Distributed task processing for document pipeline
- **Health Monitoring**: System health checks for all components

## Architecture

The system follows a microservices architecture with the following components:

```
┌─────────────────┐
│   Web Browser   │
│  (User Interface)
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   FastAPI API   │ ◄─── Web Interface
│   (Port 8000)   │      API Endpoints
└────────┬────────┘
         │
         ├──────────────┐
         │              │
         ▼              ▼
┌─────────────────┐  ┌─────────────────┐
│  Celery Worker  │  │  Redis (Queue)  │
│  (Background)   │  │   (Port 6379)   │
└────────┬────────┘  └─────────────────┘
         │
         ├─────────────────────────────┐
         │                             │
         ▼                             ▼
┌─────────────────┐          ┌─────────────────┐
│  EasyOCR        │          │  Ollama LLM     │
│  (Text Extract) │          │  (Llama 3.1:8b) │
│                 │          │  (Port 11435)    │
└─────────────────┘          └─────────────────┘
         │                             │
         └──────────────┬──────────────┘
                        │
                        ▼
              ┌─────────────────┐
              │  Processing     │
              │  Pipeline       │
              └────────┬────────┘
                       │
         ┌─────────────┼─────────────┐
         │             │             │
         ▼             ▼             ▼
┌─────────────┐ ┌─────────────┐ ┌─────────────┐
│ PostgreSQL  │ │  Azurite    │ │  Storage    │
│ (Metadata)  │ │  (Blob)     │ │  (Results)  │
│ (Port 5432) │ │ (Port 10000)│ │             │
└─────────────┘ └─────────────┘ └─────────────┘
```

### Processing Pipeline

1. **Document Upload**: User uploads a PDF via web interface or API
2. **Storage**: Document stored in blob storage (Azurite/Azure Storage)
3. **OCR Processing**: 
   - PDF converted to images
   - EasyOCR extracts text with bounding boxes
   - Results normalized and stored
4. **LLM Field Extraction**:
   - OCR results sent to LLM (Ollama)
   - Structured fields extracted based on document configuration
   - Validation performed on extracted data
5. **Visualization**: OCR bounding boxes overlaid on document images
6. **Results**: Complete results available via API and web interface

## Technology Stack

- **Backend Framework**: FastAPI (Python)
- **Task Queue**: Celery with Redis
- **Database**: PostgreSQL 15
- **Blob Storage**: Azure Blob Storage (Azurite for local development)
- **OCR Engine**: EasyOCR
- **LLM**: Ollama with Llama 3.1:8b
- **Web Server**: Uvicorn
- **Containerization**: Docker & Docker Compose

## Getting Started

### Prerequisites

- Python 3.10+
- Docker and Docker Compose
- `uv` package manager (recommended) or `pip`

### Quick Start

The easiest way to start the system is using the provided startup script:

```bash
# Install dependencies
uv sync
# Or: pip install -e .

# Start the entire system (infrastructure + API + workers)
python start_credit_ocr.py
```

This script will:
1. Check prerequisites (Docker, Python)
2. Start all infrastructure services (PostgreSQL, Redis, Azurite, Ollama)
3. Wait for services to be healthy
4. Start Celery worker
5. Start FastAPI server
6. Wait for Ollama model to be ready

### Manual Setup

If you prefer to start services manually:

```bash
# 1. Start infrastructure services
docker-compose up -d postgres redis azurite ollama

# 2. Wait for services to be ready (check with docker-compose ps)

# 3. Start Celery worker (in a separate terminal)
celery -A src.celery_app worker --loglevel=info --concurrency=2

# 4. Start API server (in another terminal)
python run_api.py
# Or: uvicorn src.api.main:app --host 0.0.0.0 --port 8000 --reload
```

### Access Points

Once running, access the system at:

- **Web Interface**: http://localhost:8000/
- **API Documentation**: http://localhost:8000/docs
- **ReDoc API Docs**: http://localhost:8000/redoc
- **Health Check**: http://localhost:8000/api/v1/health

## API Endpoints

### Document Operations

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/v1/upload` | Upload a PDF document for processing |
| `GET` | `/api/v1/status/{document_id}` | Get processing status for a document |
| `GET` | `/api/v1/results/{document_id}` | Get complete processing results |
| `GET` | `/api/v1/documents` | List all documents with pagination |
| `GET` | `/api/v1/visualization/{document_id}` | Get visualization image with OCR overlays |

### System Operations

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/v1/health` | Health check for all system components |
| `GET` | `/docs` | Interactive API documentation (Swagger UI) |
| `GET` | `/redoc` | Alternative API documentation (ReDoc) |

## Processing Status

Documents go through the following statuses:

- **PENDING**: Document uploaded, waiting for processing
- **OCR_RUNNING**: OCR text extraction in progress
- **LLM_RUNNING**: LLM field extraction in progress
- **COMPLETED**: Processing complete, results available
- **FAILED**: Processing failed due to error

## Extracted Fields

The system extracts the following fields from credit documents:

- Company information (name, legal form, founding date)
- Business address and registration details
- Property information (type, name, address)
- Financial details (purchase price, requested amount, equity share)
- Loan terms (amount, term, monthly payment, interest rate)
- Additional metadata (construction year, total area, funding sources)

Field extraction is configurable via `config/document_types.conf`.

## Configuration

### System Configuration

System settings are configured in `config/credit-ocr-system.conf`:

- LLM endpoint and model name
- Database connection details
- Storage account configuration

### Document Type Configuration

Document field definitions are in `config/document_types.conf`:

- Expected fields for each document type
- Field descriptions and validation rules
- Extraction instructions for the LLM

### Environment Variables

The API can be configured using environment variables:

- `API_HOST`: Host to bind to (default: `0.0.0.0`)
- `API_PORT`: Port to bind to (default: `8000`)
- `DEBUG`: Enable debug mode (default: `False`)
- `IN_DOCKER`: Set to `1` when running in Docker

## Storage Structure

Documents and results are stored in blob storage with the following structure:

```
documents/
├── raw/              # Original uploaded PDFs
├── ocr/              # OCR processing results (JSON)
├── llm/              # LLM extraction results (JSON)
└── annotated/       # Visualization images (PNG)
```

Metadata is stored in PostgreSQL with information about:
- Document IDs, filenames, upload timestamps
- Processing status and timestamps
- Extraction jobs and their status

## Development

### Project Structure

```
credit-ocr-system/
├── src/
│   ├── api/          # FastAPI application and routes
│   ├── ocr/          # OCR processing (EasyOCR integration)
│   ├── llm/          # LLM field extraction
│   ├── dms/          # Document Management System
│   ├── storage/      # Blob storage operations
│   ├── tasks/        # Celery tasks
│   ├── integration/  # Processing pipeline orchestration
│   └── visualization/# OCR visualization generation
├── config/           # Configuration files
├── database/         # Database schemas
├── tests/            # Test suite
├── compose.yml       # Docker Compose configuration
├── pyproject.toml    # Python dependencies
└── start_credit_ocr.py # System startup script
```

### Running Tests

```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=src

# Run specific test file
pytest tests/test_api.py
```

## Docker Services

The system uses Docker Compose for infrastructure services:

- **postgres**: PostgreSQL 15 database for metadata
- **redis**: Redis server for Celery task queue
- **azurite**: Azure Storage emulator for blob storage
- **ollama**: Ollama server with Llama 3.1:8b model
- **celery-worker**: Celery worker container (optional, can run locally)

## Production Considerations

For production deployments:

1. Replace Azurite with actual Azure Blob Storage
2. Configure proper PostgreSQL connection pooling
3. Set up Redis persistence or use managed Redis service
4. Use managed Ollama or deploy LLM service separately
5. Configure proper security (authentication, HTTPS)
6. Set up monitoring and logging
7. Use environment variables for sensitive configuration
8. Consider horizontal scaling of Celery workers

## Troubleshooting

### Services Not Starting

- Check Docker is running: `docker ps`
- Check service logs: `docker-compose logs <service-name>`
- Verify ports are not in use: `lsof -i :8000` (or respective port)

### Model Not Loading

- Ollama model download can take several minutes on first run
- Check Ollama logs: `docker-compose logs ollama`
- Verify model is available: `curl http://localhost:11435/api/tags`

### Processing Errors

- Check Celery worker logs
- Verify all services are healthy: `GET /api/v1/health`
- Check document format is valid PDF

## License

This project is provided as-is for demonstration purposes.

## Contributing

This is a project-specific implementation. For modifications or extensions, please follow the existing code structure and patterns.

