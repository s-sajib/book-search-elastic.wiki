# Elasticsearch Setup & Configuration

## Docker Configuration
```bash
docker run -d \
  --name elasticsearch \
  -p 9200:9200 \
  -e "discovery.type=single-node" \
  -e "xpack.security.enabled=false" \
  elasticsearch:9.1.2
```

**Configuration Breakdown:**
- `single-node`: Simplified cluster setup for development
- `xpack.security.enabled=false`: Disables authentication for local development
- Port `9200`: Standard Elasticsearch HTTP API port

## Client Configuration
```typescript
// lib/elasticsearch.ts
import { Client } from "@elastic/elasticsearch";

export const client = new Client({
  node: process.env.ELASTICSEARCH_URL!,  // http://localhost:9200
});

export const BOOKS_INDEX = "books";
```

**Key Concepts:**
- **Node**: Elasticsearch instance endpoint
- **Client**: JavaScript interface for Elasticsearch operations
- **Index**: Container for documents (similar to database table)