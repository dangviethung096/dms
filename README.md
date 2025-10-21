# Document Management System

A modern document management system that enables users to store, organize, and intelligently search through various document types including PDFs, Word documents, and Excel files.

## Features

- **Document Storage**: Upload and store documents in multiple formats (PDF, Word, Excel)
- **Intelligent Search**: Advanced search capabilities powered by vector database technology
- **AI-Powered Chat Interface**: Interactive chatbot for natural language document queries
- **Vector Database Integration**: Efficient storage and retrieval of document embeddings for fast semantic search

## Tech Stack

### Backend
- **Framework**: Gin (Go) - High-performance web framework
- **Database**: PostgreSQL + GORM - Relational database for metadata
- **Vector Database**: Qdrant - Vector database for semantic search
- **Storage**: MinIO - S3-compatible object storage
- **AI Integration**: OpenAI API + local embeddings

### Frontend
- **Framework**: React + TypeScript
- **Styling**: Tailwind CSS
- **Build Tool**: Vite

### Infrastructure
- **Containerization**: Docker + Docker Compose
- **Development**: Local MinIO + Qdrant setup
- **Production**: Self-hosted on company servers

## How It Works

Users can upload documents to the server, where they are processed and stored using vector database technology. The system's AI chatbot interface allows for natural language queries to quickly find and retrieve relevant documents from your collection.

### Architecture Overview

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Backend       │    │   Storage       │
│   React + TS    │◄──►│   Gin + Go      │◄──►│   MinIO         │
└─────────────────┘    └─────────────────┘    └─────────────────┘
                              │
                              ▼
                       ┌─────────────────┐
                       │   Databases     │
                       │ PostgreSQL      │
                       │ Qdrant (Vector) │
                       └─────────────────┘
```

## Development Setup

### Prerequisites
- Go 1.24+
- Node.js 18+
- Docker & Docker Compose
- Git

### Quick Start
```bash
# Clone repository
git clone https://github.com/dangviethung096/document_management_system.git
cd dms

# Start services with Docker Compose
docker-compose up -d

# Install dependencies
npm install
go mod tidy

# Run development server
npm run dev
go run cmd/server/main.go
```
