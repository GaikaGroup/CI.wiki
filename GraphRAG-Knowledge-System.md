# GraphRAG Knowledge System

The AI Tutor Platform implements a production-ready GraphRAG (Graph Retrieval-Augmented Generation) system that enables intelligent document understanding and contextual AI responses.

## Overview

GraphRAG combines knowledge graphs with vector embeddings to provide:
- **Semantic Search**: Find relevant content based on meaning, not just keywords
- **Cross-Document Understanding**: Connect related information across multiple materials
- **Persistent Storage**: Knowledge survives server restarts
- **Scalable Architecture**: Handles thousands of documents efficiently
- **Cost-Effective Options**: Choose between cloud and local embeddings

## What is GraphRAG?

Traditional RAG (Retrieval-Augmented Generation) retrieves relevant documents to augment AI responses. GraphRAG enhances this by:

1. **Creating Knowledge Graphs**: Documents are broken into chunks and connected based on relationships
2. **Vector Embeddings**: Each chunk gets a numerical representation capturing its semantic meaning
3. **Semantic Similarity**: Queries find relevant content using vector mathematics, not just keyword matching
4. **Relationship Traversal**: The system can follow connections between related concepts

### Example

**Without GraphRAG**:
```
User: "What are the prerequisites for this course?"
AI: [searches for keyword "prerequisites"]
Result: May miss related concepts like "required knowledge" or "background needed"
```

**With GraphRAG**:
```
User: "What are the prerequisites for this course?"
AI: [semantic search finds similar concepts]
Result: Finds "prerequisites", "required knowledge", "background", "prior experience"
       even if exact word "prerequisites" isn't used
```

## Architecture

### System Components

```
Document Upload
      ↓
OCR Processing (Tesseract.js + GPT-4 Vision)
      ↓
Text Chunking (500 chars, sentence boundaries)
      ↓
Knowledge Graph Nodes Creation
      ↓
Embedding Generation (OpenAI or Local)
      ↓
Vector Storage (PostgreSQL + pgvector)
      ↓
Relationship Detection
      ↓
Knowledge Graph Complete
      ↓
User Query → Semantic Search → Relevant Content → AI Response
```

### Core Services

#### 1. GraphRAGService
Main service for knowledge graph operations:
- Document processing pipeline
- Node and relationship management
- Query interface
- Material assignment control

#### 2. EmbeddingService
Vector embedding generation:
- OpenAI API integration
- Batch processing (100 texts per batch)
- Cost tracking and limits
- Multi-level caching
- Exponential backoff retry

#### 3. DatabaseStorageAdapter
PostgreSQL + pgvector storage:
- Persistent vector storage
- Semantic similarity search
- IVFFlat indexes for performance
- Query result caching (LRU)
- Automatic cleanup

#### 4. InMemoryStorageAdapter
Fallback storage:
- Keyword-based search
- No persistence (testing/development)
- Same interface as database adapter

#### 5. StorageAdapterFactory
Automatic adapter selection:
- Runtime pgvector detection
- Configuration-based selection
- Graceful degradation

#### 6. MigrationService
Data migration utilities:
- In-memory to database migration
- Verification and rollback
- Backup creation

## Knowledge Graph Structure

### Nodes

Each document chunk becomes a node:

```javascript
{
  id: "cuid",
  materialId: "material_123",
  courseId: "course_456",
  content: "Photosynthesis is the process...",
  chunkIndex: 0,
  metadata: {
    pageNumber: 1,
    section: "Introduction",
    documentType: "pdf"
  },
  embedding: [0.123, -0.456, ...],  // 1536 dimensions
  createdAt: "2024-11-22T10:00:00Z"
}
```

### Relationships

Nodes are connected by relationships:

**Sequential**: Chunks in order within a document
```javascript
{
  sourceNodeId: "node_1",
  targetNodeId: "node_2",
  relationshipType: "sequential",
  weight: 1.0
}
```

**Cross-Material**: Similar content across documents
```javascript
{
  sourceNodeId: "node_from_doc1",
  targetNodeId: "node_from_doc2",
  relationshipType: "similar_content",
  weight: 0.85  // Similarity score
}
```

**Reference**: Explicit citations
```javascript
{
  sourceNodeId: "node_citing",
  targetNodeId: "node_cited",
  relationshipType: "references",
  weight: 1.0
}
```

### Embeddings

Vector embeddings capture semantic meaning:

**Dimensions**: 384, 768, or 1536 (depending on model)
**Format**: Array of floating-point numbers
**Storage**: PostgreSQL with pgvector extension
**Similarity**: Cosine distance (0 = identical, 2 = opposite)

## Embedding Providers

### OpenAI (Recommended for Production)

**Model**: text-embedding-3-small
**Dimensions**: 1536
**Cost**: $0.02 per 1M tokens
**Quality**: ⭐⭐⭐⭐⭐
**Setup Time**: 2 minutes

```bash
# .env configuration
EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIMENSIONS=1536
OPENAI_API_KEY=sk-your-key-here
```

**Pros**:
- Best quality embeddings
- Fast API response
- Reliable service
- Easy integration

**Cons**:
- Costs money (though minimal)
- Requires internet connection
- API rate limits

### Sentence-Transformers (Local, Zero Cost)

**Model**: all-MiniLM-L6-v2 or all-mpnet-base-v2
**Dimensions**: 384 or 768
**Cost**: $0 (runs locally)
**Quality**: ⭐⭐⭐⭐
**Setup Time**: 15 minutes

```bash
# Setup
npm run graphrag:setup-local
# Choose option 2: Sentence-Transformers

# .env configuration
EMBEDDING_PROVIDER=local
EMBEDDING_MODEL=all-MiniLM-L6-v2
EMBEDDING_DIMENSIONS=384
```

**Pros**:
- Zero cost
- No API limits
- Privacy (data stays local)
- Good quality

**Cons**:
- Requires Python setup
- Slower than API
- Uses local resources

### Ollama (Local, Zero Cost)

**Model**: nomic-embed-text
**Dimensions**: 768
**Cost**: $0 (runs locally)
**Quality**: ⭐⭐⭐⭐
**Setup Time**: 5 minutes

```bash
# Setup
ollama pull nomic-embed-text

# .env configuration
EMBEDDING_PROVIDER=local
EMBEDDING_MODEL=nomic-embed-text
EMBEDDING_DIMENSIONS=768
OLLAMA_API_URL=http://localhost:11434
```

**Pros**:
- Zero cost
- Easy setup (if Ollama installed)
- Good quality
- Fast local processing

**Cons**:
- Requires Ollama running
- Uses local resources
- Limited to Ollama models

## Cost Analysis

### OpenAI Costs

**Example: 3,000 page textbook**

Assumptions:
- 500 words per page
- 1.3 tokens per word
- 3,000 pages × 500 words × 1.3 = 1,950,000 tokens

**One-time embedding cost**:
```
1,950,000 tokens × $0.02 / 1M tokens = $39.00
```

**Annual query cost** (estimated):
- 1,000 queries/month
- 50 tokens per query
- 50,000 tokens/month × 12 = 600,000 tokens/year

```
600,000 tokens × $0.02 / 1M tokens = $12.00/year
```

**Total first year**: $39 + $12 = $51
**Subsequent years**: $12/year

### Local Models (Sentence-Transformers or Ollama)

**Cost**: $0
**Hardware**: Uses existing server resources
**Recommended for**: Large deployments, privacy-sensitive applications

## Storage Options

### Database Storage (pgvector)

**Features**:
- Persistent across restarts
- Scales to 10,000+ nodes
- Semantic similarity search
- IVFFlat indexes for speed
- Query result caching

**Performance**:
- Query latency: <500ms (95th percentile)
- Index creation: Automatic at >1,000 nodes
- Memory usage: Minimal (data in database)

**Setup**:
```bash
# Install pgvector
brew install pgvector  # macOS
# or follow: https://github.com/pgvector/pgvector

# Enable in database
psql ai_tutor_platform
CREATE EXTENSION IF NOT EXISTS vector;

# Configure
USE_PGVECTOR=true
```

### In-Memory Storage (Fallback)

**Features**:
- Automatic fallback when pgvector unavailable
- Keyword-based search
- No persistence
- Suitable for development/testing

**Performance**:
- Query latency: <100ms
- Memory usage: Proportional to graph size
- No indexes needed

**Activation**:
Automatically used when pgvector is not available or:
```bash
USE_PGVECTOR=false
```

## Document Processing Pipeline

### 1. Upload

Supported formats:
- PDF documents
- Images (JPG, PNG)
- Text files

Size limit: 10MB per file

### 2. OCR Processing

**For Images**:
- Tesseract.js for text extraction
- GPT-4 Vision for visual understanding
- Automatic model selection

**For PDFs**:
- PDF.js for text extraction
- Page-by-page processing
- Metadata preservation

### 3. Text Chunking

**Strategy**: Sentence-based chunking
**Size**: 500 characters (configurable)
**Boundaries**: Respects sentence endings
**Overlap**: Optional overlap for context

Example:
```
Original: "Photosynthesis is the process by which plants convert light energy into chemical energy. This process occurs in chloroplasts. Chloroplasts contain chlorophyll, which absorbs light."

Chunks:
1. "Photosynthesis is the process by which plants convert light energy into chemical energy."
2. "This process occurs in chloroplasts."
3. "Chloroplasts contain chlorophyll, which absorbs light."
```

### 4. Embedding Generation

**Batch Processing**:
- 100 texts per batch
- Parallel processing
- Progress tracking

**Caching**:
- Embedding cache (in-memory)
- Database deduplication
- Reduces API calls

**Error Handling**:
- Exponential backoff (3 retries)
- Graceful degradation
- Detailed error logging

### 5. Storage

**Database Storage**:
```sql
INSERT INTO knowledge_graph_nodes (
  material_id,
  course_id,
  content,
  chunk_index,
  embedding,
  metadata
) VALUES (...);
```

**Relationship Creation**:
```sql
INSERT INTO knowledge_graph_relationships (
  source_node_id,
  target_node_id,
  relationship_type,
  weight
) VALUES (...);
```

## Querying the Knowledge Graph

### Semantic Search

**Query Process**:
1. User asks question
2. Question is embedded (same model as documents)
3. Vector similarity search finds relevant nodes
4. Results ranked by similarity score
5. Top results returned to AI for context

**Example**:
```javascript
// User query
const query = "What are the main concepts in photosynthesis?";

// Embed query
const queryEmbedding = await embeddingService.generateEmbedding(query);

// Search knowledge graph
const results = await graphRAGService.searchKnowledgeGraph({
  courseId: "course_123",
  queryEmbedding,
  limit: 10,
  similarityThreshold: 0.5
});

// Results
[
  {
    content: "Photosynthesis is the process...",
    similarity: 0.92,
    metadata: { pageNumber: 1, section: "Introduction" }
  },
  {
    content: "Chloroplasts contain chlorophyll...",
    similarity: 0.87,
    metadata: { pageNumber: 2, section: "Cell Structure" }
  },
  ...
]
```

### Similarity Threshold

**Default**: 0.5 (50% similar)
**Range**: 0.0 to 1.0
**Recommendation**:
- 0.7-1.0: Very similar (strict)
- 0.5-0.7: Moderately similar (balanced)
- 0.3-0.5: Loosely similar (broad)

Configure in `.env`:
```bash
GRAPHRAG_SIMILARITY_THRESHOLD=0.5
```

### Result Caching

**LRU Cache**:
- Size: 100 queries (configurable)
- TTL: 5 minutes (configurable)
- Hit rate: >80% for common queries

**Configuration**:
```bash
GRAPHRAG_CACHE_SIZE=100
GRAPHRAG_CACHE_TTL=300000  # 5 minutes in ms
```

## Material Assignment

Control which AI agents can access which materials:

```javascript
// Assign material to agent
await graphRAGService.assignMaterialToAgent({
  courseId: "course_123",
  agentId: "agent_456",
  materialId: "material_789"
});

// Query with agent context
const results = await graphRAGService.searchForAgent({
  courseId: "course_123",
  agentId: "agent_456",
  query: "photosynthesis",
  limit: 10
});
// Only returns results from assigned materials
```

## Performance Optimization

### IVFFlat Indexes

Automatically created when knowledge graph has >1,000 nodes:

```sql
CREATE INDEX ON knowledge_graph_nodes 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);
```

**Benefits**:
- 10-100x faster queries
- Scales to millions of vectors
- Automatic maintenance

### Batch Operations

**Embedding Generation**:
```javascript
// Batch 100 texts at once
const embeddings = await embeddingService.generateEmbeddingsBatch(texts);
```

**Node Insertion**:
```javascript
// Insert multiple nodes in transaction
await prisma.$transaction(async (tx) => {
  await tx.knowledgeGraphNode.createMany({ data: nodes });
});
```

### Query Optimization

**Limit Results**:
```bash
GRAPHRAG_MAX_RESULTS=10  # Return top 10 matches
```

**Use Caching**:
```bash
GRAPHRAG_CACHE_TTL=300000  # Cache for 5 minutes
```

**Adjust Threshold**:
```bash
GRAPHRAG_SIMILARITY_THRESHOLD=0.6  # Higher = stricter
```

## Monitoring and Health

### Health Check

```bash
npm run graphrag:health
```

Checks:
- ✅ pgvector extension installed
- ✅ Embedding service available
- ✅ Storage adapter functional
- ✅ Cache operational

### Statistics

```bash
npm run graphrag:stats
```

Shows:
- Total nodes in knowledge graph
- Total relationships
- Nodes per course
- Embedding coverage
- Cache hit rate
- Query performance

### Admin Dashboard

Access at `/admin/graphrag`:
- Knowledge graph visualization
- Token usage tracking
- Cost monitoring
- Performance metrics
- Error logs

## Migration

### From In-Memory to Database

```bash
# Dry run (preview changes)
npm run graphrag:migrate:dry-run

# Actual migration
npm run graphrag:migrate
```

**Process**:
1. Backup current data
2. Create database nodes
3. Generate embeddings
4. Create relationships
5. Verify integrity
6. Switch to database storage

**Rollback**:
```bash
# Restore from backup if needed
npm run db:restore
```

## Configuration Reference

### Environment Variables

```bash
# Embedding Provider
EMBEDDING_PROVIDER=openai          # or "local"
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIMENSIONS=1536          # 384, 768, or 1536
EMBEDDING_BATCH_SIZE=100
EMBEDDING_MONTHLY_LIMIT=1000000    # Token limit

# Storage
USE_PGVECTOR=true                  # Enable pgvector
DATABASE_URL=postgresql://...

# Search
GRAPHRAG_SIMILARITY_THRESHOLD=0.5  # 0.0 to 1.0
GRAPHRAG_MAX_RESULTS=10            # Max results per query

# Caching
GRAPHRAG_CACHE_TTL=300000          # 5 minutes
GRAPHRAG_CACHE_SIZE=100            # LRU cache size

# OpenAI (if using OpenAI embeddings)
OPENAI_API_KEY=sk-your-key-here

# Ollama (if using Ollama embeddings)
OLLAMA_API_URL=http://localhost:11434
```

## Troubleshooting

### pgvector Not Available

**Symptom**: System falls back to in-memory storage

**Solution**:
```bash
# Install pgvector
brew install pgvector  # macOS
# or follow: https://github.com/pgvector/pgvector

# Enable extension
psql ai_tutor_platform
CREATE EXTENSION IF NOT EXISTS vector;
\q

# Restart application
npm run dev
```

### Embedding API Errors

**Symptom**: "Failed to generate embeddings"

**Solutions**:
1. Check API key: `echo $OPENAI_API_KEY`
2. Verify API limits not exceeded
3. Check internet connection
4. Try local embeddings instead

### Slow Queries

**Symptom**: Queries take >1 second

**Solutions**:
1. Check if IVFFlat indexes created (>1,000 nodes)
2. Reduce `GRAPHRAG_MAX_RESULTS`
3. Increase `GRAPHRAG_SIMILARITY_THRESHOLD`
4. Enable query caching

### High Memory Usage

**Symptom**: Application uses excessive RAM

**Solutions**:
1. Use database storage (not in-memory)
2. Reduce cache size: `GRAPHRAG_CACHE_SIZE=50`
3. Clear old knowledge graphs
4. Restart application

## Best Practices

### Document Preparation

1. **Clean Text**: Remove headers, footers, page numbers
2. **Consistent Format**: Use same format for similar documents
3. **Logical Structure**: Organize content hierarchically
4. **Metadata**: Include page numbers, sections, authors

### Embedding Strategy

1. **Choose Provider**: OpenAI for quality, local for cost
2. **Set Limits**: Configure monthly token limits
3. **Monitor Usage**: Track costs in admin dashboard
4. **Cache Aggressively**: Enable caching for common queries

### Query Optimization

1. **Specific Questions**: More specific = better results
2. **Adjust Threshold**: Tune similarity threshold per use case
3. **Limit Results**: Don't retrieve more than needed
4. **Use Agent Context**: Assign materials to specific agents

### Maintenance

1. **Regular Backups**: Backup database before migrations
2. **Monitor Performance**: Check query latency regularly
3. **Update Indexes**: Rebuild indexes if performance degrades
4. **Clean Old Data**: Remove unused knowledge graphs

## Future Enhancements

Planned improvements:
- [ ] Multi-modal embeddings (images, audio)
- [ ] Advanced relationship inference
- [ ] Real-time knowledge graph updates
- [ ] Federated knowledge graphs
- [ ] Knowledge graph visualization UI
- [ ] Automatic entity extraction
- [ ] Temporal knowledge tracking

---

*Last updated: November 22, 2025*  
*Platform Version: 1.1.0*

**Related Documentation**:
- [Document Processing](Document-Processing)
- [API Reference](API-Reference)
- [Performance Optimization](Performance-Optimization)
- [Admin Guide](Admin-Guide)
