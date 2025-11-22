# Installation Guide

This guide will walk you through setting up the AI Tutor Platform on your local machine.

## Prerequisites

### Required Software

- **Node.js**: version 18.0.0 or later
- **npm**: version 9.0.0 or later
- **PostgreSQL**: version 13 or later
- **Git**: for cloning the repository

### Optional Software

- **Ollama**: for local LLM support (recommended 8GB+ RAM)
- **pgvector**: PostgreSQL extension for vector similarity search

### System Requirements

- **RAM**: 8GB minimum, 16GB recommended
- **Storage**: 5GB free space
- **OS**: macOS, Linux, or Windows with WSL2
- **Browser**: Chrome, Firefox, Safari, or Edge (latest versions)

## Step 1: Clone the Repository

```bash
git clone https://github.com/GaikaGroup/CI.git
cd CI
```

## Step 2: Install Dependencies

```bash
npm install
```

This will install all required Node.js packages including:
- SvelteKit and Vite
- Prisma ORM
- Testing libraries
- AI/ML dependencies

## Step 3: Set Up Environment Variables

Create a `.env` file in the project root:

```bash
cp .env.example .env
```

Edit `.env` with your configuration:

```bash
# Required: OpenAI API Key
VITE_OPENAI_API_KEY=sk-your-api-key-here

# Database Connection
DATABASE_URL="postgresql://username:password@localhost:5432/ai_tutor_platform"

# LLM Provider Settings
VITE_DEFAULT_LLM_PROVIDER=ollama
VITE_ENABLE_LOCAL_LLM=true
VITE_ENABLE_LLM_FALLBACK=true

# Ollama Configuration (if using local LLM)
VITE_OLLAMA_API_URL=http://127.0.0.1:11434
VITE_OLLAMA_MODELS=phi3:mini,gemma2:2b

# GraphRAG / Embedding Configuration
EMBEDDING_PROVIDER=openai
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_DIMENSIONS=1536
USE_PGVECTOR=true
```

### Getting an OpenAI API Key

1. Go to [OpenAI Platform](https://platform.openai.com/)
2. Sign up or log in
3. Navigate to API Keys section
4. Create a new API key
5. Copy and paste into your `.env` file

## Step 4: Set Up PostgreSQL Database

### Install PostgreSQL

**macOS (Homebrew)**:
```bash
brew install postgresql@15
brew services start postgresql@15
```

**Ubuntu/Debian**:
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
```

**Windows**:
Download and install from [PostgreSQL Downloads](https://www.postgresql.org/download/windows/)

### Create Database

```bash
# Connect to PostgreSQL
psql postgres

# Create database
CREATE DATABASE ai_tutor_platform;

# Create user (optional)
CREATE USER ai_tutor WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE ai_tutor_platform TO ai_tutor;

# Exit psql
\q
```

### Install pgvector Extension

**macOS (Homebrew)**:
```bash
brew install pgvector
```

**Ubuntu/Debian**:
```bash
sudo apt install postgresql-15-pgvector
```

**From Source**:
```bash
git clone https://github.com/pgvector/pgvector.git
cd pgvector
make
sudo make install
```

Enable the extension in your database:
```sql
psql ai_tutor_platform
CREATE EXTENSION IF NOT EXISTS vector;
\q
```

## Step 5: Run Database Migrations

Generate Prisma Client and run migrations:

```bash
# Generate Prisma Client
npm run db:generate

# Run migrations
npm run db:migrate
```

This will:
- Create all database tables
- Set up indexes
- Enable pgvector extension (if you have superuser access)
- Create initial schema

### Verify Database Setup

```bash
# Test database connection
npm run db:test

# Open Prisma Studio to view data
npm run db:studio
```

## Step 6: Set Up Local LLM (Optional)

If you want to use local LLMs with Ollama:

### Install Ollama

**macOS**:
```bash
brew install ollama
```

**Linux**:
```bash
curl -fsSL https://ollama.ai/install.sh | sh
```

**Windows**:
Download from [Ollama Downloads](https://ollama.ai/download)

### Start Ollama Service

```bash
ollama serve
```

### Pull Fast Models

In a new terminal:

```bash
# Fast models (1-2 second response time)
ollama pull phi3:mini
ollama pull gemma2:2b

# Optional: Larger models (better quality, slower)
ollama pull llama2
ollama pull mistral
```

### Verify Ollama

```bash
# Test Ollama
curl http://localhost:11434/api/tags
```

## Step 7: Start Development Server

```bash
npm run dev
```

The application will start on `http://localhost:5173`

### Verify Installation

1. Open browser to `http://localhost:5173`
2. You should see the login page
3. Create a test account
4. Try asking a question to the AI tutor

## Step 8: Create Test Users (Optional)

```bash
npm run create-test-users
```

This creates:
- Admin user: `admin@example.com` / `admin123`
- Regular user: `user@example.com` / `user123`

## Troubleshooting Installation

### Node.js Version Issues

```bash
# Check Node.js version
node -v

# If version is < 18, install newer version
# Using nvm (recommended)
nvm install 18
nvm use 18
```

### Database Connection Errors

```bash
# Check PostgreSQL is running
# macOS
brew services list

# Linux
sudo systemctl status postgresql

# Test connection
psql -U postgres -d ai_tutor_platform -c "SELECT 1;"
```

### Prisma Migration Errors

```bash
# Reset database (WARNING: deletes all data)
npm run db:reset

# Or manually drop and recreate
psql postgres
DROP DATABASE ai_tutor_platform;
CREATE DATABASE ai_tutor_platform;
\q

# Then run migrations again
npm run db:migrate
```

### Port Already in Use

```bash
# Find process using port 5173
lsof -ti:5173

# Kill the process
kill -9 $(lsof -ti:5173)

# Or use a different port
PORT=3000 npm run dev
```

### Ollama Connection Issues

```bash
# Check Ollama is running
curl http://localhost:11434/api/tags

# Restart Ollama
pkill ollama
ollama serve

# Check Ollama logs
ollama logs
```

### pgvector Extension Issues

If you can't install pgvector, the platform will automatically fall back to in-memory storage:

```bash
# Disable pgvector in .env
USE_PGVECTOR=false
```

## Next Steps

After successful installation:

1. Read the [Quick Start Tutorial](Quick-Start-Tutorial)
2. Configure [Environment Variables](Configuration-Guide)
3. Explore [Features](Features)
4. Set up [Local Embeddings](GraphRAG-Knowledge-System#local-embeddings) (optional, zero-cost)

## Updating the Platform

```bash
# Pull latest changes
git pull origin main

# Install new dependencies
npm install

# Run new migrations
npm run db:migrate

# Restart development server
npm run dev
```

## Uninstalling

```bash
# Stop development server (Ctrl+C)

# Stop Ollama (if running)
pkill ollama

# Drop database
psql postgres
DROP DATABASE ai_tutor_platform;
\q

# Remove project directory
cd ..
rm -rf CI
```

---

*Last updated: November 22, 2025*  
*Platform Version: 1.1.0*

**Need help?** Check the [Troubleshooting](Troubleshooting) guide or [Common Issues](Common-Issues).
