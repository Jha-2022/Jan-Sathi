# Implementation Plan: Jan-Sathi Web Platform

## Overview

This implementation plan breaks down the Jan-Sathi platform into incremental coding tasks. The approach follows a layered implementation strategy: first establishing the data layer and authentication, then building core features (voice, RAG, market prices), and finally integrating the learning module. Each task builds on previous work, with testing integrated throughout to catch errors early.

## Tasks

- [ ] 1. Set up project foundation and database schema
  - Initialize Next.js 14 project with TypeScript and App Router
  - Configure Supabase client and environment variables
  - Create database schema with all tables (users, scheme_documents, conversations, messages, market_prices, skill_categories, video_tutorials, quizzes, quiz_questions, user_progress, quiz_results)
  - Set up pgvector extension for semantic search
  - Implement Row Level Security policies for all tables
  - _Requirements: 6.1, 6.5, 7.1, 12.1_

- [ ]* 1.1 Write property test for RLS enforcement
  - **Property 28: Row Level Security enforcement**
  - **Validates: Requirements 6.5, 10.4**

- [ ] 2. Implement authentication system
  - [ ] 2.1 Create Supabase Auth integration utilities
    - Implement signup, login, logout functions
    - Create session management utilities
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.6_
  
  - [ ] 2.2 Build authentication UI components
    - Create login form component
    - Create signup form component
    - Implement protected route wrapper
    - _Requirements: 6.1, 6.2_
  
  - [ ]* 2.3 Write property tests for authentication
    - **Property 25: User registration**
    - **Property 26: Authentication correctness**
    - **Property 27: Session token creation**
    - **Property 29: Session invalidation**
    - **Validates: Requirements 6.1, 6.2, 6.4, 6.6**
  
  - [ ]* 2.4 Write unit tests for authentication edge cases
    - Test invalid email formats
    - Test weak passwords
    - Test duplicate registrations
    - _Requirements: 6.1, 6.2_

- [ ] 3. Checkpoint - Ensure authentication tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 4. Implement Bhashini voice integration
  - [ ] 4.1 Create Bhashini client service
    - Implement ASR (speech-to-text) function
    - Implement TTS (text-to-speech) function
    - Add error handling and retry logic
    - _Requirements: 1.1, 1.3, 11.1_
  
  - [ ] 4.2 Build voice API routes
    - Create POST /api/voice endpoint for ASR
    - Create POST /api/voice/tts endpoint for TTS
    - Implement rate limiting
    - _Requirements: 1.1, 1.3, 7.3, 7.5_
  
  - [ ] 4.3 Create voice input UI component
    - Implement audio recording with MediaRecorder API
    - Add microphone permission handling
    - Display transcribed text for confirmation
    - _Requirements: 1.1, 1.2_
  
  - [ ] 4.4 Create audio playback component
    - Implement audio player for TTS output
    - Add playback controls
    - _Requirements: 1.4_
  
  - [ ]* 4.5 Write property tests for voice pipeline
    - **Property 1: Voice input transcription pipeline**
    - **Property 2: Transcription display**
    - **Property 3: Text-to-speech conversion**
    - **Property 4: Audio playback**
    - **Validates: Requirements 1.1, 1.2, 1.3, 1.4**
  
  - [ ]* 4.6 Write unit tests for voice error handling
    - Test Bhashini service unavailable scenario
    - Test audio format validation
    - Test timeout handling
    - _Requirements: 11.1, 11.4_

- [ ] 5. Implement language preference system
  - [ ] 5.1 Create language selection component
    - Build language dropdown with Hindi, Tamil, Telugu, Bengali options
    - Store selection in user preferences
    - _Requirements: 1.5, 1.6_
  
  - [ ]* 5.2 Write property test for language persistence
    - **Property 5: Language preference persistence**
    - **Validates: Requirements 1.6**

- [ ] 6. Checkpoint - Ensure voice and language tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 7. Implement AWS Bedrock integration
  - [ ] 7.1 Create Bedrock client service
    - Implement LLM request function with Claude/Llama models
    - Add prompt formatting utilities
    - Implement error handling and retry logic
    - _Requirements: 2.2, 2.3, 11.2_
  
  - [ ] 7.2 Implement RAG engine
    - Create embedding generation function using Bedrock
    - Implement vector similarity search with pgvector
    - Add document indexing function
    - Implement result filtering by similarity threshold (0.7)
    - _Requirements: 2.1, 3.1, 3.2, 3.3, 3.4, 3.5_
  
  - [ ]* 7.3 Write property tests for RAG system
    - **Property 6: RAG retrieval returns relevant documents**
    - **Property 11: Embedding generation**
    - **Property 12: Vector similarity search execution**
    - **Property 13: Result count limiting**
    - **Property 14: Document indexing round-trip**
    - **Validates: Requirements 2.1, 3.1, 3.2, 3.3, 3.4, 3.5**

- [ ] 8. Implement chat system with RAG
  - [ ] 8.1 Create chat API route
    - Build POST /api/chat endpoint
    - Integrate RAG retrieval
    - Call Bedrock LLM with context
    - Store messages in database
    - Implement conversation context management (last 5 messages)
    - _Requirements: 2.1, 2.2, 2.3, 2.6, 10.1, 10.3_
  
  - [ ] 8.2 Build chat interface component
    - Create message display component
    - Implement message input with voice integration
    - Add loading states
    - Display conversation history (last 20 messages)
    - _Requirements: 2.3, 10.2_
  
  - [ ]* 8.3 Write property tests for chat system
    - **Property 7: LLM receives context from RAG**
    - **Property 8: LLM responses are displayed**
    - **Property 9: Response completeness**
    - **Property 10: Conversation context inclusion**
    - **Property 40: Message persistence round-trip**
    - **Property 41: Conversation history loading**
    - **Validates: Requirements 2.2, 2.3, 2.5, 2.6, 10.1, 10.2, 10.3**
  
  - [ ]* 8.4 Write unit tests for chat edge cases
    - Test no relevant documents found scenario
    - Test Bedrock service unavailable
    - Test empty message handling
    - _Requirements: 2.4, 11.2_

- [ ] 9. Checkpoint - Ensure RAG and chat tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 10. Implement market price system
  - [ ] 10.1 Create Agmarknet scraper service
    - Implement HTML scraping for market prices
    - Parse commodity, price, mandi, location data
    - Add error handling for scraping failures
    - _Requirements: 4.1, 11.3_
  
  - [ ] 10.2 Build market prices API route
    - Create GET /api/markets endpoint
    - Implement cache checking (24-hour staleness)
    - Fetch from Agmarknet when cache is stale
    - Store prices in database cache
    - Add location filtering (state, district)
    - _Requirements: 4.1, 4.2, 4.4, 4.5, 4.6_
  
  - [ ] 10.3 Create market dashboard component
    - Display prices in responsive table/card layout
    - Add state and district filter dropdowns
    - Show last updated timestamp
    - Display staleness warning when appropriate
    - _Requirements: 4.1, 4.3, 11.3_
  
  - [ ]* 10.4 Write property tests for market system
    - **Property 15: Market price display**
    - **Property 16: Cache management and refresh**
    - **Property 17: Location-based filtering**
    - **Property 18: Market price caching**
    - **Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5, 4.6**
  
  - [ ]* 10.5 Write unit tests for market edge cases
    - Test Agmarknet service failure with cache fallback
    - Test empty market data for location
    - Test cache expiration logic
    - _Requirements: 11.3_

- [ ] 11. Implement learning module
  - [ ] 11.1 Create skill categories and videos data models
    - Seed database with sample skill categories
    - Add sample video tutorials
    - _Requirements: 5.1, 5.2_
  
  - [ ] 11.2 Build learning interface components
    - Create skill category grid component
    - Build video player component with completion tracking
    - Implement video progress API routes
    - _Requirements: 5.1, 5.2, 5.3_
  
  - [ ] 11.3 Implement quiz system
    - Create quiz data models and seed data
    - Build quiz API routes (GET questions, POST answers)
    - Create quiz UI component with question presentation
    - Implement score calculation logic
    - Store quiz results in database
    - _Requirements: 5.4, 5.5, 5.6_
  
  - [ ]* 11.4 Write property tests for learning module
    - **Property 19: Skill category display**
    - **Property 20: Category-based video filtering**
    - **Property 21: Video completion persistence**
    - **Property 22: Quiz question presentation**
    - **Property 23: Quiz score calculation**
    - **Property 24: Quiz results persistence**
    - **Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5, 5.6**

- [ ] 12. Checkpoint - Ensure market and learning tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 13. Implement security hardening
  - [ ] 13.1 Add input validation and sanitization
    - Implement validation middleware for all API routes
    - Add SQL injection prevention
    - Add XSS prevention
    - _Requirements: 7.4_
  
  - [ ] 13.2 Implement rate limiting
    - Add rate limiting middleware to all API routes
    - Configure limits per endpoint
    - _Requirements: 7.5_
  
  - [ ] 13.3 Secure error handling
    - Implement generic error messages for client
    - Add detailed error logging for server
    - Ensure no API keys in responses
    - _Requirements: 7.2, 7.6, 11.6_
  
  - [ ]* 13.4 Write property tests for security
    - **Property 30: API key confidentiality**
    - **Property 31: Server-side API routing**
    - **Property 32: Input validation and sanitization**
    - **Property 33: Rate limiting enforcement**
    - **Property 34: Secure error messages**
    - **Validates: Requirements 7.2, 7.3, 7.4, 7.5, 7.6, 11.6**
  
  - [ ]* 13.5 Write unit tests for security edge cases
    - Test SQL injection attempts
    - Test XSS attempts
    - Test rate limit exceeded scenarios
    - _Requirements: 7.4, 7.5_

- [ ] 14. Implement multilingual content management
  - [ ] 14.1 Create admin interface for scheme documents
    - Build admin-only route for adding documents
    - Implement document form with validation
    - Add language tag selection
    - Generate embeddings on document creation
    - _Requirements: 9.3, 9.4, 9.5_
  
  - [ ] 14.2 Implement language filtering
    - Add language filter to content queries
    - Ensure all content retrieval respects user language
    - _Requirements: 9.2_
  
  - [ ]* 14.3 Write property tests for multilingual content
    - **Property 37: Language-tagged storage**
    - **Property 38: Language-based filtering**
    - **Property 39: Document creation with validation**
    - **Validates: Requirements 9.1, 9.2, 9.5**

- [ ] 15. Implement performance optimizations
  - [ ] 15.1 Add PWA features
    - Configure service worker for offline support
    - Add manifest.json for PWA
    - Implement cache-first strategy for static assets
    - _Requirements: 8.2, 8.6_
  
  - [ ] 15.2 Optimize for mobile and 3G networks
    - Implement image compression and lazy loading
    - Add responsive design breakpoints (320px minimum)
    - Optimize bundle size with code splitting
    - _Requirements: 8.3, 8.4, 8.5_
  
  - [ ]* 15.3 Write property tests for performance features
    - **Property 35: Responsive design**
    - **Property 36: Offline content fallback**
    - **Validates: Requirements 8.3, 8.6**

- [ ] 16. Implement data privacy features
  - [ ] 16.1 Add account deletion functionality
    - Create DELETE /api/user endpoint
    - Implement cascade deletion for all user data
    - _Requirements: 10.5, 12.4_
  
  - [ ] 16.2 Add privacy policy page
    - Create privacy policy content
    - Add privacy policy link to all pages
    - _Requirements: 12.6_
  
  - [ ]* 16.3 Write property test for account deletion
    - **Property 42: Account deletion cascade**
    - **Validates: Requirements 10.5, 12.4**

- [ ] 17. Implement error logging and monitoring
  - [ ] 17.1 Set up error logging service
    - Integrate error logging (Sentry or CloudWatch)
    - Add error logging to all API routes
    - Implement error context capture
    - _Requirements: 11.5_
  
  - [ ]* 17.2 Write property test for error logging
    - **Property 43: Error logging completeness**
    - **Validates: Requirements 11.5**

- [ ] 18. Final integration and testing
  - [ ] 18.1 Integration testing
    - Test complete user flows (signup → chat → market → learn)
    - Test voice-to-text-to-voice pipeline end-to-end
    - Test multilingual switching across all modules
    - _Requirements: All_
  
  - [ ]* 18.2 Security testing
    - Test HTTPS enforcement
    - Test data encryption at rest
    - Verify no API keys exposed
    - _Requirements: 7.1, 7.2, 12.1, 12.2_
  
  - [ ] 18.3 Performance testing
    - Test page load times on simulated 3G
    - Test concurrent user load
    - Verify rate limiting under load
    - _Requirements: 8.1, 7.5_

- [ ] 19. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation throughout implementation
- Property tests validate universal correctness properties with 100+ iterations
- Unit tests validate specific examples and edge cases
- All API keys must remain server-side only (Requirements 7.1, 7.2)
- TypeScript is used throughout for type safety
- fast-check library is used for property-based testing

