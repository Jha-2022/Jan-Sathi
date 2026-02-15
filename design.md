# Design Document: Jan-Sathi Web Platform

## Overview

Jan-Sathi is a Next.js 14 application using the App Router architecture that provides voice-enabled AI assistance for rural Indian citizens. The system integrates multiple external services (Bhashini for voice, AWS Bedrock for AI, Agmarknet for market data) through server-side API routes to maintain security. The architecture follows a three-tier pattern: React frontend components, Next.js API routes as middleware, and Supabase as the data layer with pgvector for semantic search.

The design prioritizes:
- Voice-first interaction for low-literacy users
- Server-side API key management for security
- RAG-based retrieval for accurate scheme information
- Mobile-responsive PWA for 3G network performance
- Multilingual support through Bhashini integration

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        UI[React Components]
        VoiceInput[Voice Input Component]
        ChatUI[Chat Interface]
        MarketUI[Market Dashboard]
        LearnUI[Learning Interface]
    end
    
    subgraph "Next.js App Router"
        API[API Routes]
        AuthAPI[/api/auth]
        ChatAPI[/api/chat]
        VoiceAPI[/api/voice]
        MarketAPI[/api/markets]
    end
    
    subgraph "External Services"
        Bhashini[Bhashini API<br/>ASR/TTS]
        Bedrock[AWS Bedrock<br/>LLM]
        Agmarknet[Agmarknet<br/>Market Data]
    end
    
    subgraph "Data Layer"
        Supabase[(Supabase PostgreSQL<br/>+ pgvector)]
        Auth[Supabase Auth]
    end
    
    UI --> API
    VoiceInput --> VoiceAPI
    ChatUI --> ChatAPI
    MarketUI --> MarketAPI
    
    VoiceAPI --> Bhashini
    ChatAPI --> Bedrock
    ChatAPI --> Supabase
    MarketAPI --> Agmarknet
    MarketAPI --> Supabase
    AuthAPI --> Auth
    
    API --> Supabase
```

### Component Architecture

The application follows a modular component structure:

1. **Presentation Layer** (app/ directory)
   - Route groups for authentication and dashboard
   - Server and client components separation
   - API routes for backend logic

2. **Business Logic Layer** (lib/ directory)
   - AI services (Bedrock integration, RAG engine)
   - Voice services (Bhashini integration)
   - Database utilities (Supabase client)

3. **Data Layer** (Supabase)
   - PostgreSQL with pgvector extension
   - Row Level Security policies
   - Real-time subscriptions

## Components and Interfaces

### 1. Voice Processing Pipeline

**VoiceInput Component** (Client-side)
```typescript
interface VoiceInputProps {
  onTranscript: (text: string) => void;
  language: string;
  isRecording: boolean;
}

// Captures audio using MediaRecorder API
// Sends audio blob to /api/voice endpoint
```

**Voice API Route** (Server-side: app/api/voice/route.ts)
```typescript
interface VoiceRequest {
  audio: Blob;
  language: string;
  operation: 'asr' | 'tts';
}

interface VoiceResponse {
  text?: string;      // For ASR
  audio?: Blob;       // For TTS
  error?: string;
}

// POST /api/voice
// - Receives audio blob or text
// - Calls Bhashini API with API key from env
// - Returns transcribed text or synthesized audio
```

**Bhashini Service** (lib/bhashini/client.ts)
```typescript
interface BhashiniConfig {
  apiKey: string;
  serviceId: string;
}

interface ASRRequest {
  audio: Buffer;
  sourceLanguage: string;
}

interface TTSRequest {
  text: string;
  targetLanguage: string;
}

class BhashiniClient {
  async transcribe(request: ASRRequest): Promise<string>
  async synthesize(request: TTSRequest): Promise<Buffer>
}
```

### 2. RAG-Based Chat System

**Chat Interface Component** (Client-side)
```typescript
interface Message {
  id: string;
  role: 'user' | 'assistant';
  content: string;
  timestamp: Date;
  language: string;
}

interface ChatInterfaceProps {
  userId: string;
  language: string;
}

// Displays conversation history
// Sends messages to /api/chat endpoint
// Handles voice input/output integration
```

**Chat API Route** (Server-side: app/api/chat/route.ts)
```typescript
interface ChatRequest {
  message: string;
  userId: string;
  language: string;
  conversationHistory: Message[];
}

interface ChatResponse {
  response: string;
  sources: SchemeDocument[];
  error?: string;
}

// POST /api/chat
// 1. Retrieve relevant documents using RAG
// 2. Build prompt with context
// 3. Call Bedrock LLM
// 4. Store message in database
// 5. Return response
```

**RAG Engine** (lib/ai/rag.ts)
```typescript
interface RAGConfig {
  embeddingModel: string;
  similarityThreshold: number;
  topK: number;
}

interface RetrievalResult {
  documents: SchemeDocument[];
  scores: number[];
}

class RAGEngine {
  async generateEmbedding(text: string): Promise<number[]>
  async searchSimilar(query: string, language: string): Promise<RetrievalResult>
  async indexDocument(document: SchemeDocument): Promise<void>
}
```

**Bedrock Service** (lib/ai/bedrock.ts)
```typescript
interface BedrockConfig {
  region: string;
  modelId: string;
  maxTokens: number;
}

interface LLMRequest {
  prompt: string;
  context: string[];
  temperature: number;
}

class BedrockClient {
  async generateResponse(request: LLMRequest): Promise<string>
}
```

### 3. Market Price System

**Market Dashboard Component** (Client-side)
```typescript
interface MarketPrice {
  id: string;
  commodity: string;
  price: number;
  unit: string;
  mandiName: string;
  district: string;
  state: string;
  lastUpdated: Date;
}

interface MarketDashboardProps {
  initialPrices: MarketPrice[];
}

// Displays market prices in table/card format
// Filters by state/district
// Shows last updated timestamp
```

**Market API Route** (Server-side: app/api/markets/route.ts)
```typescript
interface MarketRequest {
  state?: string;
  district?: string;
  commodity?: string;
}

interface MarketResponse {
  prices: MarketPrice[];
  lastUpdated: Date;
  error?: string;
}

// GET /api/markets
// 1. Check cache in Supabase
// 2. If stale (>24h), scrape Agmarknet
// 3. Update cache
// 4. Return prices
```

**Agmarknet Scraper** (lib/markets/agmarknet.ts)
```typescript
interface ScraperConfig {
  baseUrl: string;
  timeout: number;
}

class AgmarknetScraper {
  async fetchPrices(state: string, district: string): Promise<MarketPrice[]>
  async parseHTML(html: string): Promise<MarketPrice[]>
}
```

### 4. Learning Module

**Learning Interface Component** (Client-side)
```typescript
interface SkillCategory {
  id: string;
  name: string;
  description: string;
  videoCount: number;
}

interface VideoTutorial {
  id: string;
  title: string;
  description: string;
  videoUrl: string;
  duration: number;
  categoryId: string;
}

interface Quiz {
  id: string;
  title: string;
  questions: QuizQuestion[];
}

interface QuizQuestion {
  id: string;
  question: string;
  options: string[];
  correctAnswer: number;
}

// Displays skill categories
// Plays video tutorials
// Presents quizzes
// Tracks completion status
```

### 5. Authentication System

**Auth Components** (Client-side)
```typescript
interface LoginFormProps {
  onSuccess: () => void;
}

interface SignupFormProps {
  onSuccess: () => void;
}

// Email/password and phone authentication
// Integrates with Supabase Auth
```

**Auth API Routes** (Server-side: app/api/auth/)
```typescript
// POST /api/auth/signup
interface SignupRequest {
  email?: string;
  phone?: string;
  password: string;
  name: string;
}

// POST /api/auth/login
interface LoginRequest {
  email?: string;
  phone?: string;
  password: string;
}

// POST /api/auth/logout
// Invalidates session token
```

## Data Models

### Database Schema (Supabase PostgreSQL)

**users table**
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email TEXT UNIQUE,
  phone TEXT UNIQUE,
  name TEXT NOT NULL,
  preferred_language TEXT DEFAULT 'hi',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy
ALTER TABLE users ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can only access their own data"
  ON users FOR ALL
  USING (auth.uid() = id);
```

**scheme_documents table**
```sql
CREATE TABLE scheme_documents (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  scheme_name TEXT NOT NULL,
  description TEXT NOT NULL,
  eligibility TEXT NOT NULL,
  required_documents TEXT[],
  application_process TEXT,
  language TEXT NOT NULL,
  content TEXT NOT NULL,
  embedding VECTOR(1536),  -- pgvector for semantic search
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Vector similarity index
CREATE INDEX ON scheme_documents 
  USING ivfflat (embedding vector_cosine_ops)
  WITH (lists = 100);

-- RLS Policy (public read)
ALTER TABLE scheme_documents ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Scheme documents are publicly readable"
  ON scheme_documents FOR SELECT
  USING (true);
```

**conversations table**
```sql
CREATE TABLE conversations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy
ALTER TABLE conversations ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can only access their own conversations"
  ON conversations FOR ALL
  USING (auth.uid() = user_id);
```

**messages table**
```sql
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  conversation_id UUID REFERENCES conversations(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('user', 'assistant')),
  content TEXT NOT NULL,
  language TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy
ALTER TABLE messages ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can only access messages from their conversations"
  ON messages FOR ALL
  USING (
    EXISTS (
      SELECT 1 FROM conversations
      WHERE conversations.id = messages.conversation_id
      AND conversations.user_id = auth.uid()
    )
  );
```

**market_prices table**
```sql
CREATE TABLE market_prices (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  commodity TEXT NOT NULL,
  price DECIMAL(10, 2) NOT NULL,
  unit TEXT NOT NULL,
  mandi_name TEXT NOT NULL,
  district TEXT NOT NULL,
  state TEXT NOT NULL,
  last_updated TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index for filtering
CREATE INDEX idx_market_prices_location 
  ON market_prices(state, district);

-- RLS Policy (public read)
ALTER TABLE market_prices ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Market prices are publicly readable"
  ON market_prices FOR SELECT
  USING (true);
```

**skill_categories table**
```sql
CREATE TABLE skill_categories (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name TEXT NOT NULL,
  description TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy (public read)
ALTER TABLE skill_categories ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Skill categories are publicly readable"
  ON skill_categories FOR SELECT
  USING (true);
```

**video_tutorials table**
```sql
CREATE TABLE video_tutorials (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  category_id UUID REFERENCES skill_categories(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  description TEXT,
  video_url TEXT NOT NULL,
  duration INTEGER,  -- in seconds
  language TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy (public read)
ALTER TABLE video_tutorials ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Video tutorials are publicly readable"
  ON video_tutorials FOR SELECT
  USING (true);
```

**quizzes table**
```sql
CREATE TABLE quizzes (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  category_id UUID REFERENCES skill_categories(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  language TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy (public read)
ALTER TABLE quizzes ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Quizzes are publicly readable"
  ON quizzes FOR SELECT
  USING (true);
```

**quiz_questions table**
```sql
CREATE TABLE quiz_questions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  quiz_id UUID REFERENCES quizzes(id) ON DELETE CASCADE,
  question TEXT NOT NULL,
  options JSONB NOT NULL,  -- Array of options
  correct_answer INTEGER NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy (public read)
ALTER TABLE quiz_questions ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Quiz questions are publicly readable"
  ON quiz_questions FOR SELECT
  USING (true);
```

**user_progress table**
```sql
CREATE TABLE user_progress (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  video_id UUID REFERENCES video_tutorials(id) ON DELETE CASCADE,
  completed BOOLEAN DEFAULT FALSE,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, video_id)
);

-- RLS Policy
ALTER TABLE user_progress ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can only access their own progress"
  ON user_progress FOR ALL
  USING (auth.uid() = user_id);
```

**quiz_results table**
```sql
CREATE TABLE quiz_results (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  quiz_id UUID REFERENCES quizzes(id) ON DELETE CASCADE,
  score INTEGER NOT NULL,
  total_questions INTEGER NOT NULL,
  completed_at TIMESTAMPTZ DEFAULT NOW()
);

-- RLS Policy
ALTER TABLE quiz_results ENABLE ROW LEVEL SECURITY;
CREATE POLICY "Users can only access their own quiz results"
  ON quiz_results FOR ALL
  USING (auth.uid() = user_id);
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property Reflection

After analyzing all acceptance criteria, I identified several areas where properties can be consolidated:

1. **Round-trip properties**: Multiple requirements test storing and retrieving data (language preferences, messages, video progress, quiz results, documents). These can be consolidated into a general "data persistence round-trip" pattern.

2. **RLS security properties**: Requirements 6.5 and 10.4 both test Row Level Security for data isolation. These can be combined into a comprehensive RLS property.

3. **Display completeness properties**: Requirements 2.5, 4.3 test that displayed data contains required fields. These follow the same pattern and can be consolidated.

4. **Cache invalidation properties**: Requirements 4.2 and 4.6 both test cache staleness and refresh logic. These can be combined into a single cache management property.

5. **Error message security**: Requirements 7.6 and 11.6 both test that error messages don't expose technical details. These can be combined.

### Voice Processing Properties

**Property 1: Voice input transcription pipeline**
*For any* audio input captured from the microphone, the system should successfully send it to the voice API endpoint and receive a transcribed text response.
**Validates: Requirements 1.1**

**Property 2: Transcription display**
*For any* transcribed text returned from the Bhashini service, the system should display it in the chat interface for user confirmation.
**Validates: Requirements 1.2**

**Property 3: Text-to-speech conversion**
*For any* text response generated by the system, the system should successfully convert it to audio using the Bhashini TTS service.
**Validates: Requirements 1.3**

**Property 4: Audio playback**
*For any* synthesized audio received from TTS, the system should play it through the audio output device.
**Validates: Requirements 1.4**

**Property 5: Language preference persistence**
*For any* language selection made by a user, storing the preference and then retrieving it should return the same language code.
**Validates: Requirements 1.6**

### RAG and AI Properties

**Property 6: RAG retrieval returns relevant documents**
*For any* user query about government schemes, the RAG engine should return documents with similarity scores at or above the 0.7 threshold.
**Validates: Requirements 2.1, 3.5**

**Property 7: LLM receives context from RAG**
*For any* query with retrieved documents, the system should include the document content as context when calling the Bedrock service.
**Validates: Requirements 2.2**

**Property 8: LLM responses are displayed**
*For any* response returned from the Bedrock service, the system should display it in the chat interface.
**Validates: Requirements 2.3**

**Property 9: Response completeness**
*For any* scheme-related response, the displayed answer should contain the scheme name, eligibility criteria, required documents, and application process when available in the source documents.
**Validates: Requirements 2.5**

**Property 10: Conversation context inclusion**
*For any* follow-up question in a conversation, the system should include the last 5 messages as context when generating a response.
**Validates: Requirements 2.6, 10.3**

**Property 11: Embedding generation**
*For any* query text, the RAG engine should successfully generate an embedding vector using the Bedrock service.
**Validates: Requirements 3.1**

**Property 12: Vector similarity search execution**
*For any* embedding vector, the RAG engine should perform a similarity search in the database and return results ordered by cosine similarity.
**Validates: Requirements 3.2**

**Property 13: Result count limiting**
*For any* RAG search query, the system should return at most 5 documents, even if more documents exceed the similarity threshold.
**Validates: Requirements 3.3**

**Property 14: Document indexing round-trip**
*For any* scheme document stored in the database, the system should generate embeddings that make the document retrievable through semantic search.
**Validates: Requirements 3.4, 9.4**

### Market Price Properties

**Property 15: Market price display**
*For any* user accessing the Bazaar Bandhu module, the system should display market prices with commodity name, price per quintal, mandi name, and last updated timestamp.
**Validates: Requirements 4.1, 4.3**

**Property 16: Cache management and refresh**
*For any* market price data older than 24 hours, the system should fetch fresh data from Agmarknet and update the cache.
**Validates: Requirements 4.2, 4.6**

**Property 17: Location-based filtering**
*For any* state and district selection, all displayed market prices should match the selected location.
**Validates: Requirements 4.4**

**Property 18: Market price caching**
*For any* market prices fetched from Agmarknet, the system should store them in the database cache.
**Validates: Requirements 4.5**

### Learning Module Properties

**Property 19: Skill category display**
*For any* user accessing the Kaushal Setu module, the system should display all available skill categories.
**Validates: Requirements 5.1**

**Property 20: Category-based video filtering**
*For any* selected skill category, all displayed video tutorials should belong to that category.
**Validates: Requirements 5.2**

**Property 21: Video completion persistence**
*For any* video tutorial marked as completed, retrieving the user's progress should show that video as completed.
**Validates: Requirements 5.3**

**Property 22: Quiz question presentation**
*For any* quiz, questions should be presented one at a time in sequence.
**Validates: Requirements 5.4**

**Property 23: Quiz score calculation**
*For any* set of quiz answers, the calculated score should equal the number of correct answers divided by total questions.
**Validates: Requirements 5.5**

**Property 24: Quiz results persistence**
*For any* completed quiz, storing the results and then retrieving them should return the same score and completion data.
**Validates: Requirements 5.6**

### Authentication and Security Properties

**Property 25: User registration**
*For any* valid registration data (email/phone and password), the system should successfully create a user account.
**Validates: Requirements 6.1**

**Property 26: Authentication correctness**
*For any* valid credentials, login should succeed and create a session; for invalid credentials, login should fail without revealing which part was incorrect.
**Validates: Requirements 6.2**

**Property 27: Session token creation**
*For any* successful authentication, the system should create a valid session token that can be used for subsequent requests.
**Validates: Requirements 6.4**

**Property 28: Row Level Security enforcement**
*For any* user querying the database, the system should only return data that belongs to that user (conversations, messages, progress, quiz results).
**Validates: Requirements 6.5, 10.4**

**Property 29: Session invalidation**
*For any* logout action, the session token should be invalidated and no longer authenticate subsequent requests.
**Validates: Requirements 6.6**

**Property 30: API key confidentiality**
*For any* client-side code or API response, it should not contain API keys or secrets.
**Validates: Requirements 7.2**

**Property 31: Server-side API routing**
*For any* external API call (Bhashini, Bedrock, Agmarknet), the request should originate from a server-side API route, not from client-side code.
**Validates: Requirements 7.3**

**Property 32: Input validation and sanitization**
*For any* user input received by the system, it should be validated and sanitized before processing or storage.
**Validates: Requirements 7.4**

**Property 33: Rate limiting enforcement**
*For any* client making excessive requests to an API endpoint, the system should reject requests that exceed the rate limit.
**Validates: Requirements 7.5**

**Property 34: Secure error messages**
*For any* authentication failure or unexpected error, the system should return a generic error message without exposing technical details or system information.
**Validates: Requirements 7.6, 11.6**

### Performance and Responsiveness Properties

**Property 35: Responsive design**
*For any* viewport width from 320px to 1920px, all UI elements should render correctly and remain functional.
**Validates: Requirements 8.3**

**Property 36: Offline content fallback**
*For any* network failure, the system should display cached content when available and indicate that the user is offline.
**Validates: Requirements 8.6**

### Multilingual Content Properties

**Property 37: Language-tagged storage**
*For any* scheme document or learning content stored in the database, it should have a valid language tag.
**Validates: Requirements 9.1**

**Property 38: Language-based filtering**
*For any* content retrieval request, all returned items should match the user's selected language.
**Validates: Requirements 9.2**

**Property 39: Document creation with validation**
*For any* scheme document submission, the system should validate that required fields (scheme name, description, eligibility) are present before storing.
**Validates: Requirements 9.5**

### Conversation History Properties

**Property 40: Message persistence round-trip**
*For any* message sent by a user, storing it in the database and then retrieving it should return the same message content, role, and language.
**Validates: Requirements 10.1**

**Property 41: Conversation history loading**
*For any* user returning to the chat interface, the system should load the last 20 messages from their conversation history.
**Validates: Requirements 10.2**

**Property 42: Account deletion cascade**
*For any* user account deletion, all associated data (conversations, messages, progress, quiz results) should be deleted from the database.
**Validates: Requirements 10.5, 12.4**

### Error Handling Properties

**Property 43: Error logging completeness**
*For any* error that occurs in the system, it should be logged with timestamp, error type, and context information.
**Validates: Requirements 11.5**

## Error Handling

### Error Categories and Handling Strategies

**1. External Service Failures**

- **Bhashini Service Unavailable**: Display error message and provide text input as fallback. Cache the audio for retry when service recovers.
- **Bedrock Service Unavailable**: Display "AI service temporarily unavailable" message. Suggest trying again later.
- **Agmarknet Service Failure**: Display cached market prices with staleness warning. Show last successful update timestamp.

**2. Network and Timeout Errors**

- **Request Timeout (>30s)**: Cancel request and display timeout error. Offer retry option.
- **Network Disconnection**: Detect offline state, display cached content, show offline indicator in UI.
- **Slow Connection**: Show loading indicators, implement request cancellation for user-initiated navigation.

**3. Authentication and Authorization Errors**

- **Invalid Credentials**: Return generic "Invalid email/password" message without revealing which is incorrect.
- **Session Expired**: Redirect to login page with message "Your session has expired. Please log in again."
- **Unauthorized Access**: Return 403 status with generic "Access denied" message.

**4. Validation Errors**

- **Invalid Input**: Display specific field-level validation errors (e.g., "Email format is invalid").
- **Missing Required Fields**: Highlight missing fields and prevent form submission.
- **Rate Limit Exceeded**: Return 429 status with "Too many requests. Please try again later."

**5. Data Errors**

- **No Search Results**: Display "No relevant information found. Try rephrasing your question."
- **Empty Market Data**: Display "No market prices available for this location."
- **Database Errors**: Log error details server-side, display generic "Something went wrong" to user.

### Error Logging Strategy

All errors should be logged with:
- Timestamp
- Error type and message
- User ID (if authenticated)
- Request context (endpoint, parameters)
- Stack trace (server-side only)

Logs should be sent to a monitoring service (e.g., Sentry, CloudWatch) for alerting and debugging.

### Retry Logic

- **Transient Failures**: Implement exponential backoff for retries (1s, 2s, 4s).
- **User-Initiated Retries**: Provide explicit retry buttons for failed operations.
- **Background Retries**: For non-critical operations (e.g., analytics), retry silently without user notification.

## Testing Strategy

### Dual Testing Approach

The testing strategy combines unit tests and property-based tests to ensure comprehensive coverage:

- **Unit tests**: Verify specific examples, edge cases, and error conditions
- **Property tests**: Verify universal properties across all inputs

Together, these approaches provide comprehensive coverage where unit tests catch concrete bugs and property tests verify general correctness.

### Property-Based Testing Configuration

**Library Selection**: 
- For TypeScript/JavaScript: Use `fast-check` library
- For Python (if used for scripts): Use `hypothesis` library

**Test Configuration**:
- Each property test should run a minimum of 100 iterations
- Each test must include a comment tag referencing the design property
- Tag format: `// Feature: jan-sathi-web, Property {number}: {property_text}`

**Example Property Test Structure**:
```typescript
import fc from 'fast-check';

// Feature: jan-sathi-web, Property 5: Language preference persistence
test('language preference round-trip', () => {
  fc.assert(
    fc.property(
      fc.constantFrom('hi', 'ta', 'te', 'bn', 'en'),
      async (language) => {
        const userId = await createTestUser();
        await setLanguagePreference(userId, language);
        const retrieved = await getLanguagePreference(userId);
        expect(retrieved).toBe(language);
      }
    ),
    { numRuns: 100 }
  );
});
```

### Unit Testing Strategy

**Focus Areas for Unit Tests**:
1. **Specific Examples**: Test concrete scenarios with known inputs/outputs
2. **Edge Cases**: Empty inputs, boundary values, special characters
3. **Error Conditions**: Service failures, timeouts, invalid data
4. **Integration Points**: Component interactions, API contracts

**Example Unit Test Structure**:
```typescript
describe('Voice API', () => {
  test('handles empty audio input', async () => {
    const response = await fetch('/api/voice', {
      method: 'POST',
      body: JSON.stringify({ audio: null, language: 'hi' })
    });
    expect(response.status).toBe(400);
  });

  test('handles Bhashini service timeout', async () => {
    mockBhashiniTimeout();
    const response = await transcribeAudio(audioBlob, 'hi');
    expect(response.error).toContain('timeout');
  });
});
```

### Test Coverage Requirements

**Critical Paths** (must have both unit and property tests):
- Voice input/output pipeline
- RAG retrieval and LLM integration
- Authentication and session management
- Row Level Security enforcement
- API key confidentiality

**Important Paths** (must have property tests):
- Data persistence (messages, progress, quiz results)
- Language filtering
- Market price caching and refresh
- Input validation and sanitization

**Supporting Paths** (unit tests sufficient):
- UI component rendering
- Form validation
- Error message display
- Loading states

### Integration Testing

**API Route Testing**:
- Test each API route with valid and invalid inputs
- Verify authentication requirements
- Test rate limiting
- Verify error responses

**Database Testing**:
- Test RLS policies with different user contexts
- Verify cascade deletions
- Test vector similarity search
- Verify data encryption

**External Service Mocking**:
- Mock Bhashini API responses for consistent testing
- Mock Bedrock API responses to avoid costs
- Mock Agmarknet scraping for reliability
- Use test fixtures for predictable data

### Performance Testing

**Load Testing**:
- Test API endpoints under concurrent requests
- Verify rate limiting effectiveness
- Test database query performance with large datasets

**Network Simulation**:
- Test on simulated 3G networks (throttled to 750kbps)
- Verify page load times under slow connections
- Test offline functionality with service workers

### Security Testing

**Authentication Testing**:
- Test session token security
- Verify password hashing
- Test logout invalidation

**Authorization Testing**:
- Verify RLS policies prevent unauthorized access
- Test API endpoint authorization
- Verify admin-only operations

**Input Security Testing**:
- Test SQL injection prevention
- Test XSS prevention
- Test CSRF protection
- Verify input sanitization

### Continuous Integration

**Pre-commit Checks**:
- Run linting (ESLint, Prettier)
- Run type checking (TypeScript)
- Run unit tests

**CI Pipeline**:
- Run all unit tests
- Run all property tests (100 iterations each)
- Run integration tests
- Check test coverage (target: >80%)
- Run security scans

**Deployment Checks**:
- Verify environment variables are set
- Test database migrations
- Verify API endpoints are accessible
- Run smoke tests on staging environment

