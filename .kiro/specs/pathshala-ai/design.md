# Pathshala AI - Design Document

## System Architecture

### High-Level Architecture
The system follows a serverless, cloud-native architecture using AWS services:

```
Frontend (React/Next.js)
    ↓
AWS Lambda API Gateway (FastAPI/Node.js)
    ↓
┌─────────────────────────────────────────┐
│  AWS AI Services Layer                  │
│  - Amazon Bedrock (Content Generation)  │
│  - Amazon Translate (Regional Language) │
│  - Amazon Polly (Voice Synthesis)       │
│  - Amazon Textract (Answer Analysis)    │
└─────────────────────────────────────────┘
    ↓
┌─────────────────────────────────────────┐
│  Data Layer                             │
│  - Amazon S3 (Content Storage)          │
│  - DynamoDB (User Data)                 │
└─────────────────────────────────────────┘
```

## Component Design

### 1. Frontend Layer (React/Next.js)

#### 1.1 Key Components
- **Dashboard**: Teacher/student home page with quick access to features
- **ContentGenerator**: Interface for creating educational content
- **TranslationPanel**: Language selection and translation controls
- **AudioPlayer**: Playback for voice-synthesized content
- **AnswerSubmission**: Student answer upload and analysis interface
- **ProgressTracker**: Student performance visualization

#### 1.2 State Management
- Use React Context API or Redux for global state
- Local storage for offline capability (future scope)
- Session management for authentication

#### 1.3 Responsive Design
- Mobile-first approach for accessibility
- Simplified UI for low digital literacy users
- Large touch targets and clear visual hierarchy

### 2. Backend Layer (FastAPI/Node.js)

#### 2.1 API Endpoints

**Content Generation**
```
POST /api/content/generate
Request: { topic, subject, grade, language }
Response: { contentId, text, metadata }
```

**Translation**
```
POST /api/translate
Request: { contentId, targetLanguage }
Response: { translatedText, language }
```

**Voice Synthesis**
```
POST /api/voice/synthesize
Request: { text, language, voiceId }
Response: { audioUrl, duration }
```

**Answer Analysis**
```
POST /api/answers/analyze
Request: { answerId, imageUrl, expectedAnswer }
Response: { score, feedback, extractedText }
```

**User Data**
```
GET /api/users/{userId}/progress
POST /api/users/{userId}/progress
```

#### 2.2 Business Logic Layer
- **ContentService**: Orchestrates content generation workflow
- **TranslationService**: Manages translation requests and caching
- **VoiceService**: Handles audio generation and storage
- **AnalysisService**: Coordinates answer extraction and evaluation
- **UserService**: Manages user data and authentication

### 3. AWS AI Services Integration

#### 3.1 Amazon Bedrock (Content Generation)
- **Model Selection**: Use Claude or Titan models for content generation
- **Prompt Engineering**: 
  - Include curriculum context
  - Specify grade level and subject
  - Request structured output format
- **Response Processing**: Parse and validate generated content
- **Caching**: Store frequently requested content to reduce costs

#### 3.2 Amazon Translate
- **Language Support**: Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, Punjabi, Urdu
- **Batch Processing**: Group translation requests for efficiency
- **Quality Assurance**: Implement confidence score thresholds
- **Fallback**: Manual review option for low-confidence translations

#### 3.3 Amazon Polly
- **Voice Selection**: 
  - Neural voices for better quality
  - Regional voice options for authenticity
- **SSML Support**: Control pronunciation, pauses, emphasis
- **Audio Format**: MP3 for web compatibility
- **Streaming**: Support progressive audio loading

#### 3.4 Amazon Textract
- **Document Analysis**: Extract text from images/PDFs
- **Handwriting Recognition**: Support for student handwritten answers
- **Form Processing**: Structured data extraction from worksheets
- **Post-Processing**: Clean and normalize extracted text

### 4. Data Layer

#### 4.1 Amazon S3 Structure
```
pathshala-ai-content/
├── generated-content/
│   ├── {contentId}/
│   │   ├── original.json
│   │   └── translations/
│   │       ├── hi.json
│   │       └── ta.json
├── audio/
│   └── {audioId}.mp3
└── student-answers/
    └── {answerId}/
        ├── original.jpg
        └── extracted.txt
```

#### 4.2 DynamoDB Schema

**Users Table**
```
{
  userId: String (PK),
  userType: String, // teacher | student
  name: String,
  email: String,
  school: String,
  createdAt: Number,
  lastLogin: Number
}
```

**Content Table**
```
{
  contentId: String (PK),
  teacherId: String (GSI),
  topic: String,
  subject: String,
  grade: String,
  originalLanguage: String,
  s3Key: String,
  createdAt: Number,
  usageCount: Number
}
```

**StudentProgress Table**
```
{
  progressId: String (PK),
  studentId: String (GSI),
  contentId: String,
  score: Number,
  completedAt: Number,
  feedback: String
}
```

### 5. AWS Lambda Functions

#### 5.1 Function Organization
- **ContentGeneratorFunction**: Handles Bedrock API calls
- **TranslationFunction**: Manages Translate service
- **VoiceSynthesisFunction**: Polly integration
- **AnswerAnalysisFunction**: Textract and NLP processing
- **DataAccessFunction**: DynamoDB operations

#### 5.2 Configuration
- Memory: 512MB - 1024MB based on function
- Timeout: 30 seconds for AI operations, 5 seconds for data access
- Concurrency: Reserved capacity for peak hours
- Environment Variables: API keys, S3 bucket names, DynamoDB table names

### 6. Security Design

#### 6.1 Authentication & Authorization
- AWS Cognito for user authentication
- JWT tokens for API authorization
- Role-based access control (teacher vs student)
- Session timeout: 24 hours

#### 6.2 Data Protection
- S3 bucket encryption at rest (AES-256)
- DynamoDB encryption enabled
- TLS 1.2+ for data in transit
- Signed URLs for S3 content access (expiry: 1 hour)

#### 6.3 API Security
- API Gateway throttling: 100 requests/second per user
- WAF rules for common attack patterns
- Input validation and sanitization
- CORS configuration for frontend domain

### 7. Cost Optimization Strategy

#### 7.1 Service Usage Optimization
- **Bedrock**: Cache common content, use smaller models when possible
- **Translate**: Batch requests, cache translations
- **Polly**: Cache audio files, reuse for identical text
- **Textract**: Optimize image quality before processing
- **Lambda**: Right-size memory, use provisioned concurrency sparingly
- **S3**: Use Intelligent-Tiering, lifecycle policies for old content
- **DynamoDB**: On-demand pricing, optimize query patterns

#### 7.2 Cost Monitoring
- CloudWatch dashboards for service usage
- Budget alerts at ₹50 per classroom
- Monthly cost analysis and optimization reviews

### 8. Performance Optimization

#### 8.1 Caching Strategy
- CloudFront CDN for static assets
- API Gateway caching for frequent requests
- Application-level caching for translations and audio
- DynamoDB DAX for hot data access

#### 8.2 Async Processing
- SQS queues for batch operations
- EventBridge for scheduled tasks
- Step Functions for complex workflows

### 9. Monitoring & Logging

#### 9.1 CloudWatch Metrics
- API latency and error rates
- Lambda execution duration and errors
- AI service usage and costs
- Database read/write capacity

#### 9.2 Logging Strategy
- Structured JSON logs
- Log retention: 30 days
- Error tracking and alerting
- User activity audit logs

### 10. Deployment Architecture

#### 10.1 CI/CD Pipeline
- GitHub Actions or AWS CodePipeline
- Automated testing before deployment
- Staging environment for validation
- Blue-green deployment for zero downtime

#### 10.2 Infrastructure as Code
- AWS CDK or Terraform for resource provisioning
- Version-controlled infrastructure
- Environment-specific configurations

## UI/UX Design Principles

### 1. Simplicity First
- Minimal clicks to accomplish tasks
- Clear call-to-action buttons
- Progressive disclosure of advanced features

### 2. Vernacular Support
- UI text in regional languages
- Cultural context in design elements
- Icons and visuals for low-literacy users

### 3. Feedback & Guidance
- Loading indicators for AI operations
- Success/error messages in simple language
- Tooltips and help text throughout

### 4. Accessibility
- High contrast color schemes
- Large font sizes (minimum 16px)
- Keyboard navigation support
- Screen reader compatibility

## Integration Points

### 1. Future Government School Integration
- REST API for school management systems
- Bulk user import via CSV
- SSO integration capability
- Standardized reporting formats

### 2. Offline Mode Preparation
- Service Worker for PWA
- IndexedDB for local data storage
- Background sync API for updates
- Conflict resolution strategy

## Risk Mitigation

### 1. AI Service Availability
- Fallback to cached content
- Graceful degradation of features
- User notification of service issues

### 2. Cost Overruns
- Hard limits on API calls per user
- Automatic scaling restrictions
- Real-time cost monitoring and alerts

### 3. Data Loss
- Automated S3 backups
- DynamoDB point-in-time recovery
- Regular backup testing

## Success Metrics & Analytics

### 1. Usage Metrics
- Daily/monthly active users
- Feature adoption rates
- Content generation frequency
- Translation language distribution

### 2. Performance Metrics
- API response times (p50, p95, p99)
- AI service latency
- Error rates by endpoint
- User session duration

### 3. Business Metrics
- Cost per classroom
- Teacher retention rate
- Student engagement scores
- Content reuse rate
