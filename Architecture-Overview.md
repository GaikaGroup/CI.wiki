# Architecture Overview

Complete system architecture and design documentation for the AI Tutor Platform.

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐         │
│  │   Browser    │  │    Mobile    │  │   Desktop    │         │
│  │  (SvelteKit) │  │   (Future)   │  │   (Future)   │         │
│  └──────────────┘  └──────────────┘  └──────────────┘         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Application Layer                          │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    SvelteKit Server                       │  │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐         │  │
│  │  │   Routes   │  │    API     │  │   Hooks    │         │  │
│  │  └────────────┘  └────────────┘  └────────────┘         │  │
│  └──────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       Business Logic Layer                      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │   Auth   │  │   Chat   │  │  Course  │  │   Voice  │      │
│  │  Module  │  │  Module  │  │  Module  │  │  Module  │      │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘      │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │ Document │  │ GraphRAG │  │  Session │  │   Admin  │      │
│  │  Module  │  │  Module  │  │  Module  │  │  Module  │      │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘      │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                        Data Layer                               │
│  ┌──────────────────┐  ┌──────────────────┐                   │
│  │   PostgreSQL     │  │   Prisma ORM     │                   │
│  │   + pgvector     │  │                  │                   │
│  └──────────────────┘  └──────────────────┘                   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     External Services                           │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │  OpenAI  │  │  Ollama  │  │Tesseract │  │TensorFlow│      │
│  │   API    │  │  (Local) │  │   OCR    │  │    JS    │      │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘      │
└─────────────────────────────────────────────────────────────────┘
```

## Technology Stack

### Frontend

**Framework**: SvelteKit 1.20+
- Server-side rendering (SSR)
- Client-side hydration
- File-based routing
- Built-in API routes

**Build Tool**: Vite 4.4+
- Fast HMR (Hot Module Replacement)
- Optimized production builds
- Plugin ecosystem

**Styling**: Tailwind CSS 3.3+
- Utility-first CSS
- JIT (Just-In-Time) compilation
- Custom design system

**UI Components**: Lucide Svelte
- Icon library
- Tree-shakeable
- Consistent design

### Backend

**Runtime**: Node.js 18+
- ES modules support
- Modern JavaScript features
- High performance

**ORM**: Prisma 6.16+
- Type-safe database access
- Automatic migrations
- Query optimization

**Database**: PostgreSQL 13+
- ACID compliance
- JSON support
- Full-text search
- pgvector extension for embeddings

### AI/ML Services

**LLM Providers**:
- OpenAI API (GPT-3.5, GPT-4)
- Ollama (local models)
- Provider abstraction layer

**Speech Processing**:
- OpenAI Whisper (STT)
- OpenAI TTS (speech synthesis)
- Web Audio API

**Computer Vision**:
- GPT-4 Vision API
- TensorFlow.js (avatar animation)
- Face detection models

**Document Processing**:
- Tesseract.js (OCR)
- PDF.js (PDF parsing)
- Image preprocessing

### Testing

**Unit/Integration**: Vitest 1.0+
- Fast test execution
- Jest-compatible API
- Coverage reporting

**Component Testing**: Testing Library
- User-centric testing
- Accessibility testing
- DOM queries

**E2E Testing**: Playwright 1.56+
- Cross-browser testing
- Visual regression
- Network mocking

## Module Architecture

### Modular Design Pattern

Each feature is organized as a self-contained module:

```
src/lib/modules/[module-name]/
├── components/      # UI components
├── services/        # Business logic
├── stores/          # State management
├── utils/           # Helper functions
└── types/           # TypeScript types (if used)
```

### Core Modules

#### 1. Authentication Module

**Location**: `src/lib/modules/auth/`

**Responsibilities**:
- User registration and login
- Session management
- Password hashing (bcrypt)
- Role-based access control

**Key Components**:
- `authStore.js` - Authentication state
- `authService.js` - Auth operations
- Login/Signup components

#### 2. Chat Module

**Location**: `src/lib/modules/chat/`

**Responsibilities**:
- Real-time chat interface
- Message handling
- Voice interaction
- Avatar animation

**Key Components**:
- `ChatInterface.svelte` - Main chat UI
- `voiceService.js` - Voice processing
- `audioQueue.js` - Audio buffer management
- `avatarStateManager.js` - Avatar control

#### 3. Course Module

**Location**: `src/lib/modules/courses/`

**Responsibilities**:
- Course creation and management
- Enrollment handling
- Material organization
- Agent configuration

**Key Components**:
- `courseService.js` - Course operations
- `enrollmentService.js` - Enrollment logic
- Course UI components

#### 4. Document Module

**Location**: `src/lib/modules/document/`

**Responsibilities**:
- Document upload and processing
- OCR text extraction
- Vision API integration
- Format conversion

**Key Components**:
- `ocrService.js` - OCR processing
- `pdfProcessor.js` - PDF handling
- `imageProcessor.js` - Image processing

#### 5. GraphRAG Module

**Location**: `src/lib/modules/subjects/services/`

**Responsibilities**:
- Knowledge graph creation
- Vector embeddings
- Semantic search
- Document chunking

**Key Components**:
- `GraphRAGService.js` - Main service
- `EmbeddingService.js` - Embedding generation
- `DatabaseStorageAdapter.js` - pgvector storage
- `StorageAdapterFactory.js` - Adapter selection

#### 6. Session Module

**Location**: `src/lib/modules/session/`

**Responsibilities**:
- Session lifecycle management
- Message persistence
- Conversation history
- Session metadata

**Key Components**:
- `sessionService.js` - Session operations
- `messageService.js` - Message handling
- Session UI components

#### 7. LLM Provider Module

**Location**: `src/lib/modules/llm/`

**Responsibilities**:
- LLM provider abstraction
- OpenAI integration
- Ollama integration
- Automatic fallback

**Key Components**:
- `LLMProviderManager.js` - Provider selection
- `OpenAIProvider.js` - OpenAI client
- `OllamaProvider.js` - Ollama client

#### 8. Admin Module

**Location**: `src/lib/modules/admin/`

**Responsibilities**:
- User management
- Analytics dashboard
- System monitoring
- Content moderation

**Key Components**:
- Admin dashboard components
- Analytics services
- User management UI

## Data Flow

### Request Flow

```
1. User Action (Browser)
   ↓
2. SvelteKit Route Handler
   ↓
3. Authentication Check (hooks.server.js)
   ↓
4. API Endpoint (+server.js)
   ↓
5. Service Layer (business logic)
   ↓
6. Repository Layer (Prisma)
   ↓
7. Database (PostgreSQL)
   ↓
8. Response back through layers
   ↓
9. UI Update (Svelte reactivity)
```

### Chat Message Flow

```
User Input
   ↓
Voice/Text Processing
   ↓
Message Service (save to DB)
   ↓
┌─────────────────────────────┐
│  Enhanced Services          │
│  - OCR Context              │
│  - GraphRAG Context         │
│  - Session History          │
└─────────────────────────────┘
   ↓
LLM Provider Manager
   ↓
┌──────────┬──────────┐
│  OpenAI  │  Ollama  │
└──────────┴──────────┘
   ↓
Streaming Response Handler
   ↓
┌─────────────────────────────┐
│  Voice Mode?                │
│  Yes → TTS Synthesis        │
│  No  → Text Display         │
└─────────────────────────────┘
   ↓
UI Update
```

### Document Processing Flow

```
Document Upload
   ↓
File Type Detection
   ↓
┌──────────┬──────────┐
│   PDF    │  Image   │
└──────────┴──────────┘
   ↓           ↓
PDF.js    Tesseract.js
   ↓           ↓
Text Extraction
   ↓
┌─────────────────────────────┐
│  Vision API (for images)    │
│  - Enhanced understanding   │
│  - Visual context           │
└─────────────────────────────┘
   ↓
Text Chunking (500 chars)
   ↓
Embedding Generation
   ↓
Knowledge Graph Storage
   ↓
Available for Queries
```

## State Management

### Client-Side State

**Svelte Stores**: Reactive state management

```javascript
// Global stores
- authStore: User authentication state
- sessionStore: Current session
- selectedLanguage: UI language
- voiceModeActive: Voice mode state

// Module-specific stores
- courseStore: Course data
- chatStore: Chat state
- documentStore: Document uploads
```

### Server-Side State

**Session Storage**: User sessions
- Cookie-based sessions
- Secure, HTTP-only cookies
- 7-day expiration

**Database State**: Persistent data
- User accounts
- Sessions and messages
- Courses and enrollments
- Knowledge graphs

## Security Architecture

### Authentication Flow

```
1. User Login
   ↓
2. Password Verification (bcrypt)
   ↓
3. Session Creation
   ↓
4. Secure Cookie Set
   ↓
5. Session Validation on Each Request
```

### Authorization Layers

**Route Protection**:
```javascript
// hooks.server.js
export async function handle({ event, resolve }) {
  // Check session cookie
  // Load user from database
  // Attach to event.locals
  // Protect admin routes
}
```

**API Protection**:
```javascript
// API endpoints check locals.user
if (!locals.user) {
  return new Response(JSON.stringify({
    success: false,
    error: 'Authentication required'
  }), { status: 401 });
}
```

### Data Security

- **Password Hashing**: bcrypt with salt
- **SQL Injection Prevention**: Prisma parameterized queries
- **XSS Prevention**: Svelte auto-escaping
- **CSRF Protection**: SameSite cookies
- **Prompt Injection Defense**: Multi-layer validation

## Performance Architecture

### Optimization Strategies

**1. Code Splitting**:
- Route-based splitting
- Dynamic imports for heavy components
- Lazy loading for non-critical features

**2. Caching**:
- Browser caching for static assets
- Query result caching (GraphRAG)
- Embedding caching
- LRU cache for frequent queries

**3. Database Optimization**:
- Indexes on frequently queried columns
- Connection pooling
- Query optimization
- pgvector IVFFlat indexes

**4. Asset Optimization**:
- Image compression
- Minification (JS, CSS)
- Tree-shaking
- Gzip compression

### Scalability Considerations

**Horizontal Scaling**:
- Stateless application design
- Session storage in database
- Load balancer ready
- PM2 cluster mode

**Vertical Scaling**:
- Efficient memory usage
- Connection pool limits
- Resource monitoring
- Automatic cleanup

## Deployment Architecture

### Development Environment

```
Developer Machine
   ↓
Vite Dev Server (HMR)
   ↓
Local PostgreSQL
   ↓
Local Ollama (optional)
```

### Production Environment

```
Load Balancer (Nginx)
   ↓
┌──────────┬──────────┬──────────┐
│  Node 1  │  Node 2  │  Node 3  │
│  (PM2)   │  (PM2)   │  (PM2)   │
└──────────┴──────────┴──────────┘
   ↓
PostgreSQL (Primary + Replicas)
   ↓
External Services (OpenAI, etc.)
```

## Monitoring Architecture

### Application Monitoring

- **Health Checks**: `/health` endpoint
- **Performance Metrics**: Response times, throughput
- **Error Tracking**: Centralized logging
- **Resource Usage**: CPU, memory, disk

### Database Monitoring

- **Connection Pool**: Active connections
- **Query Performance**: Slow query log
- **Database Size**: Growth tracking
- **Index Usage**: Index efficiency

### External Service Monitoring

- **API Usage**: OpenAI token consumption
- **Rate Limits**: API quota tracking
- **Error Rates**: Service availability
- **Cost Tracking**: Spending monitoring

## Extension Points

### Adding New Features

**1. New Module**:
```bash
src/lib/modules/new-feature/
├── components/
├── services/
├── stores/
└── utils/
```

**2. New API Endpoint**:
```bash
src/routes/api/new-endpoint/
└── +server.js
```

**3. New Database Model**:
```prisma
// prisma/schema.prisma
model NewModel {
  id String @id @default(cuid())
  // fields...
}
```

### Plugin Architecture

The system supports extensions through:
- Custom LLM providers
- Custom OCR engines
- Custom storage adapters
- Custom embedding providers

## Best Practices

### Code Organization

- **Separation of Concerns**: UI, business logic, data access
- **DRY Principle**: Reusable components and utilities
- **Single Responsibility**: Each module has one purpose
- **Dependency Injection**: Loose coupling between modules

### Error Handling

- **Graceful Degradation**: Fallback mechanisms
- **User-Friendly Messages**: Clear error communication
- **Detailed Logging**: Debug information for developers
- **Recovery Strategies**: Automatic retry, alternative paths

### Testing Strategy

- **Unit Tests**: Individual functions and components
- **Integration Tests**: Module interactions
- **E2E Tests**: Complete user flows
- **Performance Tests**: Load and stress testing

## Future Architecture Considerations

### Planned Enhancements

- **Microservices**: Split into independent services
- **Message Queue**: Async processing (RabbitMQ, Redis)
- **Caching Layer**: Redis for session and query caching
- **CDN Integration**: Static asset delivery
- **Real-time Features**: WebSocket for live updates
- **Mobile Apps**: React Native or Flutter
- **API Gateway**: Centralized API management

---

**Related Documentation**:
- [Database Schema](Database-Schema)
- [API Reference](API-Reference)
- [Testing Guide](Testing-Guide)
- [Performance Optimization](Performance-Optimization)
