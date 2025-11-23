# Deployment Guide

Complete guide for deploying the AI Tutor Platform to production.

## Pre-Deployment Checklist

Before deploying to production:

- [ ] All tests passing (`npm run test:run`)
- [ ] Code linted and formatted (`npm run lint && npm run format`)
- [ ] Environment variables configured
- [ ] Database migrations tested
- [ ] Backup strategy in place
- [ ] Monitoring configured
- [ ] SSL certificates ready
- [ ] Domain configured

## Production Build

### 1. Build the Application

```bash
# Install production dependencies
npm ci --production

# Build for production
npm run build

# Test production build locally
npm run preview
```

### 2. Verify Build

```bash
# Check build output
ls -lh build/

# Test production server
PORT=3000 npm start
```

## Deployment Options

### Option 1: Node.js Server (Recommended)

Deploy to any server with Node.js support.

#### Requirements

- Node.js 18+
- PostgreSQL 13+
- 2GB+ RAM
- 10GB+ storage

#### Deployment Steps

```bash
# 1. Clone repository on server
git clone https://github.com/GaikaGroup/CI.git
cd CI

# 2. Install dependencies
npm ci --production

# 3. Set up environment
cp .env.example .env.production
nano .env.production  # Edit with production values

# 4. Run database migrations
npm run db:migrate

# 5. Build application
npm run build

# 6. Start with PM2 (process manager)
npm install -g pm2
pm2 start npm --name "ai-tutor" -- start
pm2 save
pm2 startup
```

#### PM2 Configuration

Create `ecosystem.config.js`:

```javascript
module.exports = {
  apps: [{
    name: 'ai-tutor-platform',
    script: 'build/index.js',
    instances: 'max',
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    },
    error_file: './logs/err.log',
    out_file: './logs/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z'
  }]
};
```

Start with PM2:
```bash
pm2 start ecosystem.config.js
pm2 monit  # Monitor application
```

### Option 2: Docker Deployment

#### Dockerfile

```dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production image
FROM node:18-alpine

WORKDIR /app

# Copy built application
COPY --from=builder /app/build ./build
COPY --from=builder /app/package*.json ./
COPY --from=builder /app/node_modules ./node_modules

# Expose port
EXPOSE 3000

# Start application
CMD ["node", "build/index.js"]
```

#### Docker Compose

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://postgres:password@db:5432/ai_tutor
      - VITE_OPENAI_API_KEY=${OPENAI_API_KEY}
    depends_on:
      - db
    restart: unless-stopped

  db:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=ai_tutor
      - POSTGRES_PASSWORD=password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: unless-stopped

volumes:
  postgres_data:
```

Deploy with Docker:
```bash
# Build and start
docker-compose up -d

# View logs
docker-compose logs -f

# Stop
docker-compose down
```

### Option 3: Vercel Deployment

#### Configuration

Create `vercel.json`:

```json
{
  "buildCommand": "npm run build",
  "outputDirectory": "build",
  "framework": "sveltekit",
  "env": {
    "VITE_OPENAI_API_KEY": "@openai-api-key",
    "DATABASE_URL": "@database-url"
  }
}
```

#### Deploy

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

### Option 4: AWS Deployment

#### Using AWS Elastic Beanstalk

```bash
# Install EB CLI
pip install awsebcli

# Initialize
eb init -p node.js-18 ai-tutor-platform

# Create environment
eb create production

# Deploy
eb deploy
```

#### Using AWS ECS (Docker)

1. Push Docker image to ECR
2. Create ECS task definition
3. Create ECS service
4. Configure load balancer

## Database Setup

### PostgreSQL Configuration

#### Install pgvector Extension

```sql
-- Connect as superuser
psql -U postgres

-- Enable extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Verify
SELECT * FROM pg_extension WHERE extname = 'vector';
```

#### Production Database Settings

```sql
-- Optimize for production
ALTER SYSTEM SET shared_buffers = '256MB';
ALTER SYSTEM SET effective_cache_size = '1GB';
ALTER SYSTEM SET maintenance_work_mem = '64MB';
ALTER SYSTEM SET checkpoint_completion_target = 0.9;
ALTER SYSTEM SET wal_buffers = '16MB';
ALTER SYSTEM SET default_statistics_target = 100;
ALTER SYSTEM SET random_page_cost = 1.1;
ALTER SYSTEM SET effective_io_concurrency = 200;
ALTER SYSTEM SET work_mem = '4MB';
ALTER SYSTEM SET min_wal_size = '1GB';
ALTER SYSTEM SET max_wal_size = '4GB';

-- Restart PostgreSQL
sudo systemctl restart postgresql
```

### Database Migrations

```bash
# Run migrations on production
npm run db:migrate

# Verify migrations
npm run db:studio
```

### Database Backups

#### Automated Backup Script

```bash
#!/bin/bash
# backup-db.sh

DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR="/backups/postgres"
DB_NAME="ai_tutor_platform"

# Create backup
pg_dump $DB_NAME | gzip > "$BACKUP_DIR/backup_$DATE.sql.gz"

# Keep only last 7 days
find $BACKUP_DIR -name "backup_*.sql.gz" -mtime +7 -delete

echo "Backup completed: backup_$DATE.sql.gz"
```

#### Schedule with Cron

```bash
# Edit crontab
crontab -e

# Add daily backup at 2 AM
0 2 * * * /path/to/backup-db.sh
```

## Environment Variables

### Production .env

```bash
# Application
NODE_ENV=production
PORT=3000

# Database
DATABASE_URL="postgresql://user:password@host:5432/ai_tutor_platform?sslmode=require"

# OpenAI
VITE_OPENAI_API_KEY=sk-prod-key-here
VITE_OPENAI_MODEL=gpt-3.5-turbo
VITE_OPENAI_MAX_TOKENS=1500

# LLM Provider
VITE_DEFAULT_LLM_PROVIDER=openai
VITE_ENABLE_LOCAL_LLM=false
VITE_ENABLE_LLM_FALLBACK=false

# GraphRAG
EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
USE_PGVECTOR=true

# Security
VITE_ENABLE_PROVIDER_SWITCHING=false
VITE_VOICE_DIAGNOSTICS_ENABLED=false
```

## Reverse Proxy Setup

### Nginx Configuration

```nginx
# /etc/nginx/sites-available/ai-tutor

upstream ai_tutor {
    server localhost:3000;
}

server {
    listen 80;
    server_name yourdomain.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/yourdomain.com/privkey.pem;

    # Security headers
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    # Proxy settings
    location / {
        proxy_pass http://ai_tutor;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Increase upload size for documents
    client_max_body_size 10M;
}
```

Enable site:
```bash
sudo ln -s /etc/nginx/sites-available/ai-tutor /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

### SSL Certificate (Let's Encrypt)

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx

# Obtain certificate
sudo certbot --nginx -d yourdomain.com

# Auto-renewal (already configured by certbot)
sudo certbot renew --dry-run
```

## Monitoring

### Application Monitoring

#### PM2 Monitoring

```bash
# Real-time monitoring
pm2 monit

# View logs
pm2 logs ai-tutor

# Application metrics
pm2 show ai-tutor
```

#### Health Check Endpoint

Create `/health` endpoint:

```javascript
// src/routes/health/+server.js
export async function GET() {
  const health = {
    status: 'healthy',
    timestamp: new Date().toISOString(),
    uptime: process.uptime(),
    database: await checkDatabase(),
    memory: process.memoryUsage()
  };
  
  return new Response(JSON.stringify(health), {
    status: 200,
    headers: { 'Content-Type': 'application/json' }
  });
}
```

### Database Monitoring

```sql
-- Active connections
SELECT count(*) FROM pg_stat_activity;

-- Database size
SELECT pg_size_pretty(pg_database_size('ai_tutor_platform'));

-- Slow queries
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
ORDER BY mean_exec_time DESC
LIMIT 10;
```

### Log Management

#### Centralized Logging

```bash
# Install Winston for logging
npm install winston

# Configure logger
// src/lib/logger.js
import winston from 'winston';

export const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' })
  ]
});
```

## Performance Optimization

### Caching

```bash
# Install Redis
sudo apt install redis-server

# Configure Redis caching
REDIS_URL=redis://localhost:6379
```

### CDN Configuration

Use CDN for static assets:
- Cloudflare
- AWS CloudFront
- Fastly

### Database Optimization

```sql
-- Create indexes for frequently queried columns
CREATE INDEX idx_sessions_user_updated ON sessions(user_id, updated_at DESC);
CREATE INDEX idx_messages_session_created ON messages(session_id, created_at);

-- Analyze tables
ANALYZE sessions;
ANALYZE messages;
```

## Security Hardening

### Firewall Configuration

```bash
# Allow SSH, HTTP, HTTPS
sudo ufw allow 22
sudo ufw allow 80
sudo ufw allow 443
sudo ufw enable
```

### Application Security

```bash
# Set secure environment variables
export NODE_ENV=production
export SECURE_COOKIES=true

# Use helmet for security headers
npm install helmet
```

### Database Security

```sql
-- Create limited user for application
CREATE USER ai_tutor_app WITH PASSWORD 'strong_password';
GRANT CONNECT ON DATABASE ai_tutor_platform TO ai_tutor_app;
GRANT USAGE ON SCHEMA public TO ai_tutor_app;
GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO ai_tutor_app;
```

## Scaling

### Horizontal Scaling

```bash
# Use PM2 cluster mode
pm2 start ecosystem.config.js -i max

# Or use load balancer
# - AWS ELB
# - Nginx load balancing
# - HAProxy
```

### Database Scaling

- Read replicas for read-heavy workloads
- Connection pooling (PgBouncer)
- Partitioning for large tables

## Rollback Strategy

### Quick Rollback

```bash
# With PM2
pm2 stop ai-tutor
git checkout previous-version
npm run build
pm2 restart ai-tutor

# With Docker
docker-compose down
docker-compose up -d --build previous-tag
```

### Database Rollback

```bash
# Restore from backup
gunzip < backup_20241122.sql.gz | psql ai_tutor_platform
```

## Post-Deployment

### Verification

```bash
# Check application is running
curl https://yourdomain.com/health

# Verify database connection
npm run db:test

# Check logs
pm2 logs ai-tutor --lines 100
```

### Monitoring Checklist

- [ ] Application responding
- [ ] Database connected
- [ ] SSL certificate valid
- [ ] Logs being written
- [ ] Backups running
- [ ] Monitoring alerts configured

## Troubleshooting

### Application Won't Start

```bash
# Check logs
pm2 logs ai-tutor

# Verify environment
printenv | grep VITE_

# Test build
npm run build
```

### Database Connection Issues

```bash
# Test connection
psql $DATABASE_URL

# Check PostgreSQL status
sudo systemctl status postgresql
```

### High Memory Usage

```bash
# Check memory
free -h

# Restart application
pm2 restart ai-tutor

# Adjust PM2 instances
pm2 scale ai-tutor 2
```

---

**Related Documentation**:
- [Configuration Guide](Configuration-Guide)
- [Installation Guide](Installation-Guide)
- [Troubleshooting](Troubleshooting)
