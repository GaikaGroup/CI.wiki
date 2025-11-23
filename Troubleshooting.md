# Troubleshooting

Common issues and solutions for the AI Tutor Platform.

## Quick Diagnostics

Run these commands to check system health:

```bash
# Check Node.js version
node -v  # Should be 18+

# Check PostgreSQL
pg_isready

# Check database connection
npm run db:test

# Check Ollama (if using local LLM)
curl http://localhost:11434/api/tags

# Run tests
npm run test:run
```

## Installation Issues

### Node.js Version Error

**Symptom**: `Error: Node.js version must be >= 18`

**Solution**:
```bash
# Check current version
node -v

# Install Node 18+ using nvm
nvm install 18
nvm use 18

# Or download from nodejs.org
```

### npm install Fails

**Symptom**: Dependency resolution errors

**Solutions**:
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and package-lock.json
rm -rf node_modules package-lock.json

# Reinstall
npm install

# If still fails, try legacy peer deps
npm install --legacy-peer-deps
```

### PostgreSQL Not Found

**Symptom**: `psql: command not found`

**Solutions**:
```bash
# macOS
brew install postgresql@15
brew services start postgresql@15

# Ubuntu/Debian
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql

# Verify
pg_isready
```

## Database Issues

### Connection Failed

**Symptom**: `Error: connect ECONNREFUSED`

**Solutions**:
```bash
# Check PostgreSQL is running
pg_isready

# macOS
brew services list
brew services restart postgresql@15

# Linux
sudo systemctl status postgresql
sudo systemctl restart postgresql

# Check connection string
echo $DATABASE_URL
```

### Migration Errors

**Symptom**: `Migration failed` or `Schema out of sync`

**Solutions**:
```bash
# Reset database (WARNING: deletes all data)
npm run db:reset

# Or manually
dropdb ai_tutor_platform
createdb ai_tutor_platform
npm run db:migrate

# Generate Prisma Client
npm run db:generate
```

### Too Many Connections

**Symptom**: `Error: too many clients already`

**Solutions**:
```bash
# Kill all Node processes
pkill -9 node

# Cleanup database connections
npm run db:cleanup --force

# Restart PostgreSQL
brew services restart postgresql@15  # macOS
sudo systemctl restart postgresql    # Linux

# Verify connection limit in .env
DATABASE_URL="postgresql://...?connection_limit=5"
```

### pgvector Extension Missing

**Symptom**: `Extension "vector" not found`

**Solutions**:
```bash
# Install pgvector
# macOS
brew install pgvector

# Ubuntu/Debian
sudo apt install postgresql-15-pgvector

# Enable extension
psql ai_tutor_platform
CREATE EXTENSION IF NOT EXISTS vector;
\q

# Verify
psql ai_tutor_platform -c "SELECT * FROM pg_extension WHERE extname = 'vector';"
```

## Application Issues

### Port Already in Use

**Symptom**: `Error: listen EADDRINUSE: address already in use :::5173`

**Solutions**:
```bash
# Find process using port
lsof -ti:5173

# Kill the process
kill -9 $(lsof -ti:5173)

# Or use different port
PORT=3000 npm run dev
```

### Build Fails

**Symptom**: `Error: Build failed`

**Solutions**:
```bash
# Check for syntax errors
npm run lint

# Clear build cache
rm -rf .svelte-kit build

# Rebuild
npm run build

# Check diagnostics
npm run check
```

### Hot Reload Not Working

**Symptom**: Changes not reflected in browser

**Solutions**:
```bash
# Restart dev server
# Press Ctrl+C, then
npm run dev

# Clear browser cache
# Chrome: Cmd+Shift+R (macOS) or Ctrl+Shift+R (Windows/Linux)

# Check Vite config
# Ensure no conflicting watchers
```

## API Issues

### OpenAI API Errors

**Symptom**: `Error: Invalid API key` or `Rate limit exceeded`

**Solutions**:
```bash
# Verify API key
echo $VITE_OPENAI_API_KEY
# Should start with "sk-"

# Test API key
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $VITE_OPENAI_API_KEY"

# Check usage and limits
# Visit: https://platform.openai.com/account/usage

# Check credits
# Visit: https://platform.openai.com/account/billing
```

### Ollama Not Available

**Symptom**: `Error: connect ECONNREFUSED localhost:11434`

**Solutions**:
```bash
# Check if Ollama is running
curl http://localhost:11434/api/tags

# Start Ollama
ollama serve

# Pull required models
ollama pull phi3:mini
ollama pull gemma2:2b

# Verify models
ollama list

# Check Ollama logs
ollama logs
```

### API Timeout

**Symptom**: `Error: Request timeout`

**Solutions**:
```bash
# Increase timeout in .env
VITE_OPENAI_TIMEOUT=60000  # 60 seconds

# Check internet connection
ping api.openai.com

# Try different model
VITE_OPENAI_MODEL=gpt-3.5-turbo  # Faster than GPT-4
```

## Voice Mode Issues

### Microphone Not Working

**Symptom**: No audio input detected

**Solutions**:
```bash
# Check browser permissions
# Chrome: Settings > Privacy > Microphone
# Firefox: Preferences > Privacy > Permissions

# Test microphone
# Visit: https://www.onlinemictest.com/

# Check system permissions
# macOS: System Preferences > Security > Microphone
# Windows: Settings > Privacy > Microphone

# Use HTTPS (required for microphone access)
# HTTP only works on localhost
```

### Voice Not Playing

**Symptom**: No audio output

**Solutions**:
```bash
# Check speaker/headphone connection

# Check browser audio settings

# Verify TTS API key
echo $VITE_OPENAI_API_KEY

# Test TTS endpoint
curl -X POST https://api.openai.com/v1/audio/speech \
  -H "Authorization: Bearer $VITE_OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"tts-1","input":"test","voice":"alloy"}' \
  --output test.mp3

# Check console for errors
# Open browser DevTools (F12)
```

### Poor Transcription Quality

**Symptom**: Incorrect speech-to-text

**Solutions**:
- Speak more clearly
- Reduce background noise
- Use better microphone
- Check microphone position (6-12 inches away)
- Ensure good internet connection
- Try different browser

### Avatar Not Animating

**Symptom**: Cat avatar frozen or not lip-syncing

**Solutions**:
```bash
# Check browser console for errors
# F12 > Console tab

# Verify TensorFlow.js loaded
# Check Network tab for tfjs errors

# Clear browser cache
# Chrome: Cmd+Shift+Delete

# Try different browser
# Chrome, Firefox, Safari, Edge

# Check WebGL support
# Visit: https://get.webgl.org/
```

## Document Processing Issues

### OCR Not Working

**Symptom**: No text extracted from images

**Solutions**:
```bash
# Check image quality
# - Resolution: 300+ DPI
# - Format: JPG, PNG
# - Size: < 10MB

# Verify Tesseract.js loaded
# Check browser console

# Try Vision API instead
VITE_ENABLE_AUTO_VISION=true

# Check file format
# Supported: PDF, JPG, PNG, WebP
```

### Vision API Errors

**Symptom**: Image processing fails

**Solutions**:
```bash
# Verify API key
echo $VITE_OPENAI_API_KEY

# Check image size
# Max: 10MB

# Verify model
VITE_OPENAI_VISION_MODEL=gpt-4o

# Check API credits
# Visit: https://platform.openai.com/account/billing
```

### PDF Processing Slow

**Symptom**: Long processing time for PDFs

**Solutions**:
- Reduce PDF size
- Split large PDFs
- Use lower resolution
- Enable caching
- Process in background

## GraphRAG Issues

### Embeddings Not Generated

**Symptom**: Knowledge graph empty

**Solutions**:
```bash
# Check embedding provider
echo $EMBEDDING_PROVIDER

# Verify API key (if using OpenAI)
echo $OPENAI_API_KEY

# Check Ollama (if using local)
curl http://localhost:11434/api/tags

# Run health check
npm run graphrag:health

# Check logs
npm run graphrag:stats
```

### Slow Search Queries

**Symptom**: Knowledge graph queries take >1 second

**Solutions**:
```bash
# Check if indexes created
psql ai_tutor_platform -c "
  SELECT indexname FROM pg_indexes 
  WHERE tablename = 'knowledge_graph_nodes';
"

# Create indexes manually if needed
psql ai_tutor_platform -c "
  CREATE INDEX IF NOT EXISTS idx_kg_nodes_embedding 
  ON knowledge_graph_nodes 
  USING ivfflat (embedding vector_cosine_ops);
"

# Reduce result limit
GRAPHRAG_MAX_RESULTS=5

# Increase similarity threshold
GRAPHRAG_SIMILARITY_THRESHOLD=0.7
```

## Performance Issues

### High Memory Usage

**Symptom**: Application using excessive RAM

**Solutions**:
```bash
# Check memory usage
ps aux | grep node

# Restart application
pm2 restart ai-tutor  # If using PM2
# Or Ctrl+C and npm run dev

# Reduce cache size
GRAPHRAG_CACHE_SIZE=50

# Use database storage (not in-memory)
USE_PGVECTOR=true

# Limit Ollama context
VITE_OLLAMA_NUM_CTX=2048
```

### Slow Response Times

**Symptom**: AI responses take too long

**Solutions**:
```bash
# Use faster model
VITE_OPENAI_MODEL=gpt-3.5-turbo  # vs gpt-4

# Reduce token limit
VITE_OPENAI_MAX_TOKENS=1000

# Use local LLM
VITE_DEFAULT_LLM_PROVIDER=ollama

# Enable caching
GRAPHRAG_CACHE_TTL=300000

# Check internet speed
speedtest-cli
```

### High CPU Usage

**Symptom**: CPU at 100%

**Solutions**:
```bash
# Check running processes
top

# Reduce Ollama load
# Use smaller models: phi3:mini, gemma2:2b

# Limit concurrent requests
# Implement rate limiting

# Optimize database queries
# Add indexes, use LIMIT
```

## Testing Issues

### Tests Failing

**Symptom**: `npm run test:run` shows failures

**Solutions**:
```bash
# Run specific test
npm run test:run tests/unit/specific.test.js

# Check test database
DATABASE_URL="postgresql://localhost/ai_tutor_test" npm run test:run

# Clear test cache
rm -rf node_modules/.vitest

# Update snapshots
npm run test:run -- -u

# Check for async issues
# Ensure all promises are awaited
```

### Coverage Too Low

**Symptom**: Coverage below 80%

**Solutions**:
```bash
# Check coverage report
npm run test:coverage

# View HTML report
open coverage/index.html

# Add missing tests
# Focus on uncovered lines

# Exclude test files
# Already configured in vitest.config.js
```

## Deployment Issues

### Build Fails in Production

**Symptom**: `npm run build` fails

**Solutions**:
```bash
# Check Node.js version
node -v  # Must be 18+

# Install production dependencies
npm ci --production

# Check environment variables
printenv | grep VITE_

# Build with verbose output
npm run build -- --verbose

# Check for TypeScript errors
npm run check
```

### Database Migration Fails

**Symptom**: Migration errors in production

**Solutions**:
```bash
# Backup database first!
npm run db:backup

# Check migration status
npx prisma migrate status

# Run migrations
npm run db:migrate

# If fails, rollback
npm run db:restore
```

## Getting Help

### Check Logs

```bash
# Application logs
pm2 logs ai-tutor  # If using PM2

# Database logs
tail -f /var/log/postgresql/postgresql-15-main.log

# Nginx logs
tail -f /var/log/nginx/error.log
```

### Enable Debug Mode

```bash
# Enable verbose logging
DEBUG=* npm run dev

# Enable Prisma query logging
DATABASE_URL="postgresql://...?log=query"

# Enable voice diagnostics
VITE_VOICE_DIAGNOSTICS_ENABLED=true
```

### Report Issues

When reporting issues, include:
1. Error message (full stack trace)
2. Steps to reproduce
3. Environment (OS, Node version, browser)
4. Configuration (sanitized .env)
5. Logs (relevant portions)

### Community Support

- 📖 [Documentation](Home)
- 💬 [GitHub Issues](https://github.com/GaikaGroup/CI/issues)
- 📧 Email support
- 💡 [FAQ](FAQ)

---

**Related Documentation**:
- [Installation Guide](Installation-Guide)
- [Configuration Guide](Configuration-Guide)
- [Deployment Guide](Deployment-Guide)
