# NeuroPlay Design Document

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Client Browser                          │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ React UI     │  │ AI Models    │  │ Web APIs     │     │
│  │ Components   │  │ (TensorFlow) │  │ (Speech/Cam) │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                           │
                    HTTP/REST (CORS)
                           │
┌─────────────────────────────────────────────────────────────┐
│                   Express.js Backend                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ Routes       │  │ Middleware   │  │ Controllers  │     │
│  │ (API Layer)  │  │ (Auth/Valid) │  │ (Business)   │     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
└─────────────────────────────────────────────────────────────┘
                           │
                    Mongoose ODM
                           │
┌─────────────────────────────────────────────────────────────┐
│                      MongoDB Database                       │
│  Collections: Users, Children, GameSessions, Progress,      │
│               FaceCaptures, GazeTracking                    │
└─────────────────────────────────────────────────────────────┘
```

### Component Interaction Flow

1. **User Authentication Flow**
   - User submits credentials → Frontend validates → API call to `/api/auth/login`
   - Backend validates → Generates JWT → Returns token + user data
   - Frontend stores token → Includes in Authorization header for protected routes

2. **Game Session Flow**
   - User selects game → Game component loads → AI models initialize (if needed)
   - User plays game → Real-time feedback via AI inference
   - Game ends → Score calculated → POST to `/api/dashboard/game-session`
   - Backend saves to GameSession collection → Updates Progress collection

3. **Analytics Flow**
   - Dashboard loads → GET `/api/analytics/progress` with userId
   - Backend queries Progress + GameSession collections → Aggregates data
   - Returns formatted data → Frontend renders charts via Recharts

## Data Model Design

### Core Entities & Relationships

```
User (1) ──────< (N) Child
  │                    │
  │                    │
  └──< (N) GameSession │
  │                    │
  └──< (N) Progress    │
  │                    │
  └──< (N) FaceCapture │
  │                    │
  └──< (N) GazeTracking
```

### Schema Definitions

#### User Model
```javascript
{
  email: String (unique, required),
  username: String (unique, required, 3-30 chars),
  passwordHash: String (bcrypt hashed, required),
  role: Enum ['parent', 'therapist', 'user', 'admin'],
  resetToken: String (optional, for password reset),
  resetTokenExpiry: Date (optional),
  createdAt: Date (auto),
  updatedAt: Date (auto)
}
```

**Indexes**: email, username

#### Child Model
```javascript
{
  name: String (required),
  age: Number (required),
  parentId: ObjectId → User (required),
  totalSessions: Number (default: 0),
  lastSession: Date (default: now),
  progressScore: Number (default: 0),
  skillsImproving: [String],
  areasNeedingSupport: [String],
  createdAt: Date (auto),
  updatedAt: Date (auto)
}
```

**Indexes**: parentId

#### GameSession Model
```javascript
{
  userId: ObjectId → User (required),
  gameId: Number (1-5, required),
  gameName: String (required),
  score: Number (required),
  accuracy: Number (default: 0),
  duration: Number (seconds, default: 0),
  levelReached: Number (default: 1),
  metadata: Object (flexible, game-specific data),
  playedAt: Date (default: now)
}
```

**Game IDs**:
- 1: Emotion Match
- 2: Reaction Test (Pattern)
- 3: Face Mimic
- 4: Imitation Game
- 5: Sound Scape

**Indexes**: userId, playedAt

#### Progress Model
```javascript
{
  userId: ObjectId → User (required),
  childId: ObjectId → Child (optional),
  skillType: String (required),
  weekNumber: Number (required),
  score: Number (0-100, required),
  assessmentDate: Date (required),
  notes: String (optional),
  createdAt: Date (auto)
}
```

**Skill Types**: 'social-skills', 'cognitive-skills', 'motor-skills', 'emotional-regulation', 'sensory-processing'

**Indexes**: (userId, skillType, weekNumber), (childId, skillType, weekNumber)

#### FaceCapture Model
```javascript
{
  userId: ObjectId → User,
  childId: ObjectId → Child,
  sessionId: ObjectId → GameSession,
  imagePath: String (uploads/face_data/{childId}/{filename}),
  emotion: String,
  confidence: Number (0-1),
  timestamp: Date,
  metadata: Object
}
```

#### GazeTracking Model
```javascript
{
  sessionId: String (required, indexed),
  userId: String (required, indexed),
  videoId: String (required, indexed),
  therapistId: String (optional, indexed),
  videoTitle: String,
  videoTimestamp: Number,
  attentionScore: Number (0-100, default: 50),
  gazePoint: { x: Number, y: Number },
  isLookingAtScreen: Boolean (default: true),
  blinkDetected: Boolean,
  emotion: Enum ['neutral', 'happy', 'sad', 'angry', 'surprised', 'fearful', 'confused', 'focused'],
  startTime: Date (default: now),
  endTime: Date,
  duration: Number,
  completionPercentage: Number,
  status: Enum ['active', 'completed', 'paused', 'abandoned'],
  metadata: Mixed (flexible),
  timestamps: true (createdAt, updatedAt)
}
```

**Indexes**: (userId, createdAt), (therapistId, createdAt), (sessionId, videoTimestamp), (videoId, createdAt)

## API Design

### Authentication Endpoints

#### POST /api/auth/signup
**Request Body**:
```json
{
  "email": "user@example.com",
  "username": "username",
  "password": "password123",
  "role": "user",
  "termsAgreed": true,
  "captchaAnswer": 7,
  "captchaChallenge": { "num1": 3, "num2": 4 }
}
```

**Response** (201):
```json
{
  "message": "Signup success",
  "userId": "507f1f77bcf86cd799439011"
}
```

**Validation**:
- Email: unique, valid format
- Username: unique, 3-30 chars, trimmed
- Password: min 8 chars, hashed with bcrypt (10 rounds)
- Captcha: must match challenge

#### POST /api/auth/login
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
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "email": "user@example.com",
  "role": "user",
  "username": "username",
  "userId": "507f1f77bcf86cd799439011"
}
```

**JWT Payload**:
```json
{
  "id": "507f1f77bcf86cd799439011",
  "email": "user@example.com",
  "role": "user",
  "exp": 1234567890
}
```

**Token Expiration**: 2 hours

#### POST /api/auth/forgot-password
**Request Body**:
```json
{
  "email": "user@example.com"
}
```

**Response** (200):
```json
{
  "message": "If email exists, reset link will be sent"
}
```

**Process**:
- Generates 32-byte random token
- Sets resetTokenExpiry to 30 minutes from now
- Sends email with reset link: `{FRONTEND_URL}/reset-password/{token}`

#### POST /api/auth/reset-password/:token
**Request Body**:
```json
{
  "password": "newpassword123"
}
```

**Response** (200):
```json
{
  "message": "Password reset successful. Please login with your new password."
}
```

**Validation**:
- Token must be valid and not expired
- Password min 8 chars

### Dashboard Endpoints

#### POST /api/dashboard/game-session
**Headers**: `Authorization: Bearer {token}`

**Request Body**:
```json
{
  "gameId": 3,
  "gameName": "Face Mimic",
  "score": 850,
  "accuracy": 85,
  "duration": 120,
  "levelReached": 3,
  "metadata": {
    "emotions_detected": ["happy", "sad", "neutral"],
    "emotions_missed": ["angry"],
    "average_confidence": 0.87
  }
}
```

**Response** (201):
```json
{
  "message": "Game session saved",
  "sessionId": "507f1f77bcf86cd799439011"
}
```

#### GET /api/analytics/progress?userId={id}
**Headers**: `Authorization: Bearer {token}`

**Response** (200):
```json
{
  "userId": "507f1f77bcf86cd799439011",
  "overallProgress": {
    "totalSessions": 45,
    "currentLevel": 8,
    "totalPoints": 12500,
    "averageAccuracy": 78
  },
  "skillBreakdown": [
    {
      "skillType": "social-skills",
      "weeklyScores": [65, 70, 75, 80],
      "trend": "improving"
    }
  ],
  "recentSessions": [
    {
      "gameName": "Face Mimic",
      "score": 850,
      "playedAt": "2025-02-10T14:30:00Z"
    }
  ]
}
```

### Face Capture Endpoints

#### POST /api/facecapture/upload
**Headers**: `Authorization: Bearer {token}`, `Content-Type: multipart/form-data`

**Request Body** (FormData):
- `image`: File (JPEG/PNG)
- `userId`: String
- `childId`: String (optional)
- `sessionId`: String (optional)
- `emotion`: String (optional)

**Response** (201):
```json
{
  "message": "Face capture saved",
  "captureId": "507f1f77bcf86cd799439011",
  "imagePath": "uploads/face_data/507f1f77bcf86cd799439011/1768500358079_j7a26h_face_1768500358045.jpg"
}
```

### Video Eye Tracking Endpoints

#### POST /api/video-eye-tracking/session
**Headers**: `Authorization: Bearer {token}`

**Request Body**:
```json
{
  "sessionId": "session_12345",
  "userId": "507f1f77bcf86cd799439011",
  "videoId": "video_67890",
  "videoTitle": "Emotion Recognition Exercise",
  "gazePoint": { "x": 512, "y": 384 },
  "attentionScore": 85,
  "isLookingAtScreen": true,
  "emotion": "focused"
}
```

**Response** (201):
```json
{
  "message": "Gaze tracking data saved",
  "trackingId": "507f1f77bcf86cd799439011"
}
```

## Frontend Architecture

### Component Hierarchy

```
App
├── AuthContext (Provider)
├── Router
│   ├── Login
│   ├── Signup
│   ├── ForgotPassword
│   ├── ResetPassword
│   └── ProtectedRoute
│       ├── UserDashboard
│       │   ├── Sidebar
│       │   ├── Arcade (Game List)
│       │   ├── Progress Charts
│       │   └── Voice Assistant Toggle
│       ├── ParentDashboard
│       │   ├── Child List
│       │   ├── Child Progress
│       │   └── Session History
│       ├── TherapistDashboard
│       │   ├── Patient List
│       │   ├── Clinical Insights
│       │   └── Gaze Tracking Viewer
│       └── AdminDashboard
│           ├── User Management
│           └── System Analytics
└── Game Components
    ├── EmotionMatchGame
    ├── ReactionTestGame
    ├── AutisticCameraGame (Face Mimic)
    ├── ImitationGame
    └── SoundScapeGame
```

### State Management

#### AuthContext
```javascript
{
  user: {
    userId: String,
    email: String,
    username: String,
    role: String,
    token: String
  },
  login: (credentials) => Promise,
  logout: () => void,
  isAuthenticated: Boolean
}
```

**Storage**: JWT token stored in localStorage
**Persistence**: Token validated on app load

#### Game State (Local Component State)
```javascript
{
  gameStatus: 'idle' | 'playing' | 'paused' | 'completed',
  score: Number,
  level: Number,
  timeElapsed: Number,
  aiModelLoaded: Boolean,
  webcamActive: Boolean,
  currentChallenge: Object
}
```

### AI Integration Design

#### Face-API Integration (Face Mimic Game)
```javascript
// Model Loading
await faceapi.nets.tinyFaceDetector.loadFromUri('/models')
await faceapi.nets.faceExpressionNet.loadFromUri('/models')

// Real-time Detection
const detections = await faceapi
  .detectSingleFace(videoElement, new faceapi.TinyFaceDetectorOptions())
  .withFaceExpressions()

// Expression Matching
const targetExpression = 'happy'
const detectedExpression = detections.expressions.asSortedArray()[0].expression
const confidence = detections.expressions[targetExpression]
```

#### Pose Detection Integration (Imitation Game)
```javascript
// Model Loading
const detector = await poseDetection.createDetector(
  poseDetection.SupportedModels.MoveNet,
  { modelType: poseDetection.movenet.modelType.SINGLEPOSE_THUNDER }
)

// Real-time Pose Estimation
const poses = await detector.estimatePoses(videoElement)
const keypoints = poses[0].keypoints

// Pose Matching Algorithm
const targetPose = { leftArm: 90, rightArm: 90 } // degrees
const detectedPose = calculateAngles(keypoints)
const accuracy = comparePoses(targetPose, detectedPose)
```

### Voice Assistant Design

#### Speech Synthesis
```javascript
const synth = window.speechSynthesis
const utterance = new SpeechSynthesisUtterance(text)

// Language Selection
utterance.lang = language === 'hindi' ? 'hi-IN' : 'en-US'
utterance.rate = 0.9 // Slightly slower for clarity
utterance.pitch = 1.1 // Slightly higher for friendliness

synth.speak(utterance)
```

#### Voice Prompts Structure
```javascript
const voicePrompts = {
  gameIntro: {
    en: "Welcome to Face Mimic! Try to match the emotion shown on screen.",
    hi: "फेस मिमिक में आपका स्वागत है! स्क्रीन पर दिखाई गई भावना से मेल करने का प्रयास करें।"
  },
  encouragement: {
    en: ["Great job!", "You're doing amazing!", "Keep it up!"],
    hi: ["बहुत बढ़िया!", "आप बहुत अच्छा कर रहे हैं!", "ऐसे ही जारी रखें!"]
  },
  completion: {
    en: "Congratulations! You completed the game!",
    hi: "बधाई हो! आपने खेल पूरा कर लिया!"
  }
}
```

## UI/UX Design Patterns

### Design Principles

1. **Clarity**: Large, clear buttons and text for easy interaction
2. **Positive Reinforcement**: Encouraging messages, celebratory animations
3. **Low Pressure**: No time limits unless part of game mechanics
4. **Visual Feedback**: Immediate visual response to all actions
5. **Consistency**: Uniform color scheme, button styles, navigation
6. **Accessibility**: High contrast, keyboard navigation, screen reader support

### Color Palette
- Primary: #667eea (Purple-blue for main actions)
- Success: #48bb78 (Green for positive feedback)
- Warning: #f6ad55 (Orange for attention)
- Error: #fc8181 (Red for errors)
- Neutral: #718096 (Gray for secondary elements)
- Background: #f7fafc (Light gray)

### Animation Guidelines
- **Transitions**: 200-300ms for UI elements
- **Game Feedback**: Confetti, stars, bounce effects for achievements
- **Loading States**: Smooth spinners, progress bars
- **Avoid**: Rapid flashing, jarring movements (sensory considerations)

### Responsive Design
- **Desktop**: Full dashboard with sidebar navigation
- **Tablet**: Collapsible sidebar, touch-optimized controls
- **Mobile**: Bottom navigation, simplified layouts (future consideration)

## Security Design

### Authentication Security
- Passwords hashed with bcrypt (10 salt rounds)
- JWT tokens with 2-hour expiration
- Password reset tokens expire in 30 minutes
- Case-insensitive email matching (stored lowercase)
- CAPTCHA on signup to prevent bots

### Authorization Middleware
```javascript
// JWT Verification
const authMiddleware = (req, res, next) => {
  const token = req.headers.authorization?.split(' ')[1]
  if (!token) return res.status(401).json({ error: 'Unauthorized' })
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET)
    req.user = decoded
    next()
  } catch (err) {
    res.status(401).json({ error: 'Invalid token' })
  }
}
```

### Data Access Control
- Users can only access their own data
- Parents can only access their children's data
- Therapists can only access assigned patients
- Admins have full access (with audit logging)

### Input Validation
- All user inputs sanitized before database queries
- File uploads validated for type and size
- MongoDB injection prevention via Mongoose
- XSS prevention via React's built-in escaping

## Performance Optimization

### Frontend Optimization
- **Code Splitting**: Lazy load game components
- **AI Model Caching**: Load models once, reuse across sessions
- **Image Optimization**: Compress emotion images, use WebP where supported
- **Memoization**: React.memo for expensive components
- **Debouncing**: Limit API calls during real-time tracking

### Backend Optimization
- **Database Indexing**: Indexes on frequently queried fields
- **Query Optimization**: Limit fields returned, use projections
- **Connection Pooling**: Mongoose connection pool for MongoDB
- **Caching**: Consider Redis for session data (future)
- **File Storage**: Implement cleanup scripts for old uploads

### AI Model Performance
- **Model Selection**: Use lightweight models (TinyFaceDetector, MoveNet)
- **WebGPU Backend**: Leverage GPU acceleration when available
- **Frame Rate Control**: Limit inference to 10-15 FPS for balance
- **Warm-up**: Pre-run inference on dummy data to optimize

## Error Handling

### Frontend Error Handling
```javascript
try {
  const response = await api.post('/game-session', data)
  // Success handling
} catch (error) {
  if (error.response?.status === 401) {
    // Redirect to login
  } else if (error.response?.status === 500) {
    // Show generic error message
  } else {
    // Show specific error from server
  }
}
```

### Backend Error Handling
```javascript
try {
  // Business logic
} catch (err) {
  console.error('Error context:', err)
  res.status(500).json({ 
    error: 'Server error. Please try again later.' 
  })
}
```

**Error Logging**: Console logs with context (never log sensitive data)

## Deployment Considerations

### Environment Variables
**Backend (.env)**:
```
MONGO_URI=mongodb://localhost:27017/neuroplay
PORT=4000
JWT_SECRET=your-secret-key
GMAIL_USER=your-email@gmail.com
GMAIL_APP_PASSWORD=your-app-password
FRONTEND_URL=http://localhost:3000
```

**Frontend (.env)**:
```
VITE_API_URL=http://localhost:4000
```

### Production Checklist
- [ ] Set secure JWT_SECRET (32+ random characters)
- [ ] Configure production MongoDB URI
- [ ] Set up email service (Gmail or SMTP)
- [ ] Update CORS origins to production domain
- [ ] Enable HTTPS for all connections
- [ ] Implement rate limiting on API endpoints
- [ ] Set up error monitoring (e.g., Sentry)
- [ ] Configure CDN for static assets
- [ ] Implement database backups
- [ ] Set up logging and monitoring
