# Document Management System

A modern document management system that enables users to store, organize, and intelligently search through various document types including PDFs, Word documents, and Excel files.

## Core Features

### 🔐 **User Authentication & Authorization**
- **User Registration & Login**: Secure user authentication system
- **Personal Storage**: Each user has isolated document storage
- **Access Control**: Users can only access their own documents
- **Session Management**: Secure login sessions with proper logout

### 📁 **Document Management**
- **Document-only Support**: Upload PDF, Word, Excel, and other document formats
- **Personal Storage**: Private document storage for each user
- **Hierarchical Organization**: Windows-like folder structure with drag & drop
- **Default Folders**: Pre-created folders (Life, Work, School)
- **Upload/Download**: Easy file upload and download functionality
- **Document Metadata**: Automatic extraction of document information

### 🔗 **Document Sharing**
- **Share by Link**: Generate shareable links for documents
- **Access Control**: Set permissions (view-only, download, etc.)
- **Link Expiration**: Optional time-limited sharing
- **Share Management**: Track and revoke shared documents

### 🔍 **Intelligent Search**
- **Personal Search**: Search within user's own documents
- **Shared Document Search**: Search documents shared with the user
- **Semantic Search**: AI-powered understanding of document content
- **Filter Options**: Search by document type, date, author, etc.

### 🤖 **AI Chatbot Assistant**
- **Document Q&A**: Ask questions about your documents
- **Contextual Answers**: Bot understands document content
- **Multi-document Queries**: Search across all accessible documents
- **Natural Language**: Chat in plain English about your documents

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

## User Flow & How It Works

### 1. **User Onboarding**
```
Register/Login → Personal Dashboard → Upload Documents
```

### 2. **Document Management Flow**
```
Upload Document → AI Processing → Vector Indexing → Personal Storage
```

### 3. **Sharing Workflow**
```
Select Document → Generate Share Link → Send to Recipient → Recipient Accesses
```

### 4. **Search & Discovery**
```
User Query → Search Personal + Shared Docs → AI Ranking → Results Display
```

### 5. **Chatbot Interaction**
```
User Question → AI Context Analysis → Document Search → Intelligent Answer
```

## Key User Scenarios

### **Scenario 1: Personal Document Management**
1. User logs in to their account
2. Uploads PDF contract to personal storage
3. AI processes and indexes document content
4. User can search "contract terms" and find the document
5. Chatbot can answer "What are the payment terms in my contract?"

### **Scenario 2: Document Sharing**
1. User selects a document to share
2. System generates a secure shareable link
3. User sends link to colleague
4. Colleague accesses document (view-only or download)
5. Both users can search and ask questions about the shared document

### **Scenario 3: Cross-Document Queries**
1. User has multiple documents (contracts, reports, emails)
2. User asks chatbot: "What are all the project deadlines mentioned in my documents?"
3. AI searches across all accessible documents
4. Returns comprehensive answer with document references

## 📂 **File System Structure**

### **User Root Directory**
Each user gets a personal root directory with the following default structure:

```
📁 User Root (/)
├── 📁 Life/
│   ├── 📄 personal_contracts.pdf
│   ├── 📄 insurance_documents.pdf
│   └── 📁 Health/
│       ├── 📄 medical_records.pdf
│       └── 📄 prescriptions.docx
├── 📁 Work/
│   ├── 📄 employment_contract.pdf
│   ├── 📄 project_proposals.docx
│   └── 📁 Reports/
│       ├── 📄 monthly_report.xlsx
│       └── 📄 quarterly_summary.pdf
├── 📁 School/
│   ├── 📄 assignments.docx
│   ├── 📄 research_papers.pdf
│   └── 📁 Certificates/
│       ├── 📄 degree_certificate.pdf
│       └── 📄 course_completion.pdf
└── 📁 Shared/ (documents shared with user)
    ├── 📄 shared_contract.pdf
    └── 📄 team_report.docx
```

### **Folder Management Features**
- **Create Folders**: Users can create custom folders anywhere in their hierarchy
- **Drag & Drop**: Intuitive file and folder organization
- **Rename/Move**: Easy folder and file management
- **Delete**: Safe deletion with confirmation
- **Breadcrumb Navigation**: Easy navigation through folder levels

### **Document Organization**
- **Auto-categorization**: Documents automatically sorted into appropriate default folders based on content analysis
- **Manual Organization**: Users can move documents to any folder
- **Smart Suggestions**: AI suggests optimal folder placement based on document content and context

## 🖥️ **User Interface Design**

### **File Manager Interface**
```
┌─────────────────────────────────────────────────────────────┐
│ 📁 My Documents                    🔍 Search...    👤 User │
├─────────────────────────────────────────────────────────────┤
│ 📁 Life    📁 Work    📁 School    📁 Shared              │
├─────────────────────────────────────────────────────────────┤
│ 📄 personal_contracts.pdf    📄 employment_contract.pdf     │
│ 📄 insurance_documents.pdf   📄 project_proposals.docx     │
│ 📁 Health/                   📁 Reports/                   │
│ 📁 Personal/                 📁 Projects/                  │
├─────────────────────────────────────────────────────────────┤
│ 📁 School Documents                                        │
│ 📄 assignments.docx    📄 research_papers.pdf              │
│ 📁 Certificates/       📁 Assignments/                     │
├─────────────────────────────────────────────────────────────┤
│ 📁 Shared Documents (3 items)                              │
│ 📄 shared_contract.pdf    📄 team_report.docx              │
└─────────────────────────────────────────────────────────────┘
```

### **Upload/Download Features**
- **Drag & Drop Upload**: Drag document files directly into folders
- **Bulk Upload**: Select multiple document files at once
- **Progress Indicators**: Real-time upload progress
- **Download Options**: Single file or bulk download
- **Document Preview**: In-browser preview for PDF, Word, Excel files
- **Supported Formats**: PDF, DOC, DOCX, XLS, XLSX, PPT, PPTX, TXT

### **Navigation Features**
- **Breadcrumb Trail**: Home > Documents > Projects
- **Back/Forward**: Browser-like navigation
- **Search Within Folder**: Search specific folder contents
- **View Options**: List view, grid view, detailed view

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
git clone https://github.com/dangviethung096/dms.git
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
