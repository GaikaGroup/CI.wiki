# Configuration Guide

Complete guide to configuring the AI Tutor Platform through environment variables and settings.

## Environment Variables

All configuration is done through the `.env` file in the project root.

### Required Variables

These must be set for the application to work:

```bash
# OpenAI API Key (Required)
VITE_OPENAI_API_KEY=sk-your-api-key-here

# Database Connection (Required)
DATABASE_URL="postgresql://username:password@localhost:5432/ai_tutor_platform"
```

### LLM Provider Configuration

#### Default Provider

```bash
# Choose default LLM provider
VITE_DEFAULT_LLM_PROVIDER=ollama  # or "openai"

# Enable/disable local LLM
VITE_ENABLE_LOCAL_LLM=true

# Enable fallback to OpenAI if local fails
VITE_ENABLE_LLM_FALLBACK=true

# Allow provider switching in UI (dev mode only by default)
VITE_ENABLE_PROVIDER_SWITCHING=false

# Timeout before fallback (milliseconds)
VITE_LLM_FALLBACK_TIMEOUT=10000
```

#### OpenAI Configuration

```bash
# Model Selection
VITE_OPENAI_MODEL=gpt-3.5-turbo
# Options: gpt-3.5-turbo, gpt-4, gpt-4-turbo-preview

# Token Limits
VITE_OPENAI_MAX_TOKENS=1500              # Standard responses
VITE_OPENAI_DETAILED_MAX_TOKENS=6000     # Detailed responses
VITE_OPENAI_MAX_HISTORY_MESSAGES=20      # Conversation history limit

# Generation Parameters
VITE_OPENAI_TEMPERATURE=0.7              # 0.0 to 2.0 (creativity)

# API Configuration
VITE_OPENAI_MAX_RETRIES=3                # Retry attempts
VITE_OPENAI_RETRY_DELAY=1000             # Delay between retries (ms)
VITE_OPENAI_TIMEOUT=30000                # Request timeout (ms)

# Vision API (for image processing)
VITE_OPENAI_VISION_MODEL=gpt-4o
VITE_ENABLE_AUTO_VISION=true             # Auto-switch to vision for images
```

#### Ollama Configuration

```bash
# Ollama API URL
VITE_OLLAMA_API_URL=http://127.0.0.1:11434

# Model Selection (comma-separated list)
VITE_OLLAMA_MODELS=phi3:mini,gemma2:2b
# Available models: phi3:mini, gemma2:2b, llama2, mistral, etc.

# Single model (legacy, use MODELS instead)
VITE_OLLAMA_MODEL=phi3:mini

# Generation Parameters
VITE_OLLAMA_MAX_TOKENS=1024              # Max response tokens
VITE_OLLAMA_TEMPERATURE=0.3              # 0.0 to 2.0
VITE_OLLAMA_NUM_CTX=4096                 # Context window size
VITE_OLLAMA_MAX_HISTORY_MESSAGES=16      # Conversation history limit

# Advanced Parameters
VITE_OLLAMA_STRICT=true                  # Restrict to MODELS list
VITE_OLLAMA_REPEAT_PENALTY=1.1           # Repetition penalty
VITE_OLLAMA_TOP_P=0.9                    # Nucleus sampling
VITE_OLLAMA_TOP_K=20                     # Top-k sampling

# Resource Management
VITE_LLM_MEMORY_THRESHOLD=2048           # MB before switching to cloud
VITE_LLM_CPU_THRESHOLD=0.95              # CPU load threshold
VITE_LLM_RESOURCE_CHECK_INTERVAL=5000    # Check interval (ms)
```

### Voice Configuration

```bash
# Voice Features
VITE_VOICE_INTERRUPTION_ENABLED=true     # Allow interrupting AI
VITE_AVATAR_EMOTIONS_ENABLED=true        # Enable avatar emotions
VITE_VOICE_DIAGNOSTICS_ENABLED=false     # Performance monitoring

# Waiting Phrases
VITE_WAITING_PHRASES_DEFAULT=DefaultWaitingAnswer
VITE_WAITING_PHRASES_DETAILED=DetailedWaitingAnswer

# OpenAI TTS Settings
VITE_OPENAI_TTS_VOICE=alloy              # Voice selection
# Options: alloy, echo, fable, onyx, nova, shimmer
VITE_OPENAI_TTS_SPEED=1.0                # Speech speed (0.25 to 4.0)
```

### GraphRAG / Embedding Configuration

```bash
# Embedding Provider
EMBEDDING_PROVIDER=openai                # or "local"
EMBEDDING_MODEL=text-embedding-3-small   # OpenAI model
EMBEDDING_DIMENSIONS=1536                # 384, 768, or 1536
EMBEDDING_BATCH_SIZE=100                 # Batch size for API calls
EMBEDDING_MONTHLY_LIMIT=1000000          # Token usage limit

# Storage Configuration
USE_PGVECTOR=true                        # Enable pgvector storage
GRAPHRAG_CACHE_TTL=300000                # Query cache TTL (5 min)
GRAPHRAG_CACHE_SIZE=100                  # LRU cache size

# Search Configuration
GRAPHRAG_SIMILARITY_THRESHOLD=0.5        # Minimum similarity (0.0-1.0)
GRAPHRAG_MAX_RESULTS=10                  # Max results per query
```

### Database Configuration

```bash
# PostgreSQL Connection
DATABASE_URL="postgresql://user:password@host:port/database?connection_limit=5&pool_timeout=10"

# Connection Pool Settings
# connection_limit=5    # Max connections per Prisma Client
# pool_timeout=10       # Timeout for acquiring connection (seconds)

# Example configurations:

# Local development
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/ai_tutor_platform"

# Production with SSL
DATABASE_URL="postgresql://user:pass@host:5432/db?sslmode=require"

# With connection pooling
DATABASE_URL="postgresql://user:pass@host:5432/db?connection_limit=10&pool_timeout=20"
```

## Configuration Profiles

### Development Profile

Optimized for local development:

```bash
# .env.development
VITE_DEFAULT_LLM_PROVIDER=ollama
VITE_ENABLE_LOCAL_LLM=true
VITE_ENABLE_LLM_FALLBACK=true
VITE_ENABLE_PROVIDER_SWITCHING=true
VITE_VOICE_DIAGNOSTICS_ENABLED=true
USE_PGVECTOR=true
EMBEDDING_PROVIDER=local
```

### Production Profile

Optimized for production deployment:

```bash
# .env.production
VITE_DEFAULT_LLM_PROVIDER=openai
VITE_ENABLE_LOCAL_LLM=false
VITE_ENABLE_LLM_FALLBACK=false
VITE_ENABLE_PROVIDER_SWITCHING=false
VITE_VOICE_DIAGNOSTICS_ENABLED=false
USE_PGVECTOR=true
EMBEDDING_PROVIDER=openai
NODE_ENV=production
```

### Testing Profile

Optimized for running tests:

```bash
# .env.test
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/ai_tutor_test"
VITE_OPENAI_API_KEY=sk-test-key
VITE_DEFAULT_LLM_PROVIDER=openai
USE_PGVECTOR=false
```

## Advanced Configuration

### Custom System Prompts

System prompts can be customized per course in the course settings JSON.

### Rate Limiting

Configure API rate limits in the application code:

```javascript
// src/lib/config/rateLimits.js
export const RATE_LIMITS = {
  chat: { requests: 60, window: 60000 },      // 60 req/min
  voice: { requests: 30, window: 60000 },     // 30 req/min
  upload: { requests: 10, window: 60000 }     // 10 req/min
};
```

### Session Configuration

```javascript
// src/lib/config/session.js
export const SESSION_CONFIG = {
  maxAge: 7 * 24 * 60 * 60 * 1000,  // 7 days
  secure: process.env.NODE_ENV === 'production',
  httpOnly: true,
  sameSite: 'lax'
};
```

## Environment-Specific Settings

### Development

```bash
NODE_ENV=development
VITE_ENABLE_PROVIDER_SWITCHING=true
VITE_VOICE_DIAGNOSTICS_ENABLED=true
```

### Staging

```bash
NODE_ENV=staging
VITE_ENABLE_PROVIDER_SWITCHING=false
VITE_VOICE_DIAGNOSTICS_ENABLED=true
```

### Production

```bash
NODE_ENV=production
VITE_ENABLE_PROVIDER_SWITCHING=false
VITE_VOICE_DIAGNOSTICS_ENABLED=false
```

## Configuration Validation

The application validates configuration on startup:

```bash
# Check configuration
npm run dev

# Look for validation messages:
# ✅ OpenAI API key configured
# ✅ Database connection successful
# ✅ pgvector extension available
# ⚠️  Ollama not available (fallback to OpenAI)
```

## Security Best Practices

### API Keys

```bash
# ✅ Good: Use environment variables
VITE_OPENAI_API_KEY=sk-...

# ❌ Bad: Hardcode in source code
const apiKey = "sk-...";  // Never do this!
```

### Database Credentials

```bash
# ✅ Good: Use strong passwords
DATABASE_URL="postgresql://user:Str0ng!P@ssw0rd@localhost:5432/db"

# ❌ Bad: Use weak passwords
DATABASE_URL="postgresql://user:password@localhost:5432/db"
```

### Production Secrets

```bash
# Use secret management services:
# - AWS Secrets Manager
# - HashiCorp Vault
# - Environment variables in hosting platform
```

## Troubleshooting Configuration

### Check Current Configuration

```bash
# View environment variables
printenv | grep VITE_

# Test database connection
npm run db:test

# Verify Ollama connection
curl http://localhost:11434/api/tags
```

### Common Issues

**OpenAI API Key Invalid**:
```bash
# Verify key format
echo $VITE_OPENAI_API_KEY
# Should start with "sk-"

# Test API key
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $VITE_OPENAI_API_KEY"
```

**Database Connection Failed**:
```bash
# Test PostgreSQL connection
psql $DATABASE_URL -c "SELECT 1;"

# Check PostgreSQL is running
pg_isready
```

**Ollama Not Available**:
```bash
# Check Ollama is running
curl http://localhost:11434/api/tags

# Start Ollama
ollama serve
```

## Configuration Templates

### Minimal Configuration

```bash
# .env.minimal
VITE_OPENAI_API_KEY=sk-your-key
DATABASE_URL="postgresql://localhost/ai_tutor_platform"
```

### Full Configuration

See `.env.example` in the project root for a complete template with all available options.

## Next Steps

- [Installation Guide](Installation-Guide) - Complete setup
- [Deployment Guide](Deployment-Guide) - Production deployment
- [Troubleshooting](Troubleshooting) - Common issues

---

**Last Updated**: November 2024  
**Platform Version**: 1.1.0
