# Project Architecture

## System Overview

The Book Search project demonstrates a modern full-text search implementation using Elasticsearch with Next.js.

### Technology Stack

- **Frontend**: Next.js 14 with App Router
- **Search Engine**: Elasticsearch 9.1.2  
- **Runtime**: Node.js with TypeScript
- **Containerization**: Docker for Elasticsearch
- **API**: RESTful endpoints with Next.js API routes

### Architecture Diagram

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Next.js App   │────│   API Routes    │────│  Elasticsearch  │
│   (Frontend)    │    │   (Backend)     │    │    (Search)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
    ┌─────────┐              ┌─────────┐           ┌─────────────┐
    │ React   │              │ Express │           │   Indices   │
    │ Components│             │ Handlers│           │   - books   │
    └─────────┘              └─────────┘           │ - analytics │
                                                   └─────────────┘
```

### Key Features

- **Full-text Search**: Multi-field search with relevance scoring
- **Filtering**: Genre, price range, and publication year filters  
- **Analytics**: Search behavior tracking and metrics
- **Auto-completion**: Real-time search suggestions
- **Responsive Design**: Mobile-first UI implementation

### Data Flow

1. **Search Request**: User enters search query in React frontend
2. **API Processing**: Next.js API route receives and validates request
3. **Elasticsearch Query**: Formatted query sent to Elasticsearch
4. **Results Processing**: Search results formatted and returned
5. **Analytics Tracking**: Search metrics logged for analysis