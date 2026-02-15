# Requirements Document: Jan-Sathi Web Platform

## Introduction

Jan-Sathi is a multilingual AI-powered citizen assistance platform designed to help rural citizens in India access government welfare schemes, agricultural market prices, and skill development resources through voice-based AI interaction in local languages. The platform addresses the digital divide by providing voice-first interfaces for low-literacy users while leveraging modern AI capabilities for accurate information retrieval.

## Glossary

- **System**: The Jan-Sathi web application
- **User**: A rural citizen accessing the platform
- **Nagrik_Sahayak**: The AI-powered citizen assistant chatbot module
- **Bazaar_Bandhu**: The agricultural market price information module
- **Kaushal_Setu**: The skill development learning module
- **Bhashini_Service**: The government API providing ASR (Automatic Speech Recognition) and TTS (Text-to-Speech) for Indian languages
- **RAG_Engine**: Retrieval-Augmented Generation system using pgvector for semantic search
- **Bedrock_Service**: AWS Bedrock LLM service (Claude/Llama models)
- **Supabase_DB**: PostgreSQL database with pgvector extension hosted on Supabase
- **Agmarknet_Service**: Government agricultural market data source
- **Scheme_Document**: Government welfare scheme information stored in the database
- **Mandi**: Agricultural wholesale market
- **ASR**: Automatic Speech Recognition (speech-to-text)
- **TTS**: Text-to-Speech (text-to-audio)

## Requirements

### Requirement 1: Voice-Based User Interaction

**User Story:** As a rural citizen with limited literacy, I want to interact with the system using voice in my local language, so that I can access information without typing.

#### Acceptance Criteria

1. WHEN a User speaks into the microphone, THE System SHALL capture the audio and send it to the Bhashini_Service for transcription
2. WHEN the Bhashini_Service returns transcribed text, THE System SHALL display the text to the User for confirmation
3. WHEN the System generates a text response, THE System SHALL convert it to speech using the Bhashini_Service TTS
4. WHEN audio playback is requested, THE System SHALL play the synthesized speech to the User
5. THE System SHALL support Hindi and at least 3 regional Indian languages (Tamil, Telugu, Bengali)
6. WHEN a User selects a language, THE System SHALL persist the language preference for subsequent sessions

### Requirement 2: AI-Powered Scheme Information Retrieval

**User Story:** As a rural citizen, I want to ask questions about government welfare schemes in natural language, so that I can understand eligibility and application processes.

#### Acceptance Criteria

1. WHEN a User submits a query about government schemes, THE Nagrik_Sahayak SHALL retrieve relevant Scheme_Documents using the RAG_Engine
2. WHEN relevant Scheme_Documents are found, THE Nagrik_Sahayak SHALL send the query and retrieved context to the Bedrock_Service
3. WHEN the Bedrock_Service returns a response, THE Nagrik_Sahayak SHALL present the answer to the User
4. WHEN no relevant Scheme_Documents are found, THE Nagrik_Sahayak SHALL inform the User that information is not available
5. THE Nagrik_Sahayak SHALL provide responses that include scheme name, eligibility criteria, required documents, and application process
6. WHEN a User asks follow-up questions, THE Nagrik_Sahayak SHALL maintain conversation context for coherent responses

### Requirement 3: Semantic Search with RAG

**User Story:** As a system administrator, I want the system to use semantic search for finding relevant scheme information, so that users get accurate answers even with varied phrasing.

#### Acceptance Criteria

1. WHEN a query is received, THE RAG_Engine SHALL convert the query text to embeddings using the Bedrock_Service
2. WHEN embeddings are generated, THE RAG_Engine SHALL perform vector similarity search in the Supabase_DB using pgvector
3. THE RAG_Engine SHALL return the top 5 most relevant Scheme_Documents based on cosine similarity
4. WHEN Scheme_Documents are stored, THE System SHALL generate and store embeddings for semantic search
5. THE RAG_Engine SHALL filter results with similarity scores below 0.7 threshold

### Requirement 4: Real-Time Agricultural Market Prices

**User Story:** As a farmer, I want to see current market prices for agricultural commodities in nearby mandis, so that I can make informed selling decisions.

#### Acceptance Criteria

1. WHEN a User accesses the Bazaar_Bandhu module, THE System SHALL display market prices from the Agmarknet_Service
2. THE System SHALL update market prices at least once every 24 hours
3. WHEN displaying prices, THE System SHALL show commodity name, price per quintal, mandi name, and last updated timestamp
4. WHEN a User selects a state and district, THE Bazaar_Bandhu SHALL filter prices for mandis in that location
5. THE System SHALL cache market price data in the Supabase_DB to reduce API calls
6. WHEN cached data is older than 24 hours, THE System SHALL fetch fresh data from the Agmarknet_Service

### Requirement 5: Skill Development Learning Module

**User Story:** As a rural youth, I want to access video tutorials and take quizzes to develop new skills, so that I can improve my employability.

#### Acceptance Criteria

1. WHEN a User accesses the Kaushal_Setu module, THE System SHALL display available skill categories
2. WHEN a User selects a skill category, THE System SHALL display video tutorials for that category
3. WHEN a User completes a video tutorial, THE System SHALL mark it as completed in the Supabase_DB
4. WHEN a User takes a quiz, THE System SHALL present questions one at a time
5. WHEN a User completes a quiz, THE System SHALL calculate and display the score
6. THE System SHALL store quiz results in the Supabase_DB with user association

### Requirement 6: User Authentication and Authorization

**User Story:** As a user, I want to create an account and log in securely, so that my learning progress and preferences are saved.

#### Acceptance Criteria

1. WHEN a new User registers, THE System SHALL create an account using Supabase Auth
2. WHEN a User logs in, THE System SHALL verify credentials using Supabase Auth
3. THE System SHALL support email/password and phone number authentication methods
4. WHEN a User is authenticated, THE System SHALL create a session token
5. THE System SHALL implement Row Level Security (RLS) in the Supabase_DB to ensure users can only access their own data
6. WHEN a User logs out, THE System SHALL invalidate the session token

### Requirement 7: API Security and Key Management

**User Story:** As a system administrator, I want all API keys and secrets to be stored securely on the server, so that they are never exposed to clients.

#### Acceptance Criteria

1. THE System SHALL store all API keys (Bhashini, AWS Bedrock, Supabase) as environment variables
2. THE System SHALL never expose API keys in client-side code or network responses
3. WHEN making external API calls, THE System SHALL use server-side API routes only
4. THE System SHALL validate and sanitize all user inputs before processing
5. THE System SHALL implement rate limiting on API endpoints to prevent abuse
6. WHEN authentication fails, THE System SHALL return generic error messages without revealing system details

### Requirement 8: Performance and Mobile Optimization

**User Story:** As a rural user with limited internet connectivity, I want the application to load quickly on 3G networks, so that I can access information without long waits.

#### Acceptance Criteria

1. THE System SHALL load the initial page in less than 3 seconds on 3G networks
2. THE System SHALL implement Progressive Web App (PWA) features for offline capability
3. THE System SHALL use responsive design to work on mobile devices with screen sizes from 320px width
4. THE System SHALL compress images and assets to reduce bandwidth usage
5. THE System SHALL implement lazy loading for non-critical resources
6. WHEN network connectivity is poor, THE System SHALL display cached content when available

### Requirement 9: Multilingual Content Management

**User Story:** As a content administrator, I want to manage scheme documents and learning content in multiple languages, so that users can access information in their preferred language.

#### Acceptance Criteria

1. THE System SHALL store Scheme_Documents with language tags in the Supabase_DB
2. WHEN retrieving content, THE System SHALL filter by the User's selected language
3. THE System SHALL support adding new Scheme_Documents through an admin interface
4. WHEN a Scheme_Document is added, THE System SHALL generate embeddings for RAG search
5. THE System SHALL validate that required fields (scheme name, description, eligibility) are present before storing

### Requirement 10: Conversation History and Context

**User Story:** As a user, I want the system to remember my conversation history, so that I can refer back to previous answers and ask follow-up questions.

#### Acceptance Criteria

1. WHEN a User sends a message, THE System SHALL store the message in the Supabase_DB with user association
2. WHEN a User returns to the chat interface, THE System SHALL load the last 20 messages from conversation history
3. WHEN generating responses, THE Nagrik_Sahayak SHALL include the last 5 messages as context
4. THE System SHALL implement RLS to ensure users can only access their own conversation history
5. WHEN a User deletes their account, THE System SHALL delete all associated conversation history

### Requirement 11: Error Handling and Resilience

**User Story:** As a user, I want the system to handle errors gracefully, so that I receive helpful feedback when something goes wrong.

#### Acceptance Criteria

1. WHEN the Bhashini_Service is unavailable, THE System SHALL display an error message and offer text input as fallback
2. WHEN the Bedrock_Service is unavailable, THE System SHALL inform the User to try again later
3. WHEN the Agmarknet_Service fails, THE System SHALL display cached market prices with a staleness warning
4. WHEN network requests timeout after 30 seconds, THE System SHALL display a timeout error message
5. THE System SHALL log all errors to a monitoring service for debugging
6. WHEN an unexpected error occurs, THE System SHALL display a generic error message without exposing technical details

### Requirement 12: Data Privacy and Compliance

**User Story:** As a user, I want my personal data and conversations to be kept private and secure, so that my information is protected.

#### Acceptance Criteria

1. THE System SHALL encrypt all data at rest in the Supabase_DB
2. THE System SHALL encrypt all data in transit using HTTPS/TLS
3. THE System SHALL not share user data with third parties without explicit consent
4. WHEN a User requests data deletion, THE System SHALL delete all associated personal data within 30 days
5. THE System SHALL comply with Indian data protection regulations
6. THE System SHALL provide a privacy policy accessible from all pages

