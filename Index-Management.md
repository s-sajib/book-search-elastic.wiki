# Index Management & Mappings

## Index Creation with Mappings
```typescript
// app/api/setup/route.ts
await client.indices.create({
  index: BOOKS_INDEX,
  body: {
    mappings: {
      properties: {
        title: { type: "text" },        // Full-text search
        author: { type: "text" },       // Full-text search
        genre: { type: "keyword" },     // Exact match, aggregations
        publishYear: { type: "integer" }, // Numeric operations
        description: { type: "text" },  // Full-text search
        rating: { type: "float" },      // Decimal precision
        price: { type: "float" },       // Decimal precision
      },
    },
  },
});
```

## Field Types Explained

### Text Fields
- **Purpose**: Full-text search with analysis
- **Features**: Tokenization, stemming, case-folding
- **Use Cases**: Titles, descriptions, content
- **Example**: "The Great Gatsby" → ["the", "great", "gatsby"]

### Keyword Fields
- **Purpose**: Exact matching and aggregations
- **Features**: No analysis, exact values
- **Use Cases**: Categories, IDs, filters
- **Example**: "Science Fiction" remains as single term

### Numeric Fields
- **Types**: `integer`, `float`, `double`, `long`
- **Features**: Range queries, sorting, aggregations
- **Use Cases**: Years, ratings, prices

## Analytics Index Mapping
```typescript
// app/api/analytics/route.ts
mappings: {
  properties: {
    type: { type: "keyword" },           // Event type classification
    query: {
      type: "text",                      // Searchable queries
      fields: {
        keyword: { type: "keyword" },    // Exact query aggregations
      },
    },
    results_count: { type: "integer" },  // Numeric analytics
    search_time: { type: "float" },      // Performance metrics
    timestamp: { type: "date" },         // Time-series data
    user_agent: { type: "keyword" },     // User tracking
    ip: { type: "ip" },                  // Geographic analysis
  },
}
```

**Multi-Field Pattern:**
- `query.text`: Analyzed for searching within queries
- `query.keyword`: Exact match for grouping identical queries