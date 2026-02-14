# Codeसेतु - Design Document

## System Architecture

CodeSetu follows a microservices architecture with clear separation between frontend, backend services, and external integrations.

```
┌─────────────────────────────────────────────────────────────┐
│                        Client Layer                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Web App    │  │  Mobile Web  │  │  PWA Client  │      │
│  │  (React)     │  │  (Responsive)│  │              │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
                    ┌───────┴───────┐
                    │   CDN + WAF    │
                    │  (CloudFlare)  │
                    └───────┬───────┘
                            │
                    ┌───────┴───────┐
                    │  API Gateway   │
                    │ (Kong/Traefik) │
                    └───────┬───────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                     Backend Services                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Auth       │  │   Learning   │  │  Playground  │      │
│  │   Service    │  │   Service    │  │   Service    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Collaboration│  │  Gamification│  │   AI/Chat    │      │
│  │   Service    │  │   Service    │  │   Service    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                      Data Layer                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  PostgreSQL  │  │    Redis     │  │   MongoDB    │      │
│  │  (Primary)   │  │   (Cache)    │  │  (Logs/Docs) │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                  External Services                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  LLM API     │  │  Code Runner │  │ Object Store │      │
│  │(OpenAI/Claude)│  │  (Docker)    │  │  (MinIO/S3)  │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

### Architecture Principles
- **Microservices**: Independent, scalable services with single responsibilities
- **Event-Driven**: Asynchronous communication via message queues (RabbitMQ/Kafka)
- **API-First**: RESTful APIs with GraphQL for complex queries
- **Cloud-Native**: Containerized deployment with Kubernetes orchestration
- **Security-First**: Zero-trust architecture with service mesh (Istio/Linkerd)
- **Database per Service**: Each microservice owns its data

## Frontend Design

### Technology Stack
- **Framework**: React 18+ with TypeScript
- **State Management**: Redux Toolkit + RTK Query
- **Real-Time**: Socket.io Client
- **UI Components**: Material-UI (MUI) / Tailwind CSS
- **Code Editor**: Monaco Editor (VS Code engine)
- **Build Tool**: Vite
- **Testing**: Jest + React Testing Library + Cypress

### Component Architecture

```
src/
├── components/
│   ├── common/           # Reusable UI components
│   ├── playground/       # Code editor components
│   ├── learning/         # Learning module components
│   ├── collaboration/    # Real-time editing components
│   └── gamification/     # Badges, leaderboards, etc.
├── features/             # Feature-based modules
│   ├── auth/
│   ├── editor/
│   ├── chat/
│   └── voice/
├── hooks/                # Custom React hooks
├── services/             # API integration layer
├── store/                # Redux store configuration
├── utils/                # Helper functions
└── styles/               # Global styles and themes
```

### Key Frontend Features

#### Code Playground Component
```typescript
interface PlaygroundProps {
  language: string;
  initialCode: string;
  readOnly: boolean;
  onExecute: (code: string) => Promise<ExecutionResult>;
  collaborationSession?: string;
}
```

- Monaco Editor integration with language-specific syntax
- Split-pane layout: editor, console, output
- Toolbar with run, save, share, settings
- Real-time collaboration cursors and selections

#### Real-Time Collaboration UI
- User avatars with presence indicators
- Live cursor tracking with user colors
- Change highlights and animations
- Session participant list
- Conflict resolution UI

#### Theme System
- CSS variables for dynamic theming
- Dark/Light mode toggle with system preference detection
- Persistent user preferences in localStorage
- Smooth transitions between themes

## Backend Design

### Microservices Overview

#### 1. Authentication Service
- **Technology**: Node.js + Express + Passport.js
- **Database**: PostgreSQL + Redis (sessions)
- **Responsibilities**:
  - User registration and login
  - JWT token generation and validation
  - OAuth integration (Google, GitHub, Microsoft)
  - Session management
  - Role-based access control (RBAC)
  - Multi-factor authentication (MFA)

#### 2. Playground Service
- **Technology**: Go + Gin framework
- **Database**: Redis (caching), MongoDB (logs)
- **Responsibilities**:
  - Code execution in sandboxed containers
  - Language runtime management
  - Resource limitation and timeout handling
  - Output capture and streaming
  - File system management
  - Job queuing with RabbitMQ

#### 3. Learning Service
- **Technology**: Node.js + NestJS
- **Database**: PostgreSQL + Redis
- **Responsibilities**:
  - Module and lesson management
  - Progress tracking
  - Assessment and grading
  - Personalized recommendations
  - Content delivery
  - Analytics and reporting

#### 4. Collaboration Service
- **Technology**: Node.js + Socket.io
- **Database**: Redis (state), PostgreSQL (sessions)
- **Responsibilities**:
  - WebSocket connection management
  - Operational Transformation (OT) for conflict resolution
  - Session state synchronization
  - User presence tracking
  - Real-time event broadcasting

#### 5. Gamification Service
- **Technology**: Python + FastAPI
- **Database**: PostgreSQL + Redis
- **Responsibilities**:
  - Points and rewards calculation
  - Achievement tracking
  - Leaderboard management
  - Streak tracking
  - Challenge generation
  - Event processing via message queue

#### 6. AI/Chat Service
- **Technology**: Python + FastAPI
- **Database**: MongoDB (chat history), Redis (cache)
- **Responsibilities**:
  - LLM API integration (OpenAI, Anthropic, local models)
  - Context management for conversations
  - Code analysis and suggestions
  - Voice-to-text processing
  - Response streaming

### API Design

#### RESTful Endpoints
```
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/users/profile
PUT    /api/users/profile
POST   /api/playground/execute
GET    /api/playground/languages
GET    /api/learning/modules
POST   /api/learning/progress
GET    /api/gamification/leaderboard
POST   /api/chat/message
GET    /api/chat/history
POST   /api/collaboration/session
GET    /api/collaboration/session/:id
```

#### WebSocket Events
```
// Collaboration
connect
disconnect
join-session
leave-session
code-change
cursor-move
user-joined
user-left

// Chat
message-sent
typing-start
typing-stop
```

### Code Execution Architecture

```
┌─────────────┐
│   Client    │
└──────┬──────┘
       │ POST /execute
       ▼
┌─────────────────┐
│ Playground API  │
└──────┬──────────┘
       │ Queue Job
       ▼
┌─────────────────┐
│  Job Queue      │
│  (RabbitMQ)     │
└──────┬──────────┘
       │
       ▼
┌─────────────────┐
│ Execution Worker│
│  (Docker Pool)  │
└──────┬──────────┘
       │
       ▼
┌─────────────────┐
│ Sandboxed       │
│ Container       │
│ (Timeout: 30s)  │
│ (Memory: 512MB) │
│ (CPU: 1 core)   │
└──────┬──────────┘
       │ Result
       ▼
┌─────────────────┐
│  Result Cache   │
│    (Redis)      │
└─────────────────┘
```

### Security Measures
- Container isolation with resource limits (cgroups)
- Network restrictions (no outbound internet)
- File system restrictions (read-only base, temp write)
- Execution timeout enforcement
- Code scanning for malicious patterns
- Rate limiting per user
- Input sanitization and validation

## AI Integration

### LLM Integration Architecture

```
┌──────────────┐
│   User Query │
└──────┬───────┘
       │
       ▼
┌──────────────────┐
│  Context Builder │
│  - Code context  │
│  - Chat history  │
│  - User profile  │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  Prompt Template │
│  Engine          │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  LLM API         │
│  (OpenAI/Claude/ │
│   Local Model)   │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  Response Parser │
│  & Formatter     │
└──────┬───────────┘
       │
       ▼
┌──────────────────┐
│  Client Response │
└──────────────────┘
```

### AI Features Implementation

#### Code Assistance
- **Model Options**: GPT-4, Claude 3, Llama 3 (local), CodeLlama
- **Context Window**: 8K-128K tokens depending on model
- **Features**:
  - Code explanation and documentation
  - Bug detection and fixes
  - Code optimization suggestions
  - Best practices recommendations
  - Code completion and generation

#### Voice Assistant
- **Speech-to-Text**: Whisper API / Google Speech-to-Text / Local Whisper
- **Text-to-Speech**: Google TTS / ElevenLabs / Local TTS
- **Processing Flow**:
  1. Audio capture from browser
  2. Stream to STT service
  3. Process text command
  4. Generate response via LLM
  5. Convert to speech (optional)
  6. Stream back to client

#### Learning Path Personalization
- **Model**: Custom ML model (scikit-learn/TensorFlow)
- **Features**:
  - User skill assessment
  - Content difficulty matching
  - Progress prediction
  - Adaptive challenge selection
  - Recommendation engine

### AI Service Design

```python
class AIService:
    def __init__(self):
        self.llm_client = self._init_llm_client()
        self.context_manager = ContextManager()
        self.cache = RedisCache()
    
    def _init_llm_client(self):
        # Support multiple LLM providers
        provider = os.getenv('LLM_PROVIDER', 'openai')
        if provider == 'openai':
            return OpenAIClient()
        elif provider == 'anthropic':
            return AnthropicClient()
        elif provider == 'local':
            return LocalLLMClient()
    
    async def get_code_assistance(
        self, 
        code: str, 
        query: str, 
        user_context: dict
    ) -> str:
        # Build context
        context = self.context_manager.build_context(
            code, query, user_context
        )
        
        # Check cache
        cache_key = hash(context)
        if cached := await self.cache.get(cache_key):
            return cached
        
        # Call LLM
        response = await self.llm_client.complete(
            prompt=self.build_prompt(context),
            temperature=0.7,
            max_tokens=1000
        )
        
        # Cache result
        await self.cache.set(cache_key, response, ttl=3600)
        
        return response
```

## Database Design

### PostgreSQL Schema

#### Users Table
```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'learner',
    language_preference VARCHAR(10) DEFAULT 'en',
    theme_preference VARCHAR(10) DEFAULT 'light',
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_username ON users(username);
```

#### Learning Modules Table
```sql
CREATE TABLE learning_modules (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    description TEXT,
    difficulty_level INTEGER CHECK (difficulty_level BETWEEN 1 AND 5),
    language VARCHAR(50) NOT NULL,
    content JSONB NOT NULL,
    order_index INTEGER,
    created_at TIMESTAMP DEFAULT NOW(),
    updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_modules_difficulty ON learning_modules(difficulty_level);
CREATE INDEX idx_modules_language ON learning_modules(language);
```

#### User Progress Table
```sql
CREATE TABLE user_progress (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    module_id UUID REFERENCES learning_modules(id) ON DELETE CASCADE,
    status VARCHAR(20) DEFAULT 'not_started',
    completion_percentage INTEGER DEFAULT 0,
    last_accessed TIMESTAMP,
    completed_at TIMESTAMP,
    UNIQUE(user_id, module_id)
);

CREATE INDEX idx_progress_user ON user_progress(user_id);
CREATE INDEX idx_progress_module ON user_progress(module_id);
```

#### Gamification Tables
```sql
CREATE TABLE user_points (
    user_id UUID PRIMARY KEY REFERENCES users(id) ON DELETE CASCADE,
    total_points INTEGER DEFAULT 0,
    current_streak INTEGER DEFAULT 0,
    longest_streak INTEGER DEFAULT 0,
    level INTEGER DEFAULT 1,
    last_activity_date DATE
);

CREATE TABLE achievements (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(100) NOT NULL,
    description TEXT,
    icon_url VARCHAR(255),
    points_required INTEGER,
    badge_type VARCHAR(50)
);

CREATE TABLE user_achievements (
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    achievement_id UUID REFERENCES achievements(id) ON DELETE CASCADE,
    earned_at TIMESTAMP DEFAULT NOW(),
    PRIMARY KEY (user_id, achievement_id)
);
```

#### Collaboration Sessions Table
```sql
CREATE TABLE collaboration_sessions (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    owner_id UUID REFERENCES users(id),
    session_name VARCHAR(255),
    language VARCHAR(50),
    code_content TEXT,
    is_active BOOLEAN DEFAULT true,
    created_at TIMESTAMP DEFAULT NOW(),
    expires_at TIMESTAMP
);

CREATE TABLE session_participants (
    session_id UUID REFERENCES collaboration_sessions(id) ON DELETE CASCADE,
    user_id UUID REFERENCES users(id) ON DELETE CASCADE,
    joined_at TIMESTAMP DEFAULT NOW(),
    role VARCHAR(20) DEFAULT 'editor',
    PRIMARY KEY (session_id, user_id)
);

CREATE INDEX idx_sessions_active ON collaboration_sessions(is_active);
CREATE INDEX idx_sessions_owner ON collaboration_sessions(owner_id);
```

### Redis Cache Structure

```
# Session tokens
session:{token} -> {user_id, expires_at}

# User presence
presence:{user_id} -> {status, last_seen}

# Code execution results
exec:{hash} -> {output, status, timestamp}

# Leaderboard (Redis Sorted Sets)
leaderboard:global -> sorted set by points
leaderboard:weekly -> sorted set by points (with TTL)

# Rate limiting
ratelimit:{user_id}:{endpoint} -> counter with TTL

# Real-time session state
collab:{session_id}:state -> {code, cursors, participants}
collab:{session_id}:lock -> distributed lock for OT

# API response cache
api:cache:{endpoint}:{params_hash} -> response with TTL
```

### MongoDB Collections

#### Code Execution Logs
```javascript
{
  _id: ObjectId,
  user_id: UUID,
  language: String,
  code: String,
  output: String,
  execution_time_ms: Number,
  memory_used_mb: Number,
  status: String,
  timestamp: ISODate,
  error: String
}

// Indexes
db.execution_logs.createIndex({ user_id: 1, timestamp: -1 })
db.execution_logs.createIndex({ timestamp: 1 }, { expireAfterSeconds: 7776000 }) // 90 days TTL
```

#### Chat History
```javascript
{
  _id: ObjectId,
  user_id: UUID,
  session_id: String,
  messages: [
    {
      role: String, // 'user' or 'assistant'
      content: String,
      timestamp: ISODate,
      code_context: String
    }
  ],
  created_at: ISODate,
  updated_at: ISODate
}

// Indexes
db.chat_history.createIndex({ user_id: 1, session_id: 1 })
db.chat_history.createIndex({ created_at: 1 }, { expireAfterSeconds: 2592000 }) // 30 days TTL
```

## Real-Time Collaboration Design

### Operational Transformation (OT)

CodeSync AI uses Operational Transformation to handle concurrent edits without conflicts.

#### OT Algorithm
```javascript
class OperationalTransform {
  transform(op1, op2) {
    // Transform operation op1 against op2
    // Returns transformed op1'
    if (op1.type === 'insert' && op2.type === 'insert') {
      if (op1.position < op2.position) {
        return op1;
      } else if (op1.position > op2.position) {
        return { ...op1, position: op1.position + op2.text.length };
      } else {
        // Same position, use user_id for tie-breaking
        return op1.user_id < op2.user_id ? op1 : 
          { ...op1, position: op1.position + op2.text.length };
      }
    }
    
    if (op1.type === 'delete' && op2.type === 'delete') {
      // Handle overlapping deletes
      if (op1.position < op2.position) {
        return op1;
      } else if (op1.position >= op2.position + op2.length) {
        return { ...op1, position: op1.position - op2.length };
      } else {
        // Overlapping delete - adjust
        return { ...op1, position: op2.position, length: op1.length - op2.length };
      }
    }
    
    if (op1.type === 'insert' && op2.type === 'delete') {
      if (op1.position <= op2.position) {
        return op1;
      } else if (op1.position >= op2.position + op2.length) {
        return { ...op1, position: op1.position - op2.length };
      } else {
        return { ...op1, position: op2.position };
      }
    }
    
    if (op1.type === 'delete' && op2.type === 'insert') {
      if (op1.position < op2.position) {
        return op1;
      } else {
        return { ...op1, position: op1.position + op2.text.length };
      }
    }
    
    return op1;
  }
}
```

### WebSocket Event Flow

```
Client A                Server              Client B
   │                      │                    │
   │──code-change────────>│                    │
   │  {pos:10,text:"x"}   │                    │
   │                      │──transform────────>│
   │                      │  {pos:10,text:"x"} │
   │                      │                    │
   │                      │<──code-change──────│
   │                      │  {pos:15,text:"y"} │
   │<──transform──────────│                    │
   │  {pos:16,text:"y"}   │                    │
```

### Conflict Resolution Strategy
1. **Server Authority**: Server maintains canonical state
2. **Operation Queue**: Client queues operations during network latency
3. **Acknowledgment**: Server acknowledges each operation
4. **Transform**: Late operations transformed against acknowledged ops
5. **Reconciliation**: Periodic full-state sync for consistency

### Presence System
```javascript
// User presence data structure
{
  user_id: "uuid",
  username: "john_doe",
  cursor: { line: 10, column: 5 },
  selection: { start: {10, 5}, end: {10, 15} },
  color: "#FF5733",
  last_activity: timestamp
}
```

## Tech Stack

### Frontend
- **Framework**: React 18 + TypeScript
- **State**: Redux Toolkit
- **Styling**: Tailwind CSS + Material-UI
- **Editor**: Monaco Editor
- **Real-Time**: Socket.io Client
- **Build**: Vite
- **Testing**: Jest, React Testing Library, Cypress

### Backend
- **API Gateway**: Kong / Traefik (or AWS API Gateway)
- **Services**:
  - Node.js + Express (Auth, Collaboration)
  - Node.js + NestJS (Learning)
  - Go + Gin (Playground)
  - Python + FastAPI (AI, Gamification)
- **Serverless**: AWS Lambda (optional for event-driven functions)
- **Containers**: Docker + Kubernetes / ECS + Fargate
- **Real-Time**: Socket.io (or AWS AppSync for GraphQL subscriptions)
- **Message Queue**: RabbitMQ / Apache Kafka (or Amazon SQS/SNS/EventBridge)
- **Caching**: Redis (or Amazon ElastiCache)
- **Search**: Elasticsearch (optional)

### Database
- **Primary**: PostgreSQL 15+ (or Amazon RDS for PostgreSQL)
- **Cache**: Redis 7+ (or Amazon ElastiCache)
- **Document**: MongoDB 6+ (or Amazon DynamoDB)
- **Object Storage**: MinIO / S3-compatible storage (or Amazon S3)

### Infrastructure
- **Containerization**: Docker
- **Orchestration**: Kubernetes / Docker Swarm (or Amazon ECS/EKS)
- **Service Mesh**: Istio / Linkerd
- **CI/CD**: GitHub Actions / GitLab CI / Jenkins (or AWS CodePipeline/CodeBuild/CodeDeploy)
- **Monitoring**: Prometheus + Grafana (or Amazon CloudWatch)
- **Logging**: ELK Stack / Loki (or CloudWatch Logs)
- **Tracing**: Jaeger / Zipkin (or AWS X-Ray)
- **CDN**: Cloudflare / Fastly (or Amazon CloudFront)

### AI/ML
- **LLM**: OpenAI GPT-4 / Anthropic Claude / Local models (or AWS Bedrock)
- **Speech-to-Text**: Whisper API / Google Speech-to-Text (or Amazon Transcribe)
- **Text-to-Speech**: Google TTS / ElevenLabs (or Amazon Polly)
- **Personalization**: Custom ML models (or Amazon Personalize)
- **ML Framework**: TensorFlow / PyTorch (or Amazon SageMaker)
- **ML Serving**: TensorFlow Serving / TorchServe (or SageMaker Endpoints)

### Security
- **Authentication**: JWT + OAuth 2.0 (or Amazon Cognito)
- **Secrets**: HashiCorp Vault / Kubernetes Secrets (or AWS Secrets Manager)
- **Encryption**: Let's Encrypt / cert-manager (or AWS KMS)
- **SSL/TLS**: Let's Encrypt
- **WAF**: ModSecurity / Cloudflare (or AWS WAF + Shield)
- **Security Monitoring**: Custom tools (or AWS Security Hub/GuardDuty)

## Workflow Overview

### User Registration & Onboarding
```
1. User visits platform
2. Registers with email/OAuth
3. Email verification
4. Skill assessment quiz
5. Personalized learning path generated
6. Dashboard with recommended modules
```

### Learning Module Workflow
```
1. User selects module
2. Module content loaded
3. Interactive code challenges presented
4. User writes code in playground
5. Code executed in sandbox
6. Results displayed with feedback
7. AI chatbot available for help
8. Progress saved automatically
9. Points awarded on completion
10. Next module recommended
```

### Collaborative Coding Session
```
1. User creates session
2. Share link generated
3. Participants join via link
4. Real-time editor synchronized
5. Changes broadcast via WebSocket
6. OT algorithm resolves conflicts
7. Chat available for communication
8. Session saved on completion
```

### Code Execution Flow
```
1. User writes code in editor
2. Clicks "Run" button
3. Code sent to Playground Service
4. Job queued in RabbitMQ
5. Worker picks up job
6. Docker container spawned
7. Code executed with timeout
8. Output captured
9. Container destroyed
10. Results returned to client
11. Results cached in Redis
```

### AI Chat Interaction
```
1. User types question
2. Code context extracted
3. Request sent to AI Service
4. Context + query sent to LLM
5. Response streamed back
6. Formatted and displayed
7. Code suggestions can be inserted
8. Conversation history maintained
```

### Gamification Flow
```
1. User completes challenge
2. Event published to message queue
3. Gamification Service processes event
4. Points calculated
5. Achievements checked
6. Database updated
7. Notification sent to user
8. Leaderboard updated
9. UI reflects new status
```

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────┐
│              Load Balancer (NGINX/HAProxy)              │
└────────────────┬────────────────────────────────────────┘
                 │
┌────────────────┴────────────────────────────────────────┐
│         Kubernetes Cluster / Docker Swarm               │
│  ┌──────────────────────────────────────────────────┐  │
│  │  Ingress Controller (NGINX/Traefik)              │  │
│  └──────────────┬───────────────────────────────────┘  │
│                 │                                       │
│  ┌──────────────┴───────────────────┐                  │
│  │     Service Mesh (Istio)         │                  │
│  │  ┌────────┐  ┌────────┐         │                  │
│  │  │ Auth   │  │Learning│         │                  │
│  │  │ Pods   │  │ Pods   │  ...    │                  │
│  │  └────────┘  └────────┘         │                  │
│  └──────────────────────────────────┘                  │
│                                                         │
│  ┌──────────────────────────────────────────────────┐  │
│  │         Stateful Services                        │  │
│  │  ┌────────┐  ┌────────┐  ┌────────┐            │  │
│  │  │Postgres│  │ Redis  │  │MongoDB │            │  │
│  │  │StatefulSet│StatefulSet│StatefulSet│         │  │
│  │  └────────┘  └────────┘  └────────┘            │  │
│  └──────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

### Scaling Strategy
- **Horizontal Pod Autoscaling**: Based on CPU/memory metrics
- **Database Read Replicas**: For read-heavy operations
- **CDN**: Static assets and code templates (CloudFlare/Fastly)
- **Redis Cluster**: Distributed caching
- **Message Queue Partitioning**: Parallel job processing
- **Container Orchestration**: Kubernetes for auto-scaling

### High Availability
- **Multi-Zone Deployment**: Services across multiple availability zones
- **Database Replication**: Master-slave replication for PostgreSQL
- **Redis Sentinel**: Automatic failover for Redis
- **Load Balancing**: Round-robin with health checks
- **Backup Strategy**: Daily automated backups with point-in-time recovery

### Monitoring & Observability
- **Metrics**: Prometheus for metrics collection
- **Visualization**: Grafana dashboards
- **Logging**: ELK stack for centralized logging
- **Tracing**: Jaeger for distributed tracing
- **Alerting**: Prometheus Alertmanager + PagerDuty/Slack

---

*This design document provides the technical blueprint for CodeSetu using cloud-agnostic technologies. The architecture can be deployed on any cloud provider (AWS, GCP, Azure) or on-premises infrastructure.*
