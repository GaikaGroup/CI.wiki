# Quick Start Tutorial

Get up and running with the AI Tutor Platform in 5 minutes!

## Prerequisites

Before starting, make sure you have:
- ✅ Node.js 18+ installed
- ✅ PostgreSQL running
- ✅ OpenAI API key (get one at https://platform.openai.com/)

## Step 1: Clone and Install (1 minute)

```bash
# Clone the repository
git clone https://github.com/GaikaGroup/CI.git
cd CI

# Install dependencies
npm install
```

## Step 2: Configure Environment (1 minute)

```bash
# Copy environment template
cp .env.example .env

# Edit .env and add your OpenAI API key
# Minimum required:
VITE_OPENAI_API_KEY=sk-your-api-key-here
DATABASE_URL="postgresql://username:password@localhost:5432/ai_tutor_platform"
```

## Step 3: Set Up Database (2 minutes)

```bash
# Create database
createdb ai_tutor_platform

# Run migrations
npm run db:generate
npm run db:migrate
```

## Step 4: Start the Application (1 minute)

```bash
# Start development server
npm run dev
```

Open your browser to **http://localhost:5173**

## Step 5: Create Your First Account

1. Click **"Sign Up"**
2. Enter your details:
   - Email: your@email.com
   - Password: (choose a secure password)
   - First Name: Your Name
   - Last Name: Your Last Name
3. Click **"Create Account"**

## Step 6: Try Your First Chat

1. You'll see the chat interface
2. Type a question: **"Explain photosynthesis"**
3. Press Enter or click Send
4. Watch the AI tutor respond!

## 🎉 Success!

You're now running the AI Tutor Platform! Here's what you can do next:

### Try Voice Mode
1. Click the microphone icon
2. Allow microphone access
3. Speak your question
4. Listen to the AI response with animated avatar

### Upload a Document
1. Click the camera icon
2. Upload a PDF or image
3. Ask questions about the document
4. The AI will reference the content

### Create a Course (Admin)
1. Go to `/admin` (if you're an admin)
2. Click "Create Course"
3. Add course details and materials
4. Assign AI agents

## Common First-Time Issues

### Port Already in Use
```bash
# Kill process on port 5173
lsof -ti:5173 | xargs kill -9

# Or use different port
PORT=3000 npm run dev
```

### Database Connection Error
```bash
# Check PostgreSQL is running
pg_isready

# Verify connection string in .env
DATABASE_URL="postgresql://user:pass@localhost:5432/ai_tutor_platform"
```

### OpenAI API Error
- Verify your API key is correct
- Check you have credits: https://platform.openai.com/account/usage
- Ensure key starts with `sk-`

## Next Steps

Now that you're up and running:

1. **Read the [Installation Guide](Installation-Guide)** for detailed setup
2. **Explore [Voice Chat System](Voice-Chat-System)** for voice features
3. **Learn about [GraphRAG](GraphRAG-Knowledge-System)** for document processing
4. **Check [API Reference](API-Reference)** for integration

## Quick Commands Reference

```bash
# Development
npm run dev              # Start dev server
npm run build            # Build for production
npm run preview          # Preview production build

# Database
npm run db:migrate       # Run migrations
npm run db:studio        # Open Prisma Studio
npm run db:backup        # Backup database

# Testing
npm run test:run         # Run all tests
npm run lint             # Check code quality
```

## Getting Help

- 📖 [Full Documentation](Home)
- 🐛 [Troubleshooting Guide](Troubleshooting)
- ❓ [FAQ](FAQ)
- 💬 [GitHub Issues](https://github.com/GaikaGroup/CI/issues)

---

**Estimated Time**: 5 minutes  
**Difficulty**: Beginner  
**Last Updated**: November 2024
