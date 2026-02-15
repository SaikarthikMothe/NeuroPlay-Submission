# NeuroPlay Requirements

## Functional Requirements

### 1. User Authentication & Authorization

#### User Stories
- As a user, I can register with email, username, and password to create an account
- As a user, I can log in with my credentials to access the platform
- As a user, I can reset my password via email if I forget it
- As a system, I must support role-based access (user/student, parent, therapist, admin)

#### Acceptance Criteria
- Passwords must be hashed using bcrypt before storage
- JWT tokens must be issued upon successful authentication
- Password reset tokens must expire after a set time period
- Protected routes must validate JWT tokens via middleware
- CORS must allow only authorized frontend origins (localhost:3000)

### 2. Child Profile Management

#### User Stories
- As a parent, I can create profiles for my children with name and age
- As a parent, I can view all my children's profiles
- As a parent, I can track each child's progress and session history
- As a system, I must link child profiles to parent accounts via parentId

#### Acceptance Criteria
- Child model must include: name, age, parentId, totalSessions, lastSession, progressScore
- Child profiles must track skillsImproving and areasNeedingSupport arrays
- Timestamps (createdAt, updatedAt) must be automatically maintained

### 3. Game Suite - Five Core Games

#### 3.1 Emotion Match Game
- As a user, I can play a memory card game matching emotion pairs
- As a user, I receive feedback on emotion recognition accuracy
- Game must track: completion time, accuracy, matches made

#### 3.2 Reaction Test Game
- As a user, I can test my reaction time and pattern recognition
- As a user, I receive immediate feedback on my performance
- Game must track: reaction times, pattern accuracy, focus metrics

#### 3.3 Face Mimic Game (AI-Powered)
- As a user, I can use my webcam to mimic displayed emotions
- As a system, I must use face-api to detect facial expressions in real-time
- As a user, I receive instant feedback on expression accuracy
- Game must track: expression accuracy, facial muscle control, emotion recognition

#### 3.4 Imitation Game (AI-Powered)
- As a user, I can use my webcam to imitate body poses
- As a system, I must use TensorFlow pose-detection to track body movements
- As a user, I receive real-time feedback on pose accuracy
- Game must track: pose accuracy, coordination metrics, body awareness

#### 3.5 Sound Scape Game
- As a user, I can play spatial audio games for auditory processing
- As a user, I can practice sound localization and pitch discrimination
- Game must track: auditory accuracy, response time, spatial awareness

#### Acceptance Criteria (All Games)
- Each game must have clear instructions via voice assistant
- Each game must provide positive reinforcement during play
- Each game must calculate and display score, stars (1-3), and clinical feedback
- Each game session must be saved to GameSession model
- Games must be accessible from the Arcade section of UserDashboard

### 4. Voice Assistant

#### User Stories
- As a user, I can toggle the voice assistant on/off
- As a user, I can switch between English and Hindi languages
- As a user, I receive spoken instructions before each game
- As a user, I receive positive reinforcement during gameplay

#### Acceptance Criteria
- Voice assistant must use Web Speech API (Speech Synthesis)
- Language toggle must persist during session
- Voice must provide clear, encouraging feedback
- Voice instructions must be age-appropriate and supportive

### 5. Analytics & Progress Tracking

#### User Stories
- As a user, I can view my overall progress dashboard with level and points
- As a user, I can see detailed analytics for each game
- As a parent, I can view comprehensive analytics for my children
- As a therapist, I can access clinical insights and progress reports
- As a system, I must visualize data using charts and graphs

#### Acceptance Criteria
- Dashboard must display: current level, total points, recent sessions
- Game-specific analytics must include: performance trends, skill breakdowns
- Charts must use Recharts or Chart.js for visualization
- Progress model must track: scores, timestamps, skill improvements
- Analytics must provide "support level" indicators for therapists

### 6. Face Capture & Gaze Tracking

#### User Stories
- As a system, I must capture facial data during AI games for analysis
- As a system, I must track eye gaze patterns during gameplay
- As a therapist, I can review captured facial and gaze data

#### Acceptance Criteria
- Face captures must be stored in uploads/face_data/{childId}/
- Gaze tracking data must be stored in GazeTracking model
- Video recordings must be stored in uploads/videos/
- Thumbnails must be generated for video recordings
- Data must be linked to specific game sessions

### 7. Multi-Role Dashboards

#### User Stories
- As a student/user, I access UserDashboard with games and my progress
- As a parent, I access ParentDashboard to monitor my children
- As a therapist, I access TherapistDashboard with clinical tools
- As an admin, I access AdminDashboard for system management

#### Acceptance Criteria
- Each role must have a dedicated dashboard component
- Routes must be protected based on user role
- Dashboards must display role-appropriate data and controls
- Navigation must adapt based on user role

## Non-Functional Requirements

### Performance
- Frontend must load within 3 seconds on standard broadband
- AI model inference must provide real-time feedback (<100ms latency)
- Video uploads must support files up to 100MB
- Database queries must be optimized with proper indexing

### Security
- All passwords must be hashed with bcrypt (minimum 10 salt rounds)
- JWT tokens must include expiration times
- API endpoints must validate and sanitize all inputs
- File uploads must validate file types and sizes
- Sensitive data must never be logged or exposed in responses

### Accessibility
- UI must provide clear visual cues for all interactions
- Games must be playable with keyboard navigation where possible
- Voice assistant must provide audio alternatives to visual instructions
- Color contrast must meet WCAG guidelines
- Animations must be smooth and not trigger sensory issues

### Scalability
- Backend must handle concurrent users (target: 100+ simultaneous sessions)
- MongoDB must be configured for efficient data retrieval
- Static assets (AI models, images) must be cached appropriately
- Video storage must implement cleanup strategies for old data

### Browser Compatibility
- Must support modern browsers: Chrome, Firefox, Safari, Edge
- Webcam access must work across supported browsers
- WebGL/WebGPU must be available for TensorFlow.js
- Fallback mechanisms for browsers without AI support

### Data Privacy
- User data must be stored securely in MongoDB
- Facial recognition data must be used only for therapeutic purposes
- Parents must have access only to their own children's data
- Therapists must have access only to assigned patients
- Data retention policies must be implemented for uploaded media

## Technical Constraints

### Required Setup
- AI models (face-api weights) must be manually placed in public/models/
- MongoDB instance must be running and accessible
- Node.js v14+ must be installed
- Modern browser with webcam access required for AI games

### Environment Variables
- Backend: MONGO_URI, PORT, JWT_SECRET, email credentials
- Frontend: VITE_API_URL or equivalent for backend connection

### Development Workflow
- Backend runs on port 4000 (default)
- Frontend runs on port 3000 (Vite dev server)
- Hot-reloading enabled in development mode
- Production builds must be optimized and minified

## Future Enhancements (Out of Scope)

- Mobile app versions (iOS/Android)
- Offline mode support
- Multi-language support beyond English/Hindi
- Advanced AI models for more detailed analysis
- Integration with external therapy management systems
- Real-time multiplayer games
- Video conferencing for remote therapy sessions
