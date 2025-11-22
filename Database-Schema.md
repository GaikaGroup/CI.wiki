# Database Schema

Complete database schema documentation for the AI Tutor Platform.

## Overview

The platform uses **PostgreSQL** as the primary database with the **pgvector** extension for vector similarity search. The schema is managed using **Prisma ORM**.

## Entity Relationship Diagram

```
┌─────────────┐
│    User     │
└──────┬──────┘
       │
       ├──────────────────────────────────────┐
       │                                      │
       ▼                                      ▼
┌─────────────┐                      ┌──────────────┐
│   Session   │                      │  Enrollment  │
└──────┬──────┘                      └──────┬───────┘
       │                                    │
       │                                    │
       ▼                                    ▼
┌─────────────┐                      ┌──────────────┐
│   Message   │                      │    Course    │
└──────┬──────┘                      └──────┬───────┘
       │                                    │
       │                                    │
       ▼                                    ▼
┌──────────────────┐            ┌────────────────────────┐
│ SecondOpinion    │            │ KnowledgeGraphNode     │
└──────────────────┘            └────────┬───────────────┘
                                         │
                                         ▼
                            ┌────────────────────────────┐
                            │ KnowledgeGraphRelationship │
                            └────────────────────────────┘
```

## Tables

### User

Stores user accounts and authentication information.

**Table Name**: `users`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique user identifier |
| email | String (255) | UNIQUE, NOT NULL | User email address |
| firstName | String (100) | NOT NULL | User's first name |
| lastName | String (100) | NOT NULL | User's last name |
| password | String (255) | NOT NULL | Hashed password (bcrypt) |
| type | String (20) | DEFAULT 'regular' | User type: 'admin' or 'regular' |
| isActive | Boolean | DEFAULT true | Account active status |
| createdAt | DateTime | DEFAULT now() | Account creation timestamp |
| updatedAt | DateTime | AUTO UPDATE | Last update timestamp |

**Indexes**:
- `idx_user_email` on `email`
- `idx_user_type` on `type`
- `idx_user_stats` on `(isActive, createdAt)`

**Relations**:
- One-to-Many: Sessions
- One-to-Many: Enrollments
- One-to-Many: Created Courses
- One-to-Many: User Preferences
- One-to-Many: Course Reports (as reporter)
- One-to-Many: Course Reports (as reviewer)
- One-to-Many: System Logs
- One-to-Many: Second Opinions
- One-to-Many: Opinion Feedback

**Example**:
```sql
SELECT * FROM users WHERE email = 'user@example.com';
```

### Session

Stores chat sessions between users and AI tutors.

**Table Name**: `sessions`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique session identifier |
| userId | String | FOREIGN KEY → users.id | Session owner |
| courseId | String | FOREIGN KEY → courses.id, NULL | Associated course (learn mode) |
| title | String (500) | NOT NULL | Session title |
| preview | Text | NULL | Session preview text |
| language | String (10) | DEFAULT 'en' | Session language (en, ru, es) |
| mode | String (20) | DEFAULT 'fun' | Mode: 'fun' or 'learn' |
| isHidden | Boolean | DEFAULT false | Soft delete flag |
| messageCount | Integer | DEFAULT 0 | Number of messages |
| createdAt | DateTime | DEFAULT now() | Creation timestamp |
| updatedAt | DateTime | AUTO UPDATE | Last update timestamp |

**Indexes**:
- `idx_user_sessions` on `(userId, updatedAt DESC)`
- `idx_course_sessions` on `(courseId, updatedAt DESC)`
- `idx_session_search` on `(title, preview)`
- `idx_session_visibility` on `isHidden`
- `idx_user_sessions_visibility` on `(userId, isHidden, updatedAt DESC)`
- `idx_sessions_date_range` on `(userId, createdAt DESC, updatedAt DESC)`
- `idx_session_stats` on `createdAt`

**Relations**:
- Many-to-One: User
- Many-to-One: Course (optional)
- One-to-Many: Messages
- One-to-Many: Second Opinions

**Cascade Behavior**:
- ON DELETE User: CASCADE (delete sessions when user deleted)
- ON DELETE Course: SET NULL (keep sessions when course deleted)

**Example**:
```sql
SELECT * FROM sessions 
WHERE user_id = 'user_123' 
  AND is_hidden = false 
ORDER BY updated_at DESC 
LIMIT 20;
```

### Message

Stores individual messages within sessions.

**Table Name**: `messages`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique message identifier |
| sessionId | String | FOREIGN KEY → sessions.id | Parent session |
| type | String (20) | NOT NULL | Message type: 'user' or 'assistant' |
| content | Text | NOT NULL | Message content |
| metadata | JSON | NULL | Additional data (audio, images, etc.) |
| createdAt | DateTime | DEFAULT now() | Creation timestamp |

**Indexes**:
- `idx_session_messages` on `(sessionId, createdAt)`
- `idx_message_role` on `(sessionId, type)`
- `idx_message_stats` on `createdAt`

**Relations**:
- Many-to-One: Session
- One-to-Many: Second Opinions (as primary message)
- One-to-One: Second Opinion (as opinion message)

**Cascade Behavior**:
- ON DELETE Session: CASCADE (delete messages when session deleted)

**Metadata Structure**:
```json
{
  "audioUrl": "https://...",
  "images": ["url1", "url2"],
  "timestamp": 1700000000,
  "secondOpinion": {
    "requested": true,
    "provider": "ollama"
  }
}
```

**Example**:
```sql
SELECT * FROM messages 
WHERE session_id = 'session_123' 
ORDER BY created_at ASC;
```

### Course

Stores course information and configuration.

**Table Name**: `courses`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique course identifier |
| name | String (255) | NOT NULL | Course name |
| slug | String (100) | UNIQUE, NOT NULL | URL-friendly identifier |
| description | Text | NULL | Course description |
| language | String (10) | NOT NULL | Course language |
| level | String (50) | NOT NULL | Difficulty level |
| skills | JSON | NULL | Array of skills taught |
| settings | JSON | NULL | Course settings |
| practice | JSON | NULL | Practice mode configuration |
| exam | JSON | NULL | Exam mode configuration |
| agents | JSON | NULL | AI agents configuration |
| orchestrationAgent | JSON | NULL | Orchestration agent config |
| materials | JSON | NULL | Course materials |
| llmSettings | JSON | NULL | LLM provider settings |
| creatorId | String | FOREIGN KEY → users.id | Course creator |
| creatorRole | String (20) | DEFAULT 'admin' | Creator's role |
| status | String (20) | DEFAULT 'active' | Course status |
| isActive | Boolean | DEFAULT true | Active flag |
| createdAt | DateTime | DEFAULT now() | Creation timestamp |
| updatedAt | DateTime | AUTO UPDATE | Last update timestamp |

**Indexes**:
- `idx_courses_creator` on `creatorId`
- `idx_courses_status` on `status`
- `idx_courses_language` on `language`
- `idx_courses_name` on `name`
- `idx_courses_slug` on `slug`

**Relations**:
- Many-to-One: User (creator)
- One-to-Many: Enrollments
- One-to-Many: Sessions
- One-to-Many: Course Reports
- One-to-Many: Knowledge Graph Nodes

**Example**:
```sql
SELECT * FROM courses 
WHERE status = 'active' 
  AND language = 'en' 
ORDER BY created_at DESC;
```

### Enrollment

Tracks user enrollments in courses.

**Table Name**: `enrollments`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique enrollment identifier |
| userId | String | FOREIGN KEY → users.id | Enrolled user |
| courseId | String | FOREIGN KEY → courses.id | Enrolled course |
| status | String (20) | DEFAULT 'active' | Status: active, completed, dropped |
| progress | JSON | NULL | Progress tracking data |
| enrolledAt | DateTime | DEFAULT now() | Enrollment timestamp |
| completedAt | DateTime | NULL | Completion timestamp |
| updatedAt | DateTime | AUTO UPDATE | Last update timestamp |

**Indexes**:
- `idx_enrollments_user` on `userId`
- `idx_enrollments_course` on `courseId`
- `idx_enrollments_status` on `status`

**Unique Constraints**:
- `(userId, courseId)` - User can only enroll once per course

**Relations**:
- Many-to-One: User
- Many-to-One: Course

**Cascade Behavior**:
- ON DELETE User: CASCADE
- ON DELETE Course: CASCADE

**Progress Structure**:
```json
{
  "completedLessons": 5,
  "totalLessons": 10,
  "lastAccessedAt": "2024-11-22T10:00:00Z",
  "quizScores": [85, 90, 78]
}
```

**Example**:
```sql
SELECT e.*, c.name as course_name 
FROM enrollments e
JOIN courses c ON e.course_id = c.id
WHERE e.user_id = 'user_123' 
  AND e.status = 'active';
```

### UserPreference

Stores user preferences and settings.

**Table Name**: `user_preferences`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique preference identifier |
| userId | String | FOREIGN KEY → users.id | User |
| key | String (100) | NOT NULL | Preference key |
| value | JSON | NOT NULL | Preference value |
| createdAt | DateTime | DEFAULT now() | Creation timestamp |
| updatedAt | DateTime | AUTO UPDATE | Last update timestamp |

**Indexes**:
- `idx_user_preferences_user` on `userId`

**Unique Constraints**:
- `(userId, key)` - One value per key per user

**Relations**:
- Many-to-One: User

**Cascade Behavior**:
- ON DELETE User: CASCADE

**Common Preference Keys**:
- `theme`: UI theme preference
- `language`: Preferred language
- `voiceSettings`: Voice mode preferences
- `notificationSettings`: Notification preferences

**Example**:
```sql
SELECT * FROM user_preferences 
WHERE user_id = 'user_123' 
  AND key = 'voiceSettings';
```

### CourseReport

Stores reports about courses (moderation).

**Table Name**: `course_reports`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique report identifier |
| courseId | String | FOREIGN KEY → courses.id | Reported course |
| reporterId | String | FOREIGN KEY → users.id | User who reported |
| reason | String (255) | NOT NULL | Report reason |
| description | Text | NULL | Detailed description |
| status | String (20) | DEFAULT 'pending' | Status: pending, reviewed, resolved, dismissed |
| priority | String (20) | DEFAULT 'medium' | Priority: low, medium, high, critical |
| metadata | JSON | NULL | Additional report data |
| reviewedBy | String | FOREIGN KEY → users.id, NULL | Reviewing admin |
| reviewedAt | DateTime | NULL | Review timestamp |
| createdAt | DateTime | DEFAULT now() | Report timestamp |
| updatedAt | DateTime | AUTO UPDATE | Last update timestamp |

**Indexes**:
- `idx_course_reports_course` on `courseId`
- `idx_course_reports_reporter` on `reporterId`
- `idx_course_reports_status` on `status`
- `idx_course_reports_created` on `createdAt`

**Relations**:
- Many-to-One: Course
- Many-to-One: User (reporter)
- Many-to-One: User (reviewer, optional)

**Cascade Behavior**:
- ON DELETE Course: CASCADE

**Example**:
```sql
SELECT * FROM course_reports 
WHERE status = 'pending' 
ORDER BY priority DESC, created_at ASC;
```

### SystemLog

Stores system-wide logs for auditing and debugging.

**Table Name**: `system_logs`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique log identifier |
| userId | String | FOREIGN KEY → users.id, NULL | Associated user |
| level | String (20) | NOT NULL | Log level: error, warn, info, debug |
| category | String (50) | NOT NULL | Log category |
| message | Text | NOT NULL | Log message |
| metadata | JSON | NULL | Additional log data |
| createdAt | DateTime | DEFAULT now() | Log timestamp |

**Indexes**:
- `idx_system_logs_user` on `userId`
- `idx_system_logs_level` on `level`
- `idx_system_logs_category` on `category`
- `idx_system_logs_created` on `createdAt`

**Relations**:
- Many-to-One: User (optional)

**Cascade Behavior**:
- ON DELETE User: SET NULL

**Categories**:
- `auth`: Authentication events
- `course`: Course operations
- `enrollment`: Enrollment events
- `session`: Session operations
- `api`: API calls
- `error`: Error events

**Example**:
```sql
SELECT * FROM system_logs 
WHERE level = 'error' 
  AND created_at > NOW() - INTERVAL '24 hours'
ORDER BY created_at DESC;
```

### SecondOpinion

Stores second opinion requests and responses.

**Table Name**: `second_opinions`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique opinion identifier |
| primaryMessageId | String | FOREIGN KEY → messages.id | Original AI response |
| opinionMessageId | String | FOREIGN KEY → messages.id, UNIQUE | Second opinion response |
| sessionId | String | FOREIGN KEY → sessions.id | Parent session |
| userId | String | FOREIGN KEY → users.id | Requesting user |
| primaryProvider | String (50) | NOT NULL | Original provider (openai/ollama) |
| opinionProvider | String (50) | NOT NULL | Second opinion provider |
| primaryModel | String (100) | NULL | Original model name |
| opinionModel | String (100) | NULL | Second opinion model name |
| divergenceLevel | String (20) | NULL | Divergence: low, medium, high |
| divergenceData | JSON | NULL | Detailed divergence analysis |
| requestType | String (20) | DEFAULT 'automatic' | Type: automatic, manual |
| createdAt | DateTime | DEFAULT now() | Request timestamp |

**Indexes**:
- `idx_second_opinion_primary` on `primaryMessageId`
- `idx_second_opinion_session` on `sessionId`
- `idx_second_opinion_user` on `userId`
- `idx_second_opinion_created` on `createdAt`
- `idx_second_opinion_provider` on `opinionProvider`

**Relations**:
- Many-to-One: Message (primary)
- One-to-One: Message (opinion)
- Many-to-One: Session
- Many-to-One: User
- One-to-Many: Opinion Feedback

**Cascade Behavior**:
- ON DELETE Message: CASCADE
- ON DELETE Session: CASCADE
- ON DELETE User: CASCADE

**Divergence Data Structure**:
```json
{
  "keyDifferences": [
    "Primary emphasized X, opinion emphasized Y",
    "Different approach to solving problem"
  ],
  "similarityScore": 0.75,
  "conflictingPoints": ["point1", "point2"]
}
```

**Example**:
```sql
SELECT * FROM second_opinions 
WHERE user_id = 'user_123' 
  AND divergence_level = 'high'
ORDER BY created_at DESC;
```

### OpinionFeedback

Stores user feedback on second opinions.

**Table Name**: `opinion_feedback`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique feedback identifier |
| opinionId | String | FOREIGN KEY → second_opinions.id | Second opinion |
| userId | String | FOREIGN KEY → users.id | User providing feedback |
| helpful | Boolean | NOT NULL | Was opinion helpful? |
| comment | Text | NULL | Optional comment |
| createdAt | DateTime | DEFAULT now() | Feedback timestamp |

**Indexes**:
- `idx_feedback_opinion` on `opinionId`
- `idx_feedback_user` on `userId`
- `idx_feedback_helpful` on `helpful`

**Unique Constraints**:
- `(opinionId, userId)` - One feedback per opinion per user

**Relations**:
- Many-to-One: Second Opinion
- Many-to-One: User

**Cascade Behavior**:
- ON DELETE SecondOpinion: CASCADE
- ON DELETE User: CASCADE

**Example**:
```sql
SELECT 
  COUNT(*) as total,
  SUM(CASE WHEN helpful THEN 1 ELSE 0 END) as helpful_count
FROM opinion_feedback 
WHERE opinion_id = 'opinion_123';
```

### KnowledgeGraphNode

Stores document chunks with vector embeddings for GraphRAG.

**Table Name**: `knowledge_graph_nodes`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique node identifier |
| materialId | String (255) | NOT NULL | Source material identifier |
| courseId | String | FOREIGN KEY → courses.id | Associated course |
| content | Text | NOT NULL | Chunk content |
| chunkIndex | Integer | NOT NULL | Chunk position in document |
| metadata | JSON | NULL | Additional metadata |
| embedding | vector(384) | NULL | Vector embedding (pgvector) |
| createdAt | DateTime | DEFAULT now() | Creation timestamp |
| updatedAt | DateTime | AUTO UPDATE | Last update timestamp |

**Indexes**:
- `idx_kg_nodes_material` on `materialId`
- `idx_kg_nodes_course` on `courseId`
- `idx_kg_nodes_created` on `createdAt`
- IVFFlat index on `embedding` (created automatically at >1000 nodes)

**Relations**:
- Many-to-One: Course
- One-to-Many: Knowledge Graph Relationships (as source)
- One-to-Many: Knowledge Graph Relationships (as target)

**Cascade Behavior**:
- ON DELETE Course: CASCADE

**Metadata Structure**:
```json
{
  "pageNumber": 5,
  "section": "Introduction",
  "documentType": "pdf",
  "author": "John Doe",
  "publicationDate": "2024-01-01"
}
```

**Vector Similarity Search**:
```sql
SELECT 
  id, 
  content, 
  metadata,
  1 - (embedding <=> '[0.1, 0.2, ...]'::vector) as similarity
FROM knowledge_graph_nodes
WHERE course_id = 'course_123'
  AND 1 - (embedding <=> '[0.1, 0.2, ...]'::vector) > 0.5
ORDER BY embedding <=> '[0.1, 0.2, ...]'::vector
LIMIT 10;
```

### KnowledgeGraphRelationship

Stores relationships between knowledge graph nodes.

**Table Name**: `knowledge_graph_relationships`

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| id | String (CUID) | PRIMARY KEY | Unique relationship identifier |
| sourceNodeId | String | FOREIGN KEY → knowledge_graph_nodes.id | Source node |
| targetNodeId | String | FOREIGN KEY → knowledge_graph_nodes.id | Target node |
| relationshipType | String (100) | NOT NULL | Type: sequential, similar_content, references |
| weight | Float | DEFAULT 1.0 | Relationship strength (0.0 to 1.0) |
| metadata | JSON | NULL | Additional relationship data |
| createdAt | DateTime | DEFAULT now() | Creation timestamp |

**Indexes**:
- `idx_kg_rel_source` on `sourceNodeId`
- `idx_kg_rel_target` on `targetNodeId`
- `idx_kg_rel_type` on `relationshipType`

**Unique Constraints**:
- `(sourceNodeId, targetNodeId, relationshipType)` - One relationship per type per node pair

**Relations**:
- Many-to-One: Knowledge Graph Node (source)
- Many-to-One: Knowledge Graph Node (target)

**Cascade Behavior**:
- ON DELETE Node: CASCADE

**Relationship Types**:
- `sequential`: Next chunk in document
- `similar_content`: Semantically similar chunks
- `references`: Explicit citation or reference
- `prerequisite`: Required prior knowledge
- `related_concept`: Related but distinct concept

**Example**:
```sql
SELECT 
  r.relationship_type,
  r.weight,
  n.content as target_content
FROM knowledge_graph_relationships r
JOIN knowledge_graph_nodes n ON r.target_node_id = n.id
WHERE r.source_node_id = 'node_123'
ORDER BY r.weight DESC;
```

## Database Migrations

Migrations are managed using Prisma Migrate.

### Running Migrations

```bash
# Generate Prisma Client
npm run db:generate

# Run migrations
npm run db:migrate

# Reset database (WARNING: deletes all data)
npm run db:reset
```

### Creating New Migrations

```bash
# After modifying schema.prisma
npx prisma migrate dev --name descriptive_migration_name
```

### Migration History

Migrations are stored in `prisma/migrations/` directory.

## Backup and Restore

### Backup Database

```bash
# Full backup
npm run db:backup

# Pre-migration backup
npm run db:backup:pre-migration
```

### Restore Database

```bash
npm run db:restore
```

## Performance Considerations

### Indexes

All frequently queried columns have indexes:
- Foreign keys
- Search fields (email, title, name)
- Filter fields (status, type, language)
- Sort fields (createdAt, updatedAt)

### Query Optimization

**Use Indexes**:
```sql
-- Good: Uses idx_user_sessions
SELECT * FROM sessions WHERE user_id = 'user_123';

-- Bad: Full table scan
SELECT * FROM sessions WHERE LOWER(title) LIKE '%search%';
```

**Limit Results**:
```sql
-- Always use LIMIT for large tables
SELECT * FROM messages 
WHERE session_id = 'session_123' 
ORDER BY created_at DESC 
LIMIT 100;
```

**Use Joins Efficiently**:
```sql
-- Good: Single query with join
SELECT s.*, u.email 
FROM sessions s
JOIN users u ON s.user_id = u.id
WHERE s.user_id = 'user_123';

-- Bad: N+1 queries
-- SELECT * FROM sessions WHERE user_id = 'user_123';
-- Then for each session: SELECT * FROM users WHERE id = ?;
```

### Connection Pooling

Configure in `.env`:
```bash
DATABASE_URL="postgresql://user:pass@localhost:5432/db?connection_limit=5&pool_timeout=10"
```

## Data Integrity

### Foreign Key Constraints

All relationships use foreign key constraints to ensure referential integrity.

### Cascade Deletes

Configured to automatically clean up related data:
- Delete User → Delete Sessions, Enrollments, Preferences
- Delete Session → Delete Messages, Second Opinions
- Delete Course → Delete Enrollments, Knowledge Graph Nodes

### Unique Constraints

Prevent duplicate data:
- User email must be unique
- Course slug must be unique
- User can only enroll once per course
- One feedback per opinion per user

## Monitoring

### Database Size

```sql
SELECT 
  pg_size_pretty(pg_database_size('ai_tutor_platform')) as database_size;
```

### Table Sizes

```sql
SELECT 
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) as size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;
```

### Active Connections

```sql
SELECT 
  count(*) as connections,
  state
FROM pg_stat_activity
WHERE datname = 'ai_tutor_platform'
GROUP BY state;
```

---

*Last updated: November 22, 2025*  
*Platform Version: 1.1.0*

**Related Documentation**:
- [Installation Guide](Installation-Guide)
- [API Reference](API-Reference)
- [GraphRAG Knowledge System](GraphRAG-Knowledge-System)
