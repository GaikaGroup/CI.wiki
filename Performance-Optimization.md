# Performance Optimization

Best practices and techniques for optimizing the AI Tutor Platform.

## Performance Goals

- **Page Load**: < 2 seconds
- **API Response**: < 500ms (95th percentile)
- **Voice Interaction**: < 8 seconds end-to-end
- **Database Queries**: < 100ms
- **Memory Usage**: < 512MB per instance

## Frontend Optimization

### Code Splitting

**Route-Based Splitting**:
```javascript
// Automatic with SvelteKit
// Each route is a separate chunk
src/routes/
├── +page.svelte        // Home chunk
├── admin/+page.svelte  // Admin chunk
└── learn/+page.svelte  // Learn chunk
```

**Dynamic Imports**:
```javascript
// Lazy load heavy components
const HeavyComponent = await import('$lib/components/HeavyComponent.svelte');

// Conditional loading
if (needsFeature) {
  const { FeatureModule } = await import('$lib/modules/feature');
}
```

### Asset Optimization

**Image Optimization**:
```svelte
<script>
  // Use appropriate formats
  const imageSrc = '/images/avatar.webp';  // WebP for modern browsers
  const fallback = '/images/avatar.png';   // PNG fallback
</script>

<picture>
  <source srcset={imageSrc} type="image/webp">
  <img src={fallback} alt="Avatar" loading="lazy">
</picture>
```

**Bundle Size**:
```javascript
// vite.config.js
export default {
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'vendor': ['svelte'],
          'ai': ['$lib/modules/llm'],
          'voice': ['$lib/modules/chat/voice']
        }
      }
    }
  }
};
```

### Caching Strategy

**Browser Caching**:
```javascript
// Static assets
Cache-Control: public, max-age=31536000, immutable

// API responses
Cache-Control: private, max-age=300

// No cache for dynamic content
Cache-Control: no-cache, no-store, must-revalidate
```

**Service Worker** (optional):
```javascript
// sw.js
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request).then((response) => {
      return response || fetch(event.request);
    })
  );
});
```

## Backend Optimization

### Database Optimization

**Indexes**:
```sql
-- Add indexes for frequently queried columns
CREATE INDEX idx_sessions_user_updated 
ON sessions(user_id, updated_at DESC);

CREATE INDEX idx_messages_session_created 
ON messages(session_id, created_at);

CREATE INDEX idx_courses_language_status 
ON courses(language, status);

-- Analyze query performance
EXPLAIN ANALYZE 
SELECT * FROM sessions 
WHERE user_id = 'user_123' 
ORDER BY updated_at DESC 
LIMIT 20;
```

**Query Optimization**:
```javascript
// ✅ Good: Select only needed fields
const user = await prisma.user.findUnique({
  where: { id },
  select: { id: true, email: true, firstName: true }
});

// ❌ Bad: Select all fields
const user = await prisma.user.findUnique({
  where: { id }
});

// ✅ Good: Use pagination
const sessions = await prisma.session.findMany({
  take: 20,
  skip: page * 20,
  orderBy: { updatedAt: 'desc' }
});

// ❌ Bad: Load all records
const sessions = await prisma.session.findMany();
```

**Connection Pooling**:
```bash
# .env
DATABASE_URL="postgresql://user:pass@host:5432/db?connection_limit=10&pool_timeout=20"
```

**Batch Operations**:
```javascript
// ✅ Good: Batch insert
await prisma.knowledgeGraphNode.createMany({
  data: nodes
});

// ❌ Bad: Individual inserts
for (const node of nodes) {
  await prisma.knowledgeGraphNode.create({ data: node });
}
```

### API Optimization

**Response Compression**:
```javascript
// Enable gzip compression
import compression from 'compression';
app.use(compression());
```

**Streaming Responses**:
```javascript
// Stream large responses
export async function GET() {
  const stream = new ReadableStream({
    async start(controller) {
      for await (const chunk of dataSource) {
        controller.enqueue(chunk);
      }
      controller.close();
    }
  });

  return new Response(stream);
}
```

**Caching**:
```javascript
// In-memory cache
const cache = new Map();

async function getCachedData(key, fetchFn, ttl = 300000) {
  const cached = cache.get(key);
  
  if (cached && Date.now() - cached.timestamp < ttl) {
    return cached.data;
  }

  const data = await fetchFn();
  cache.set(key, { data, timestamp: Date.now() });
  
  return data;
}

// Usage
const courses = await getCachedData(
  'courses:active',
  () => prisma.course.findMany({ where: { status: 'active' } }),
  300000  // 5 minutes
);
```

## GraphRAG Optimization

### Vector Search Performance

**IVFFlat Indexes**:
```sql
-- Create vector index for fast similarity search
CREATE INDEX ON knowledge_graph_nodes 
USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);

-- Analyze index usage
EXPLAIN ANALYZE
SELECT id, content, 
  1 - (embedding <=> '[0.1, 0.2, ...]'::vector) as similarity
FROM knowledge_graph_nodes
WHERE course_id = 'course_123'
ORDER BY embedding <=> '[0.1, 0.2, ...]'::vector
LIMIT 10;
```

**Query Optimization**:
```javascript
// ✅ Good: Limit results and use threshold
const results = await searchKnowledgeGraph({
  query,
  limit: 10,
  similarityThreshold: 0.5
});

// ❌ Bad: No limits
const results = await searchKnowledgeGraph({ query });
```

### Embedding Caching

**Multi-Level Cache**:
```javascript
class EmbeddingCache {
  constructor() {
    this.memoryCache = new Map();
    this.maxSize = 1000;
  }

  async get(text) {
    // Check memory cache
    if (this.memoryCache.has(text)) {
      return this.memoryCache.get(text);
    }

    // Check database cache
    const cached = await prisma.embeddingCache.findUnique({
      where: { text }
    });

    if (cached) {
      this.memoryCache.set(text, cached.embedding);
      return cached.embedding;
    }

    return null;
  }

  async set(text, embedding) {
    // Store in memory
    if (this.memoryCache.size >= this.maxSize) {
      const firstKey = this.memoryCache.keys().next().value;
      this.memoryCache.delete(firstKey);
    }
    this.memoryCache.set(text, embedding);

    // Store in database
    await prisma.embeddingCache.upsert({
      where: { text },
      create: { text, embedding },
      update: { embedding }
    });
  }
}
```

**Batch Processing**:
```javascript
// ✅ Good: Batch embeddings
const embeddings = await generateEmbeddingsBatch(texts, 100);

// ❌ Bad: Individual requests
for (const text of texts) {
  await generateEmbedding(text);
}
```

## Voice System Optimization

### Audio Buffer Management

**Efficient Buffering**:
```javascript
class AudioBufferManager {
  constructor() {
    this.maxBuffers = 5;
    this.buffers = [];
  }

  async bufferAudio(audioBlob) {
    // Limit buffer size
    if (this.buffers.length >= this.maxBuffers) {
      this.buffers.shift();  // Remove oldest
    }

    // Decode audio
    const audioContext = new AudioContext();
    const arrayBuffer = await audioBlob.arrayBuffer();
    const audioBuffer = await audioContext.decodeAudioData(arrayBuffer);

    this.buffers.push(audioBuffer);
  }

  cleanup() {
    this.buffers = [];
  }
}
```

### Parallel TTS Synthesis

**Concurrent Processing**:
```javascript
class StreamingTTSCoordinator {
  constructor() {
    this.maxParallel = 3;
    this.queue = [];
    this.active = 0;
  }

  async synthesize(sentences) {
    const promises = [];

    for (const sentence of sentences) {
      if (this.active >= this.maxParallel) {
        await Promise.race(promises);
      }

      const promise = this.synthesizeSentence(sentence)
        .finally(() => this.active--);

      this.active++;
      promises.push(promise);
    }

    await Promise.all(promises);
  }
}
```

## Memory Management

### Garbage Collection

**Cleanup Strategies**:
```javascript
// Clear references
function cleanup() {
  audioBuffers = null;
  cachedData = null;
  eventListeners.forEach(listener => listener.remove());
}

// Use WeakMap for automatic cleanup
const cache = new WeakMap();
cache.set(object, data);  // Automatically cleaned when object is GC'd
```

**Memory Monitoring**:
```javascript
function checkMemoryUsage() {
  const usage = process.memoryUsage();
  
  console.log({
    rss: `${Math.round(usage.rss / 1024 / 1024)}MB`,
    heapUsed: `${Math.round(usage.heapUsed / 1024 / 1024)}MB`,
    heapTotal: `${Math.round(usage.heapTotal / 1024 / 1024)}MB`
  });

  if (usage.heapUsed > 512 * 1024 * 1024) {
    console.warn('High memory usage detected');
    performCleanup();
  }
}
```

## Monitoring and Profiling

### Performance Monitoring

**API Response Times**:
```javascript
function measurePerformance(fn, label) {
  return async (...args) => {
    const start = performance.now();
    const result = await fn(...args);
    const duration = performance.now() - start;

    console.log(`[Performance] ${label}: ${duration.toFixed(2)}ms`);

    return result;
  };
}

// Usage
const getCourses = measurePerformance(
  CourseService.getAllCourses,
  'Get All Courses'
);
```

**Database Query Profiling**:
```javascript
// Enable Prisma query logging
const prisma = new PrismaClient({
  log: [
    { emit: 'event', level: 'query' }
  ]
});

prisma.$on('query', (e) => {
  console.log(`Query: ${e.query}`);
  console.log(`Duration: ${e.duration}ms`);
});
```

### Performance Metrics

**Key Metrics to Track**:
```javascript
const metrics = {
  apiResponseTime: [],
  databaseQueryTime: [],
  voiceInteractionTime: [],
  memoryUsage: [],
  cpuUsage: []
};

function recordMetric(type, value) {
  metrics[type].push({
    value,
    timestamp: Date.now()
  });

  // Keep only last 1000 entries
  if (metrics[type].length > 1000) {
    metrics[type].shift();
  }
}

function getMetricStats(type) {
  const values = metrics[type].map(m => m.value);
  return {
    avg: values.reduce((a, b) => a + b, 0) / values.length,
    p95: percentile(values, 95),
    p99: percentile(values, 99),
    max: Math.max(...values)
  };
}
```

## Load Testing

### Testing Tools

**Artillery**:
```yaml
# load-test.yml
config:
  target: 'http://localhost:5173'
  phases:
    - duration: 60
      arrivalRate: 10
      name: "Warm up"
    - duration: 120
      arrivalRate: 50
      name: "Sustained load"

scenarios:
  - name: "Chat interaction"
    flow:
      - post:
          url: "/api/chat"
          json:
            message: "What is photosynthesis?"
            sessionId: "test-session"
```

**k6**:
```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  stages: [
    { duration: '1m', target: 50 },
    { duration: '3m', target: 100 },
    { duration: '1m', target: 0 }
  ]
};

export default function() {
  const res = http.post('http://localhost:5173/api/chat', 
    JSON.stringify({
      message: 'Test message',
      sessionId: 'test'
    }),
    { headers: { 'Content-Type': 'application/json' } }
  );

  check(res, {
    'status is 200': (r) => r.status === 200,
    'response time < 500ms': (r) => r.timings.duration < 500
  });

  sleep(1);
}
```

## Best Practices

### Development

- Profile before optimizing
- Measure actual performance
- Focus on bottlenecks
- Use production-like data
- Test under load

### Database

- Add indexes for queries
- Use connection pooling
- Batch operations
- Limit result sets
- Cache frequent queries

### API

- Enable compression
- Use streaming for large responses
- Implement caching
- Rate limit requests
- Optimize payload size

### Frontend

- Code splitting
- Lazy loading
- Image optimization
- Minimize bundle size
- Cache static assets

### Monitoring

- Track key metrics
- Set up alerts
- Regular profiling
- Load testing
- Performance budgets

## Performance Checklist

### Development

- [ ] Profile code regularly
- [ ] Optimize database queries
- [ ] Implement caching
- [ ] Use code splitting
- [ ] Optimize images
- [ ] Minimize bundle size
- [ ] Enable compression

### Production

- [ ] Enable CDN
- [ ] Configure caching
- [ ] Set up monitoring
- [ ] Optimize database
- [ ] Use connection pooling
- [ ] Enable HTTP/2
- [ ] Implement rate limiting

### Monitoring

- [ ] Track response times
- [ ] Monitor memory usage
- [ ] Log slow queries
- [ ] Set up alerts
- [ ] Regular load testing
- [ ] Performance budgets
- [ ] User experience metrics

---

**Related Documentation**:
- [Architecture Overview](Architecture-Overview)
- [Database Schema](Database-Schema)
- [Deployment Guide](Deployment-Guide)
