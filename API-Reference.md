# API Reference

Complete API documentation for the AI Tutor Platform.

## Base URL

```
Development: http://localhost:5173/api
Production: https://your-domain.com/api
```

## Authentication

All API endpoints (except public ones) require authentication via session cookies.

### Session Cookie

```
Cookie: session=<session-token>
```

The session cookie is automatically set after successful login and included in subsequent requests.

## Response Format

All API responses follow this standard format:

### Success Response

```json
{
  "success": true,
  "data": {
    // Response data
  }
}
```

### Error Response

```json
{
  "success": false,
  "error": "Error message describing what went wrong"
}
```

## HTTP Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| 200 | OK | Successful GET, PUT, DELETE |
| 201 | Created | Successful POST (resource created) |
| 400 | Bad Request | Invalid request data or validation error |
| 401 | Unauthorized | Not authenticated (no session) |
| 403 | Forbidden | Authenticated but no permission |
| 404 | Not Found | Resource doesn't exist |
| 500 | Internal Server Error | Server-side error |

## Authentication Endpoints

### POST /api/auth/login

Authenticate user and create session.

**Request Body**:
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response** (200):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "type": "regular"
    }
  }
}
```

**Errors**:
- 400: Missing email or password
- 401: Invalid credentials

### POST /api/auth/signup

Create new user account.

**Request Body**:
```json
{
  "email": "newuser@example.com",
  "password": "securepassword",
  "firstName": "Jane",
  "lastName": "Smith"
}
```

**Response** (201):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_456",
      "email": "newuser@example.com",
      "firstName": "Jane",
      "lastName": "Smith",
      "type": "regular"
    }
  }
}
```

**Errors**:
- 400: Missing required fields or invalid email format
- 409: Email already exists

### POST /api/auth/logout

End user session.

**Response** (200):
```json
{
  "success": true
}
```

### GET /api/auth/me

Get current authenticated user.

**Response** (200):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "email": "user@example.com",
      "firstName": "John",
      "lastName": "Doe",
      "type": "regular",
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00Z"
    }
  }
}
```

**Errors**:
- 401: Not authenticated

## Session Endpoints

### GET /api/sessions

Get all sessions for current user.

**Query Parameters**:
- `mode` (optional): Filter by mode ("fun" or "learn")
- `limit` (optional): Number of sessions to return (default: 50)
- `offset` (optional): Pagination offset (default: 0)

**Response** (200):
```json
{
  "success": true,
  "data": {
    "sessions": [
      {
        "id": "session_123",
        "title": "Learning about Photosynthesis",
        "preview": "User asked about plant biology...",
        "language": "en",
        "mode": "learn",
        "courseId": "course_456",
        "messageCount": 15,
        "createdAt": "2024-11-20T10:00:00Z",
        "updatedAt": "2024-11-20T11:30:00Z"
      }
    ],
    "total": 42,
    "limit": 50,
    "offset": 0
  }
}
```

### POST /api/sessions

Create new session.

**Request Body**:
```json
{
  "title": "New Learning Session",
  "language": "en",
  "mode": "learn",
  "courseId": "course_456"  // Optional, for learn mode
}
```

**Response** (201):
```json
{
  "success": true,
  "data": {
    "session": {
      "id": "session_789",
      "title": "New Learning Session",
      "language": "en",
      "mode": "learn",
      "courseId": "course_456",
      "createdAt": "2024-11-22T10:00:00Z"
    }
  }
}
```

### GET /api/sessions/:id

Get specific session with messages.

**Response** (200):
```json
{
  "success": true,
  "data": {
    "session": {
      "id": "session_123",
      "title": "Learning about Photosynthesis",
      "language": "en",
      "mode": "learn",
      "courseId": "course_456",
      "messages": [
        {
          "id": "msg_1",
          "type": "user",
          "content": "What is photosynthesis?",
          "createdAt": "2024-11-20T10:00:00Z"
        },
        {
          "id": "msg_2",
          "type": "assistant",
          "content": "Photosynthesis is the process...",
          "createdAt": "2024-11-20T10:00:05Z"
        }
      ]
    }
  }
}
```

**Errors**:
- 404: Session not found
- 403: Session belongs to different user

### PUT /api/sessions/:id

Update session.

**Request Body**:
```json
{
  "title": "Updated Title",
  "isHidden": false
}
```

**Response** (200):
```json
{
  "success": true,
  "data": {
    "session": {
      "id": "session_123",
      "title": "Updated Title",
      "isHidden": false
    }
  }
}
```

### DELETE /api/sessions/:id

Delete session (soft delete - sets isHidden to true).

**Response** (200):
```json
{
  "success": true
}
```

## Message Endpoints

### POST /api/messages

Create new message in session.

**Request Body**:
```json
{
  "sessionId": "session_123",
  "type": "user",
  "content": "Explain photosynthesis",
  "metadata": {
    "images": ["image_url_1"],
    "audioUrl": "audio_url"
  }
}
```

**Response** (201):
```json
{
  "success": true,
  "data": {
    "message": {
      "id": "msg_456",
      "sessionId": "session_123",
      "type": "user",
      "content": "Explain photosynthesis",
      "metadata": {},
      "createdAt": "2024-11-22T10:00:00Z"
    }
  }
}
```

### GET /api/messages/:sessionId

Get all messages for a session.

**Response** (200):
```json
{
  "success": true,
  "data": {
    "messages": [
      {
        "id": "msg_1",
        "type": "user",
        "content": "What is photosynthesis?",
        "createdAt": "2024-11-20T10:00:00Z"
      },
      {
        "id": "msg_2",
        "type": "assistant",
        "content": "Photosynthesis is...",
        "createdAt": "2024-11-20T10:00:05Z"
      }
    ]
  }
}
```

## Chat Endpoints

### POST /api/chat

Send message to AI and get response.

**Request Body**:
```json
{
  "message": "Explain photosynthesis",
  "sessionId": "session_123",
  "courseId": "course_456",  // Optional
  "language": "en",
  "provider": "openai",  // or "ollama"
  "stream": false  // Set true for streaming response
}
```

**Response** (200):
```json
{
  "success": true,
  "data": {
    "response": "Photosynthesis is the process by which plants...",
    "provider": "openai",
    "model": "gpt-3.5-turbo",
    "tokensUsed": 150
  }
}
```

**Streaming Response**:
When `stream: true`, response is sent as Server-Sent Events (SSE):

```
data: {"type":"chunk","content":"Photo"}
data: {"type":"chunk","content":"synthesis"}
data: {"type":"chunk","content":" is"}
data: {"type":"done","tokensUsed":150}
```

### POST /api/chat/second-opinion

Get second opinion from different AI provider.

**Request Body**:
```json
{
  "messageId": "msg_123",
  "sessionId": "session_456",
  "alternativeProvider": "ollama"
}
```

**Response** (200):
```json
{
  "success": true,
  "data": {
    "opinion": "Alternative perspective: Photosynthesis...",
    "provider": "ollama",
    "model": "phi3:mini",
    "divergenceLevel": "medium",
    "divergenceData": {
      "keyDifferences": ["emphasis on chlorophyll", "more detail on light reactions"]
    }
  }
}
```

## Voice Endpoints

### POST /api/voice/transcribe

Transcribe audio to text using Whisper API.

**Request**: multipart/form-data
```
audio: <audio file blob>
language: "en"  // Optional
```

**Response** (200):
```json
{
  "success": true,
  "data": {
    "transcription": "What is photosynthesis?",
    "detectedLanguage": "en",
    "duration": 2.5
  }
}
```

### POST /api/voice/synthesize

Convert text to speech using OpenAI TTS.

**Request Body**:
```json
{
  "text": "Photosynthesis is the process...",
  "language": "en",
  "voice": "alloy",  // alloy, echo, fable, onyx, nova, shimmer
  "speed": 1.0  // 0.25 to 4.0
}
```

**Response** (200):
```
Content-Type: audio/mpeg
<audio data>
```

## Course Endpoints

### GET /api/courses

Get all courses (public catalogue).

**Query Parameters**:
- `language` (optional): Filter by language
- `level` (optional): Filter by level
- `search` (optional): Search in name/description

**Response** (200):
```json
{
  "success": true,
  "data": {
    "courses": [
      {
        "id": "course_123",
        "name": "Introduction to Biology",
        "slug": "intro-biology",
        "description": "Learn the basics of biology...",
        "language": "en",
        "level": "beginner",
        "skills": ["cell biology", "genetics"],
        "status": "active",
        "createdAt": "2024-01-01T00:00:00Z"
      }
    ]
  }
}
```

### POST /api/courses

Create new course (admin only).

**Request Body**:
```json
{
  "name": "Advanced Physics",
  "description": "Deep dive into physics concepts",
  "language": "en",
  "level": "advanced",
  "skills": ["mechanics", "thermodynamics"],
  "agents": [
    {
      "id": "agent_1",
      "name": "Physics Tutor",
      "systemPrompt": "You are a physics expert..."
    }
  ]
}
```

**Response** (201):
```json
{
  "success": true,
  "data": {
    "course": {
      "id": "course_789",
      "name": "Advanced Physics",
      "slug": "advanced-physics",
      "status": "active"
    }
  }
}
```

### GET /api/courses/:id

Get specific course details.

**Response** (200):
```json
{
  "success": true,
  "data": {
    "course": {
      "id": "course_123",
      "name": "Introduction to Biology",
      "description": "Learn the basics...",
      "agents": [...],
      "materials": [...],
      "enrollmentCount": 42
    }
  }
}
```

### PUT /api/courses/:id

Update course (admin or creator only).

**Request Body**:
```json
{
  "name": "Updated Course Name",
  "description": "New description",
  "status": "active"
}
```

**Response** (200):
```json
{
  "success": true,
  "data": {
    "course": {
      "id": "course_123",
      "name": "Updated Course Name"
    }
  }
}
```

### DELETE /api/courses/:id

Delete course (admin only).

**Response** (200):
```json
{
  "success": true
}
```

## Enrollment Endpoints

### POST /api/enrollments

Enroll in a course.

**Request Body**:
```json
{
  "courseId": "course_123"
}
```

**Response** (201):
```json
{
  "success": true,
  "data": {
    "enrollment": {
      "id": "enrollment_456",
      "courseId": "course_123",
      "userId": "user_789",
      "status": "active",
      "enrolledAt": "2024-11-22T10:00:00Z"
    }
  }
}
```

### GET /api/enrollments

Get user's enrollments.

**Response** (200):
```json
{
  "success": true,
  "data": {
    "enrollments": [
      {
        "id": "enrollment_456",
        "course": {
          "id": "course_123",
          "name": "Introduction to Biology"
        },
        "status": "active",
        "progress": {
          "completedLessons": 5,
          "totalLessons": 10
        },
        "enrolledAt": "2024-11-01T00:00:00Z"
      }
    ]
  }
}
```

### DELETE /api/enrollments/:id

Unenroll from course.

**Response** (200):
```json
{
  "success": true
}
```

## Document Processing Endpoints

### POST /api/documents/upload

Upload document for OCR processing.

**Request**: multipart/form-data
```
file: <PDF or image file>
courseId: "course_123"
materialId: "material_456"
```

**Response** (201):
```json
{
  "success": true,
  "data": {
    "documentId": "doc_789",
    "extractedText": "Document content...",
    "pageCount": 5,
    "processingTime": 2.5,
    "knowledgeGraphNodes": 42
  }
}
```

### POST /api/documents/ocr

Process image with OCR.

**Request**: multipart/form-data
```
image: <image file>
language: "eng"  // Tesseract language code
```

**Response** (200):
```json
{
  "success": true,
  "data": {
    "text": "Extracted text from image...",
    "confidence": 0.95,
    "processingTime": 1.2
  }
}
```

## GraphRAG Endpoints

### POST /api/graphrag/query

Query knowledge graph for relevant content.

**Request Body**:
```json
{
  "courseId": "course_123",
  "query": "What is photosynthesis?",
  "agentId": "agent_456",  // Optional
  "limit": 10,
  "similarityThreshold": 0.5
}
```

**Response** (200):
```json
{
  "success": true,
  "data": {
    "results": [
      {
        "content": "Photosynthesis is the process...",
        "similarity": 0.92,
        "metadata": {
          "materialId": "material_123",
          "pageNumber": 5,
          "section": "Plant Biology"
        }
      }
    ],
    "queryTime": 0.15
  }
}
```

### GET /api/graphrag/stats

Get knowledge graph statistics (admin only).

**Response** (200):
```json
{
  "success": true,
  "data": {
    "totalNodes": 1523,
    "totalRelationships": 4567,
    "courseStats": [
      {
        "courseId": "course_123",
        "courseName": "Biology 101",
        "nodeCount": 456,
        "relationshipCount": 1234
      }
    ],
    "embeddingCoverage": 0.98,
    "cacheHitRate": 0.85
  }
}
```

## Admin Endpoints

### GET /api/admin/users

Get all users (admin only).

**Query Parameters**:
- `type` (optional): Filter by user type
- `isActive` (optional): Filter by active status
- `limit` (optional): Results per page
- `offset` (optional): Pagination offset

**Response** (200):
```json
{
  "success": true,
  "data": {
    "users": [
      {
        "id": "user_123",
        "email": "user@example.com",
        "firstName": "John",
        "lastName": "Doe",
        "type": "regular",
        "isActive": true,
        "createdAt": "2024-01-01T00:00:00Z"
      }
    ],
    "total": 156,
    "limit": 50,
    "offset": 0
  }
}
```

### PUT /api/admin/users/:id

Update user (admin only).

**Request Body**:
```json
{
  "type": "admin",
  "isActive": true
}
```

**Response** (200):
```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_123",
      "type": "admin",
      "isActive": true
    }
  }
}
```

### GET /api/admin/analytics

Get platform analytics (admin only).

**Response** (200):
```json
{
  "success": true,
  "data": {
    "users": {
      "total": 156,
      "active": 142,
      "newThisMonth": 23
    },
    "sessions": {
      "total": 3456,
      "thisMonth": 567
    },
    "courses": {
      "total": 12,
      "active": 10
    },
    "apiUsage": {
      "openai": {
        "totalTokens": 1234567,
        "estimatedCost": 12.34
      },
      "ollama": {
        "totalRequests": 5678
      }
    }
  }
}
```

## Rate Limiting

API endpoints are rate-limited to prevent abuse:

| Endpoint Type | Limit | Window |
|---------------|-------|--------|
| Authentication | 5 requests | 15 minutes |
| Chat | 60 requests | 1 minute |
| Voice | 30 requests | 1 minute |
| Document Upload | 10 requests | 1 minute |
| GraphRAG Query | 100 requests | 1 minute |
| General | 100 requests | 1 minute |

Rate limit headers are included in responses:
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1700000000
```

## Error Codes

| Code | Message | Description |
|------|---------|-------------|
| AUTH_REQUIRED | Authentication required | No session cookie provided |
| INVALID_CREDENTIALS | Invalid email or password | Login failed |
| EMAIL_EXISTS | Email already registered | Signup with existing email |
| INVALID_INPUT | Invalid request data | Validation error |
| NOT_FOUND | Resource not found | Requested resource doesn't exist |
| FORBIDDEN | Access denied | User lacks permission |
| RATE_LIMIT | Rate limit exceeded | Too many requests |
| SERVER_ERROR | Internal server error | Unexpected server error |

## Webhooks

The platform supports webhooks for real-time notifications:

### Configuring Webhooks

```json
POST /api/admin/webhooks
{
  "url": "https://your-server.com/webhook",
  "events": ["session.created", "enrollment.created"],
  "secret": "your-webhook-secret"
}
```

### Webhook Events

- `session.created`: New session created
- `session.updated`: Session updated
- `enrollment.created`: User enrolled in course
- `course.created`: New course created
- `message.created`: New message in session

### Webhook Payload

```json
{
  "event": "session.created",
  "timestamp": "2024-11-22T10:00:00Z",
  "data": {
    "sessionId": "session_123",
    "userId": "user_456",
    "courseId": "course_789"
  },
  "signature": "sha256=..."
}
```

---

*Last updated: November 22, 2025*  
*Platform Version: 1.1.0*

**Related Documentation**:
- [Authentication Guide](Authentication-Guide)
- [Testing Guide](Testing-Guide)
- [Security Features](Security-Features)
