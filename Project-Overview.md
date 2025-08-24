# Project Overview

## Architecture
- **Frontend**: Next.js 15 with App Router
- **Search Engine**: Elasticsearch 9.1.2
- **Data Model**: Books with full-text search capabilities
- **Features**: Search, filtering, analytics, auto-completion

## Data Structure
```typescript
interface Book {
  id: string;
  title: string;
  author: string;
  genre: string[];  // Array for multiple genres
  publishYear: number;
  description: string;
  rating: number;    // 0-5 scale
  price: number;     // USD
}
```