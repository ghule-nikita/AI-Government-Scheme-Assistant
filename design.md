# Design Document: Government Scheme Assistant

## Overview

The Government Scheme Assistant is a full-stack web application that leverages AI to help citizens discover and apply for government welfare schemes. The system uses a three-tier architecture with a React.js frontend, Node.js backend, and AWS Bedrock for AI capabilities. The design prioritizes accessibility, multilingual support, and performance in low-bandwidth environments.

### Key Design Principles

1. **Mobile-First Responsive Design**: Optimize for mobile devices as primary access point
2. **Progressive Enhancement**: Core functionality works on basic connections, enhanced features for better connectivity
3. **Accessibility**: Support for voice input, screen readers, and simple language
4. **Modularity**: Separate concerns for maintainability and testability
5. **Scalability**: Cloud-native architecture with auto-scaling capabilities

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Client Layer"
        Web[React.js Web App]
        Cache[Service Worker Cache]
    end
    
    subgraph "API Gateway"
        LB[Load Balancer]
        API[API Gateway]
    end
    
    subgraph "Application Layer"
        Auth[Auth Service]
        Profile[Profile Service]
        Eligibility[Eligibility Service]
        Scheme[Scheme Service]
        Translation[Translation Service]
        Voice[Voice Service]
    end
    
    subgraph "AI Layer"
        Bedrock[AWS Bedrock LLM]
        STT[Speech-to-Text API]
        TTS[Text-to-Speech API]
    end
    
    subgraph "Data Layer"
        DB[(MongoDB/PostgreSQL)]
        S3[S3 Storage]
    end
    
    Web --> Cache
    Web --> LB
    LB --> API
    API --> Auth
    API --> Profile
    API --> Eligibility
    API --> Scheme
    API --> Translation
    API --> Voice
    
    Eligibility --> Bedrock
    Translation --> Bedrock
    Voice --> STT
    Voice --> TTS
    
    Profile --> DB
    Scheme --> DB
    Auth --> DB
    Scheme --> S3
```

### Technology Stack

**Frontend:**
- React.js 18+ with functional components and hooks
- React Router for navigation
- Axios for HTTP requests
- Service Workers for offline caching
- Responsive CSS with mobile-first approach

**Backend:**
- Node.js 18+ with Express.js framework
- JWT for authentication tokens
- Helmet.js for security headers
- Compression middleware for response optimization
- Rate limiting with express-rate-limit

**AI Services:**
- AWS Bedrock (Claude or Titan models) for eligibility matching and text simplification
- AWS Transcribe or Google Speech-to-Text for voice input
- AWS Polly or Google Text-to-Speech for voice output
- AWS Translate or Google Translation API for multilingual support

**Database:**
- MongoDB for flexible scheme storage with JSON eligibility rules
- Alternative: PostgreSQL with JSONB columns for structured data
- Redis for session management and caching

**Infrastructure:**
- AWS EC2 or ECS for application hosting
- AWS Application Load Balancer
- AWS Auto Scaling Groups
- AWS S3 for static assets and document storage
- AWS CloudWatch for monitoring and logging

## Components and Interfaces

### Frontend Components

#### 1. ProfileForm Component

**Purpose**: Collect user demographic and socioeconomic information

**Props:**
- `onSubmit: (profile: UserProfile) => void` - Callback when profile is submitted
- `initialData?: UserProfile` - Pre-filled profile data for updates
- `language: 'en' | 'hi'` - Current language selection

**State:**
- `age: number`
- `income: number`
- `occupation: string`
- `state: string`
- `district: string`
- `errors: ValidationErrors`

**Methods:**
- `validateProfile(): boolean` - Validates all fields before submission
- `handleFieldChange(field: string, value: any): void` - Updates field and clears related errors

#### 2. SchemeList Component

**Purpose**: Display matched schemes with filtering and sorting

**Props:**
- `schemes: Scheme[]` - Array of matched schemes
- `onSchemeSelect: (schemeId: string) => void` - Callback when scheme is selected
- `language: 'en' | 'hi'` - Current language selection

**State:**
- `sortBy: 'relevance' | 'deadline' | 'benefit'`
- `filterCategory: string | null`

**Methods:**
- `sortSchemes(schemes: Scheme[], sortBy: string): Scheme[]` - Sorts schemes by criteria
- `filterSchemes(schemes: Scheme[], category: string): Scheme[]` - Filters by category

#### 3. SchemeDetail Component

**Purpose**: Display detailed scheme information with simplified explanation

**Props:**
- `scheme: Scheme` - Scheme object with all details
- `userProfile: UserProfile` - User profile for personalized checklist
- `language: 'en' | 'hi'` - Current language selection
- `onGenerateChecklist: () => void` - Callback to generate document checklist

**State:**
- `simplifiedExplanation: string` - AI-generated simple explanation
- `loading: boolean`

#### 4. VoiceInput Component

**Purpose**: Provide voice input capability for profile fields

**Props:**
- `onTranscript: (text: string) => void` - Callback with transcribed text
- `language: 'en' | 'hi'` - Language for speech recognition
- `fieldName: string` - Name of field being filled

**State:**
- `isRecording: boolean`
- `transcript: string`
- `error: string | null`

**Methods:**
- `startRecording(): void` - Initiates speech capture
- `stopRecording(): void` - Stops capture and processes audio
- `sendAudioToAPI(audioBlob: Blob): Promise<string>` - Sends audio for transcription

#### 5. LanguageSelector Component

**Purpose**: Allow users to switch between supported languages

**Props:**
- `currentLanguage: 'en' | 'hi'` - Currently selected language
- `onLanguageChange: (lang: 'en' | 'hi') => void` - Callback when language changes

#### 6. DocumentChecklist Component

**Purpose**: Display personalized document checklist with tracking

**Props:**
- `documents: Document[]` - Array of required documents
- `onToggleDocument: (docId: string) => void` - Mark document as collected

**State:**
- `collectedDocs: Set<string>` - IDs of documents marked as collected

#### 7. ApplicationGuide Component

**Purpose**: Display step-by-step application instructions

**Props:**
- `scheme: Scheme` - Scheme with application instructions
- `language: 'en' | 'hi'` - Current language selection

### Backend Services

#### 1. Profile Service

**Endpoints:**
- `POST /api/v1/profile` - Submit or update user profile
- `GET /api/v1/profile/:sessionId` - Retrieve profile for session

**Functions:**
- `validateProfile(profile: UserProfile): ValidationResult` - Validates profile data
- `normalizeLocation(state: string, district: string): Location` - Standardizes location data
- `storeProfile(sessionId: string, profile: UserProfile): Promise<void>` - Stores profile temporarily

#### 2. Eligibility Service

**Endpoints:**
- `POST /api/v1/eligibility/match` - Match user profile to schemes

**Functions:**
- `matchSchemes(profile: UserProfile): Promise<MatchResult[]>` - Finds matching schemes
- `evaluateRule(rule: EligibilityRule, profile: UserProfile): boolean` - Evaluates single rule
- `rankSchemes(matches: Scheme[], profile: UserProfile): Scheme[]` - Ranks by relevance
- `generateSuggestions(profile: UserProfile): string[]` - Suggests profile adjustments

**Algorithm for Scheme Matching:**
```
function matchSchemes(profile, schemes):
    matches = []
    
    for each scheme in schemes:
        isEligible = true
        
        for each rule in scheme.eligibilityRules:
            if not evaluateRule(rule, profile):
                isEligible = false
                break
        
        if isEligible:
            matches.append(scheme)
    
    rankedMatches = rankSchemes(matches, profile)
    return rankedMatches

function evaluateRule(rule, profile):
    profileValue = profile[rule.field]
    ruleValue = rule.value
    
    switch rule.operator:
        case "equals":
            return profileValue == ruleValue
        case "greater_than":
            return profileValue > ruleValue
        case "less_than":
            return profileValue < ruleValue
        case "greater_than_or_equal":
            return profileValue >= ruleValue
        case "less_than_or_equal":
            return profileValue <= ruleValue
        case "in_range":
            return profileValue >= ruleValue.min AND profileValue <= ruleValue.max
        case "contains":
            return ruleValue in profileValue
        case "location_match":
            return matchesLocation(profileValue, ruleValue)
    
    return false
```

#### 3. Scheme Service

**Endpoints:**
- `GET /api/v1/schemes` - List all schemes (admin)
- `GET /api/v1/schemes/:id` - Get scheme details
- `POST /api/v1/schemes` - Create new scheme (admin)
- `PUT /api/v1/schemes/:id` - Update scheme (admin)
- `DELETE /api/v1/schemes/:id` - Delete scheme (admin)

**Functions:**
- `getSchemeById(id: string): Promise<Scheme>` - Retrieves scheme from database
- `createScheme(scheme: Scheme): Promise<string>` - Creates new scheme
- `updateScheme(id: string, updates: Partial<Scheme>): Promise<void>` - Updates scheme
- `deleteScheme(id: string): Promise<void>` - Soft deletes scheme
- `validateSchemeData(scheme: Scheme): ValidationResult` - Validates scheme structure

#### 4. AI Service

**Functions:**
- `simplifySchemeText(schemeDescription: string, language: string): Promise<string>` - Generates simple explanation
- `generateDocumentChecklist(scheme: Scheme, profile: UserProfile): Promise<Document[]>` - Creates personalized checklist
- `translateText(text: string, targetLanguage: string): Promise<string>` - Translates content

**AWS Bedrock Integration:**
```javascript
async function simplifySchemeText(description, language) {
    const prompt = `Simplify the following government scheme description for an 8th-grade reading level in ${language}. 
    Use simple words and short sentences. Maintain accuracy of eligibility criteria and benefits.
    
    Scheme Description: ${description}
    
    Simplified Explanation:`;
    
    const response = await bedrockClient.invokeModel({
        modelId: "anthropic.claude-v2",
        body: JSON.stringify({
            prompt: prompt,
            max_tokens: 500,
            temperature: 0.3
        })
    });
    
    return parseResponse(response);
}
```

#### 5. Translation Service

**Endpoints:**
- `POST /api/v1/translate` - Translate text to target language

**Functions:**
- `translateContent(content: TranslatableContent, targetLang: string): Promise<TranslatableContent>` - Translates all text fields
- `cacheTranslation(key: string, translation: string): void` - Caches common translations

#### 6. Voice Service

**Endpoints:**
- `POST /api/v1/voice/transcribe` - Convert speech to text
- `POST /api/v1/voice/synthesize` - Convert text to speech

**Functions:**
- `transcribeAudio(audioBlob: Buffer, language: string): Promise<string>` - Transcribes audio
- `synthesizeSpeech(text: string, language: string): Promise<Buffer>` - Generates audio

#### 7. Auth Service

**Endpoints:**
- `POST /api/v1/admin/login` - Admin authentication
- `POST /api/v1/admin/refresh` - Refresh auth token

**Functions:**
- `authenticateAdmin(username: string, password: string): Promise<AuthToken>` - Validates credentials
- `generateToken(adminId: string): string` - Creates JWT token
- `verifyToken(token: string): TokenPayload | null` - Validates token
- `refreshToken(oldToken: string): string` - Issues new token

## Data Models

### UserProfile

```typescript
interface UserProfile {
    sessionId: string;
    age: number;
    income: number;
    occupation: string;
    location: {
        state: string;
        district: string;
    };
    specialCategories?: string[]; // e.g., ["senior_citizen", "disabled"]
    createdAt: Date;
    expiresAt: Date;
}
```

### Scheme

```typescript
interface Scheme {
    id: string;
    name: {
        en: string;
        hi: string;
    };
    description: {
        en: string;
        hi: string;
    };
    category: string;
    eligibilityRules: EligibilityRule[];
    benefits: {
        en: string;
        hi: string;
    };
    benefitAmount?: number;
    documentsRequired: Document[];
    applicationInstructions: ApplicationInstructions;
    deadline?: Date;
    targetLocation?: {
        states?: string[];
        districts?: string[];
    };
    isActive: boolean;
    createdAt: Date;
    updatedAt: Date;
}
```

### EligibilityRule

```typescript
interface EligibilityRule {
    field: string; // "age", "income", "occupation", "location", "specialCategories"
    operator: "equals" | "greater_than" | "less_than" | "greater_than_or_equal" | 
              "less_than_or_equal" | "in_range" | "contains" | "location_match";
    value: any; // Type depends on field and operator
}
```

### Document

```typescript
interface Document {
    id: string;
    name: {
        en: string;
        hi: string;
    };
    purpose: {
        en: string;
        hi: string;
    };
    whereToObtain: {
        en: string;
        hi: string;
    };
    requiredFor?: string[]; // Special categories this applies to
}
```

### ApplicationInstructions

```typescript
interface ApplicationInstructions {
    steps: {
        en: string[];
        hi: string[];
    };
    onlinePortalUrl?: string;
    officeAddress?: {
        en: string;
        hi: string;
    };
    processingTime: {
        en: string;
        hi: string;
    };
    contactInfo: {
        phone?: string;
        email?: string;
        helpline?: string;
    };
}
```

### MatchResult

```typescript
interface MatchResult {
    scheme: Scheme;
    relevanceScore: number;
    matchedCriteria: string[];
}
```

### ValidationResult

```typescript
interface ValidationResult {
    isValid: boolean;
    errors: {
        field: string;
        message: string;
    }[];
}
```


## API Specifications

### REST API Endpoints

#### Profile Management

**POST /api/v1/profile**
```json
Request:
{
    "age": 45,
    "income": 150000,
    "occupation": "farmer",
    "location": {
        "state": "Maharashtra",
        "district": "Pune"
    },
    "specialCategories": ["senior_citizen"]
}

Response (200):
{
    "sessionId": "sess_abc123",
    "profile": { /* UserProfile object */ },
    "expiresAt": "2024-01-15T18:00:00Z"
}

Response (400):
{
    "error": "VALIDATION_ERROR",
    "message": "Invalid profile data",
    "details": [
        {
            "field": "age",
            "message": "Age must be a positive integer"
        }
    ]
}
```

#### Eligibility Matching

**POST /api/v1/eligibility/match**
```json
Request:
{
    "sessionId": "sess_abc123"
}

Response (200):
{
    "matches": [
        {
            "scheme": { /* Scheme object */ },
            "relevanceScore": 0.95,
            "matchedCriteria": ["age", "income", "location"]
        }
    ],
    "totalMatches": 5,
    "suggestions": []
}

Response (200 - No matches):
{
    "matches": [],
    "totalMatches": 0,
    "suggestions": [
        "Consider updating your income bracket",
        "Check schemes available in neighboring districts"
    ]
}
```

#### Scheme Management

**GET /api/v1/schemes/:id**
```json
Response (200):
{
    "scheme": { /* Scheme object */ }
}

Response (404):
{
    "error": "SCHEME_NOT_FOUND",
    "message": "Scheme with ID xyz not found"
}
```

**POST /api/v1/schemes** (Admin only)
```json
Request Headers:
{
    "Authorization": "Bearer <admin_token>"
}

Request:
{
    "name": {
        "en": "Pradhan Mantri Kisan Samman Nidhi",
        "hi": "प्रधानमंत्री किसान सम्मान निधि"
    },
    "description": { /* ... */ },
    "category": "agriculture",
    "eligibilityRules": [
        {
            "field": "occupation",
            "operator": "equals",
            "value": "farmer"
        },
        {
            "field": "income",
            "operator": "less_than_or_equal",
            "value": 200000
        }
    ],
    /* ... other fields */
}

Response (201):
{
    "schemeId": "scheme_xyz789",
    "message": "Scheme created successfully"
}

Response (401):
{
    "error": "UNAUTHORIZED",
    "message": "Invalid or expired token"
}
```

#### Translation

**POST /api/v1/translate**
```json
Request:
{
    "text": "This scheme provides financial assistance",
    "targetLanguage": "hi"
}

Response (200):
{
    "translatedText": "यह योजना वित्तीय सहायता प्रदान करती है",
    "sourceLanguage": "en",
    "targetLanguage": "hi"
}
```

#### Voice Services

**POST /api/v1/voice/transcribe**
```json
Request (multipart/form-data):
{
    "audio": <audio file>,
    "language": "hi"
}

Response (200):
{
    "transcript": "मेरी उम्र पैंतालीस साल है",
    "confidence": 0.92
}
```

**POST /api/v1/voice/synthesize**
```json
Request:
{
    "text": "आपकी प्रोफ़ाइल सफलतापूर्वक सबमिट की गई है",
    "language": "hi",
    "voice": "female"
}

Response (200):
{
    "audioUrl": "https://s3.amazonaws.com/audio/xyz.mp3",
    "duration": 3.5
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| VALIDATION_ERROR | 400 | Request data validation failed |
| UNAUTHORIZED | 401 | Authentication required or token invalid |
| FORBIDDEN | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource not found |
| RATE_LIMIT_EXCEEDED | 429 | Too many requests |
| INTERNAL_ERROR | 500 | Server error |
| SERVICE_UNAVAILABLE | 503 | External service (AI, translation) unavailable |

## Performance Optimization

### Caching Strategy

**Frontend Caching:**
- Service Worker caches static assets (HTML, CSS, JS, images)
- IndexedDB stores up to 50 most recently viewed schemes
- LocalStorage stores user language preference and session ID
- Cache invalidation on version updates

**Backend Caching:**
- Redis caches frequently accessed schemes (TTL: 1 hour)
- Redis caches common translations (TTL: 24 hours)
- Redis stores session data (TTL: 30 minutes)
- Cache warming for popular schemes on deployment

### Low-Bandwidth Optimizations

1. **Progressive Loading**: Load critical content first (scheme name, benefits) before detailed information
2. **Image Optimization**: Serve WebP format with JPEG fallback, lazy load images
3. **Response Compression**: Gzip/Brotli compression for all API responses
4. **Minimal JavaScript**: Code splitting, load only necessary components
5. **Text-Only Mode**: Detect slow connections (< 2G) and serve simplified HTML
6. **Reduced Payload**: Paginate scheme lists, limit initial results to 10

### Database Optimization

**Indexes:**
- `schemes.category` - For category filtering
- `schemes.targetLocation.states` - For location-based queries
- `schemes.isActive` - For active scheme queries
- `schemes.deadline` - For sorting by deadline
- Compound index on `(isActive, category, targetLocation.states)` for common queries

**Query Optimization:**
- Use projection to return only required fields
- Implement pagination for large result sets
- Use aggregation pipelines for complex matching logic
- Connection pooling for database connections

## Security Considerations

### Authentication and Authorization

**Admin Authentication:**
- JWT tokens with 1-hour expiration
- Refresh tokens with 7-day expiration
- Secure password hashing with bcrypt (cost factor: 12)
- Rate limiting on login endpoint (5 attempts per 15 minutes)

**User Sessions:**
- Session IDs generated with cryptographically secure random values
- Session data expires after 30 minutes of inactivity
- No persistent storage of sensitive user data without consent

### Data Protection

**Encryption:**
- TLS 1.3 for all data in transit
- Encrypt sensitive profile fields (income) at rest using AES-256
- Environment variables for API keys and secrets
- AWS KMS for key management

**Input Validation:**
- Sanitize all user inputs to prevent injection attacks
- Validate data types and ranges on both client and server
- Use parameterized queries for database operations
- Content Security Policy headers to prevent XSS

**Rate Limiting:**
- 100 requests per minute per IP for public endpoints
- 1000 requests per minute for authenticated admin endpoints
- Exponential backoff for repeated violations

### OWASP Top 10 Mitigations

1. **Injection**: Parameterized queries, input validation
2. **Broken Authentication**: Secure token management, password policies
3. **Sensitive Data Exposure**: Encryption at rest and in transit
4. **XML External Entities**: Not applicable (JSON API)
5. **Broken Access Control**: Role-based access control for admin endpoints
6. **Security Misconfiguration**: Security headers (Helmet.js), disable unnecessary features
7. **XSS**: Content Security Policy, input sanitization, output encoding
8. **Insecure Deserialization**: Validate JSON structure before parsing
9. **Using Components with Known Vulnerabilities**: Regular dependency updates, automated scanning
10. **Insufficient Logging**: Comprehensive logging with CloudWatch, audit trails for admin actions


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property Reflection

After analyzing all acceptance criteria, I identified several areas of redundancy:

1. **Profile validation properties (1.2, 1.3)** can be combined into a comprehensive validation property
2. **Caching properties (8.4, 9.1)** describe the same behavior and can be unified
3. **Rule validation properties (10.4, 11.5)** both test eligibility rule validation and can be combined
4. **API response properties (13.2, 13.3)** both test error handling and can be unified

The following properties represent the unique, non-redundant correctness guarantees for the system:

### Profile Management Properties

**Property 1: Profile validation completeness**
*For any* user profile submission, the validation function should identify all missing required fields (age, income, occupation, location) and all invalid field values (negative age, negative income, unrecognized location), returning a complete list of validation errors.
**Validates: Requirements 1.2, 1.3**

**Property 2: Profile storage round-trip**
*For any* valid user profile, storing it with a session ID and then retrieving it by that session ID should return an equivalent profile with all fields preserved.
**Validates: Requirements 1.4**

**Property 3: Profile update persistence**
*For any* existing profile and any valid profile updates, applying the updates and retrieving the profile should reflect all the new values.
**Validates: Requirements 1.5**

### Eligibility Matching Properties

**Property 4: Scheme evaluation completeness**
*For any* user profile and scheme database, the eligibility matching process should evaluate every active scheme in the database against the profile.
**Validates: Requirements 2.1**

**Property 5: Eligibility rule operator correctness**
*For any* eligibility rule with a supported operator (equals, greater_than, less_than, greater_than_or_equal, less_than_or_equal, in_range, contains) and any profile value, the rule evaluation should return the mathematically correct boolean result based on the operator semantics.
**Validates: Requirements 2.2, 11.2**

**Property 6: Multiple criteria conjunction**
*For any* scheme with multiple eligibility rules, a profile should match the scheme if and only if it satisfies all rules (logical AND).
**Validates: Requirements 11.3**

**Property 7: Scheme ranking consistency**
*For any* set of matched schemes, the ranking function should order them such that for any two adjacent schemes in the result, the higher-ranked scheme has either a greater benefit amount or a closer deadline (or both).
**Validates: Requirements 2.3**

**Property 8: Location hierarchy matching**
*For any* location-based eligibility rule and user location, if the user's location matches at any hierarchy level (state, district, block), the rule should evaluate to true.
**Validates: Requirements 11.4**

### Content Generation Properties

**Property 9: Scheme explanation generation**
*For any* scheme, requesting a simplified explanation should return a non-empty string containing the scheme name and benefits.
**Validates: Requirements 3.1**

**Property 10: Scheme display completeness**
*For any* scheme displayed to a user, the rendered output should contain the scheme name, benefits summary, eligibility criteria, and application deadline (if present).
**Validates: Requirements 3.3**

**Property 11: Document checklist completeness**
*For any* scheme and user profile, the generated document checklist should include all base documents required by the scheme plus any additional documents required by the user's special categories.
**Validates: Requirements 4.1, 4.3**

**Property 12: Document field completeness**
*For any* document in a generated checklist, it should contain name, purpose, and whereToObtain fields in the requested language.
**Validates: Requirements 4.2**

**Property 13: Document tracking state**
*For any* document in a checklist, marking it as collected and then querying the checklist should show that document as collected.
**Validates: Requirements 4.4**

**Property 14: Application guide structure**
*For any* scheme, the generated application guide should contain a non-empty array of numbered steps and either an online portal URL or a physical office address.
**Validates: Requirements 5.1, 5.2**

**Property 15: Application guide conditional links**
*For any* scheme with an online portal URL, the application guide should include that URL as a clickable link.
**Validates: Requirements 5.3**

**Property 16: Application guide required fields**
*For any* scheme, the application guide should include estimated processing time and at least one form of contact information (phone, email, or helpline).
**Validates: Requirements 5.4**

### Multilingual Properties

**Property 17: Language content availability**
*For any* user-facing content (scheme name, description, benefits), it should be available in both English and Hindi.
**Validates: Requirements 6.1**

**Property 18: Language preference persistence**
*For any* user session, setting a language preference to English or Hindi and then retrieving the preference should return the same language.
**Validates: Requirements 6.4**

### Voice Interface Properties

**Property 19: Speech-to-text transcription**
*For any* audio input in a supported language (English or Hindi), the transcription service should return a text string in the same language.
**Validates: Requirements 7.2**

**Property 20: Text-to-speech synthesis**
*For any* text string in a supported language (English or Hindi), the text-to-speech service should return an audio file in the same language.
**Validates: Requirements 7.4**

### Caching and Offline Properties

**Property 21: Critical content priority**
*For any* scheme data response, critical fields (name, benefits, eligibility criteria) should appear in the response payload before non-critical fields (detailed instructions, images).
**Validates: Requirements 8.1**

**Property 22: Response compression**
*For any* API response, the HTTP headers should indicate compression (gzip or brotli encoding).
**Validates: Requirements 8.3**

**Property 23: Scheme caching on view**
*For any* scheme viewed by a user while online, that scheme should be stored in the local cache and retrievable offline.
**Validates: Requirements 8.4, 9.1**

**Property 24: Offline feature restriction**
*For any* system state in offline mode, features requiring server communication (eligibility matching, profile updates, scheme creation) should be disabled or return appropriate offline errors.
**Validates: Requirements 9.3**

**Property 25: Cache size limit**
*For any* sequence of scheme views, the cache should contain at most the 50 most recently viewed schemes, evicting older schemes when the limit is exceeded.
**Validates: Requirements 9.5**

### Admin and Security Properties

**Property 26: Authentication requirement**
*For any* admin endpoint request without a valid authentication token, the system should return a 401 Unauthorized response.
**Validates: Requirements 10.1**

**Property 27: Scheme validation on creation**
*For any* scheme creation or update request, if any required field (name, description, eligibility rules, benefits) is missing, the system should reject the request with a validation error.
**Validates: Requirements 10.3**

**Property 28: Eligibility rule validation**
*For any* eligibility rule in a scheme creation or update request, if the rule has invalid JSON structure or contains unsupported operators, the system should reject the request with a validation error.
**Validates: Requirements 10.4, 11.5**

**Property 29: Scheme update immediacy**
*For any* scheme update by an admin, immediately querying that scheme should return the updated data.
**Validates: Requirements 10.5**

**Property 30: Eligibility rule structure**
*For any* eligibility rule stored in the system, it should have a JSON structure containing field, operator, and value properties.
**Validates: Requirements 11.1**

**Property 31: Sensitive data encryption**
*For any* user profile stored in the database, sensitive fields (income) should be encrypted, not stored as plaintext.
**Validates: Requirements 12.2**

**Property 32: Session data expiration**
*For any* user session, if the session expiration time has passed, attempting to retrieve the session data should return null or an expired session error.
**Validates: Requirements 12.3**

**Property 33: Token expiration**
*For any* authentication token, if the token's expiration time has passed, using it for authentication should return a 401 Unauthorized response.
**Validates: Requirements 12.4**

**Property 34: Rate limiting enforcement**
*For any* IP address making requests to a rate-limited endpoint, if the number of requests exceeds the limit within the time window, subsequent requests should return a 429 Too Many Requests response.
**Validates: Requirements 12.5**

### API Properties

**Property 35: HTTP status code correctness**
*For any* API request, the response should have an appropriate HTTP status code: 200 for success, 400 for validation errors, 401 for authentication failures, 404 for not found, 500 for server errors.
**Validates: Requirements 13.2**

**Property 36: Error response structure**
*For any* API error response (4xx or 5xx status), the response body should contain an error code and a human-readable message.
**Validates: Requirements 13.3**

### Database Properties

**Property 37: Scheme data completeness**
*For any* scheme stored in the database, it should contain all required fields: name, description, eligibility rules, benefits, documents required, and application instructions.
**Validates: Requirements 15.1**

**Property 38: Scheme filtering correctness**
*For any* scheme query with filters (category, location, eligibility criteria), all returned schemes should satisfy the filter conditions.
**Validates: Requirements 15.2**

**Property 39: Database error handling**
*For any* database operation that fails, the system should log the error and return an appropriate error response to the user (not exposing internal database details).
**Validates: Requirements 15.4**


## Error Handling

### Error Categories

**Validation Errors (400 Bad Request):**
- Missing required fields in profile or scheme data
- Invalid data types (non-numeric age, negative income)
- Unrecognized location values
- Malformed eligibility rules
- Invalid JSON structure

**Authentication Errors (401 Unauthorized):**
- Missing authentication token
- Expired authentication token
- Invalid token signature
- Revoked token

**Authorization Errors (403 Forbidden):**
- Non-admin user attempting admin operations
- Insufficient permissions for requested operation

**Not Found Errors (404 Not Found):**
- Scheme ID does not exist
- Session ID not found or expired
- Endpoint does not exist

**Rate Limiting Errors (429 Too Many Requests):**
- Exceeded request rate limit
- Too many failed authentication attempts

**Server Errors (500 Internal Server Error):**
- Database connection failures
- Unhandled exceptions
- AI service unavailable

**Service Unavailable (503 Service Unavailable):**
- External AI service (Bedrock) timeout
- Translation service unavailable
- Voice service unavailable

### Error Response Format

All error responses follow a consistent structure:

```json
{
    "error": "ERROR_CODE",
    "message": "Human-readable error description",
    "details": [
        {
            "field": "fieldName",
            "message": "Specific field error"
        }
    ],
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
}
```

### Error Handling Strategies

**Frontend Error Handling:**
1. Display user-friendly error messages in the selected language
2. Highlight specific form fields with validation errors
3. Provide actionable suggestions for error resolution
4. Implement retry logic for transient network errors
5. Gracefully degrade to offline mode when server is unreachable

**Backend Error Handling:**
1. Log all errors with context (request ID, user session, timestamp)
2. Sanitize error messages to avoid exposing sensitive information
3. Implement circuit breakers for external service calls
4. Return appropriate HTTP status codes
5. Provide detailed error information in development, sanitized in production

**Database Error Handling:**
1. Retry transient connection errors with exponential backoff
2. Log query failures with sanitized query information
3. Return generic error messages to users
4. Implement connection pooling to prevent connection exhaustion
5. Monitor slow queries and connection pool health

**AI Service Error Handling:**
1. Implement timeout for AI service calls (10 seconds)
2. Provide fallback responses when AI service is unavailable
3. Cache successful AI responses to reduce API calls
4. Retry failed requests with exponential backoff (max 3 attempts)
5. Log AI service failures for monitoring

## Testing Strategy

### Dual Testing Approach

The system will employ both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases (empty inputs, boundary values, special characters)
- Error conditions and exception handling
- Integration points between components
- Mock external services (AI, translation, voice)

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Minimum 100 iterations per property test
- Each test references its design document property
- Tag format: **Feature: government-scheme-assistant, Property {number}: {property_text}**

### Testing Framework Selection

**Frontend Testing:**
- Jest for unit tests
- React Testing Library for component tests
- fast-check for property-based testing
- Cypress for end-to-end tests

**Backend Testing:**
- Jest for unit tests
- Supertest for API integration tests
- fast-check for property-based testing
- Mock AWS services with aws-sdk-mock

### Property-Based Testing Configuration

Each property test will:
1. Run minimum 100 iterations with randomly generated inputs
2. Include a comment tag referencing the design property
3. Use appropriate generators for data types (profiles, schemes, rules)
4. Verify the property holds for all generated inputs

Example property test structure:

```javascript
// Feature: government-scheme-assistant, Property 2: Profile storage round-trip
describe('Profile storage round-trip', () => {
    it('should preserve all profile fields after store and retrieve', () => {
        fc.assert(
            fc.property(
                profileGenerator(),
                async (profile) => {
                    const sessionId = generateSessionId();
                    await storeProfile(sessionId, profile);
                    const retrieved = await getProfile(sessionId);
                    
                    expect(retrieved).toEqual(profile);
                }
            ),
            { numRuns: 100 }
        );
    });
});
```

### Test Coverage Goals

- Unit test coverage: 80% minimum
- Property test coverage: All 39 correctness properties
- Integration test coverage: All API endpoints
- End-to-end test coverage: Critical user flows (profile submission, scheme matching, application guidance)

### Test Data Generators

**Profile Generator:**
```javascript
const profileGenerator = () => fc.record({
    age: fc.integer({ min: 1, max: 120 }),
    income: fc.integer({ min: 0, max: 10000000 }),
    occupation: fc.constantFrom('farmer', 'worker', 'student', 'retired', 'self-employed'),
    location: fc.record({
        state: fc.constantFrom('Maharashtra', 'Karnataka', 'Tamil Nadu', 'Gujarat'),
        district: fc.string({ minLength: 3, maxLength: 30 })
    }),
    specialCategories: fc.array(
        fc.constantFrom('senior_citizen', 'disabled', 'woman', 'minority'),
        { maxLength: 3 }
    )
});
```

**Eligibility Rule Generator:**
```javascript
const eligibilityRuleGenerator = () => fc.record({
    field: fc.constantFrom('age', 'income', 'occupation', 'location'),
    operator: fc.constantFrom('equals', 'greater_than', 'less_than', 'in_range', 'contains'),
    value: fc.oneof(
        fc.integer(),
        fc.string(),
        fc.record({ min: fc.integer(), max: fc.integer() })
    )
});
```

**Scheme Generator:**
```javascript
const schemeGenerator = () => fc.record({
    id: fc.uuid(),
    name: fc.record({
        en: fc.string({ minLength: 10, maxLength: 100 }),
        hi: fc.string({ minLength: 10, maxLength: 100 })
    }),
    description: fc.record({
        en: fc.string({ minLength: 50, maxLength: 500 }),
        hi: fc.string({ minLength: 50, maxLength: 500 })
    }),
    category: fc.constantFrom('agriculture', 'education', 'health', 'housing', 'employment'),
    eligibilityRules: fc.array(eligibilityRuleGenerator(), { minLength: 1, maxLength: 5 }),
    benefits: fc.record({
        en: fc.string({ minLength: 20, maxLength: 200 }),
        hi: fc.string({ minLength: 20, maxLength: 200 })
    }),
    benefitAmount: fc.option(fc.integer({ min: 1000, max: 1000000 })),
    isActive: fc.boolean()
});
```

### Continuous Integration

- Run all tests on every pull request
- Block merges if tests fail or coverage drops below threshold
- Run property tests with increased iterations (1000) in nightly builds
- Monitor test execution time and optimize slow tests
- Generate coverage reports and track trends

### Manual Testing

While automated tests provide comprehensive coverage, manual testing is required for:
- Accessibility with screen readers
- Voice input accuracy in noisy environments
- User experience on various devices and screen sizes
- Performance on actual low-bandwidth connections
- Multilingual content accuracy and cultural appropriateness

